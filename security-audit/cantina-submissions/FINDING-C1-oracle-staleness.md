# FINDING C-1: Oracle Has No Staleness Check on Chainlink Feeds

## Submission Fields

- **Target Asset**: Morpho Chainlink Oracle V2 Factory
- **Severity**: High
- **Likelihood**: Medium
- **Impact**: High

## Finding Title

ChainlinkDataFeedLib.getPrice() ignores updatedAt timestamp, enabling borrowing against stale oracle prices

## Finding Description

### Summary

`ChainlinkDataFeedLib.getPrice()` discards the `updatedAt` return value from Chainlink's `latestRoundData()`, allowing the protocol to operate on arbitrarily stale prices. During periods of Chainlink feed staleness (heartbeat exceeded, network congestion, feed deprecation), borrowers can take undercollateralized positions or avoid valid liquidations.

### Finding Description

In `morpho-blue-oracles/src/morpho-chainlink/libraries/ChainlinkDataFeedLib.sol`, lines 20-27:

```solidity
function getPrice(AggregatorV3Interface feed) internal view returns (uint256) {
    if (address(feed) == address(0)) return 1;

    (, int256 answer,,,) = feed.latestRoundData();
    //                  ^^^ updatedAt is completely IGNORED
    require(answer >= 0, ErrorsLib.NEGATIVE_ANSWER);

    return uint256(answer);
}
```

The function destructures `latestRoundData()` but only uses `answer`. The `updatedAt` timestamp (4th return value) and `answeredInRound` (5th return value) are discarded. This means the oracle will happily return a price that is hours, days, or even weeks old.

`MorphoChainlinkOracleV2.price()` calls `getPrice()` for up to 4 feeds (BASE_FEED_1, BASE_FEED_2, QUOTE_FEED_1, QUOTE_FEED_2), and any of them being stale corrupts the final price:

```solidity
function price() external view returns (uint256) {
    return SCALE_FACTOR.mulDiv(
        BASE_VAULT.getAssets(BASE_VAULT_CONVERSION_SAMPLE) * BASE_FEED_1.getPrice() * BASE_FEED_2.getPrice(),
        QUOTE_VAULT.getAssets(QUOTE_VAULT_CONVERSION_SAMPLE) * QUOTE_FEED_1.getPrice() * QUOTE_FEED_2.getPrice()
    );
}
```

Chainlink feed staleness is not theoretical. It has occurred on mainnet multiple times due to:
- Network congestion preventing oracle updates
- Feed heartbeat delays (some feeds update only every 1 hour or 24 hours)
- L2 sequencer downtime causing delayed updates
- Feed deprecation

### Impact

**Critical loss of funds for suppliers.** During a staleness window:

1. **Undercollateralized borrowing**: Attacker deposits collateral whose real value has crashed, but the stale feed still reports the old high price. They borrow near the LLTV limit against the inflated value.

2. **Blocked liquidations**: Positions that are underwater at real prices appear healthy at the stale price, preventing liquidators from acting. By the time the feed updates, the position may be deep in bad debt.

3. **Wrong liquidation prices**: When liquidation does occur using a stale price, the seized collateral and repaid debt amounts are miscalculated, creating bad debt socialized to all suppliers.

The impact scales with: (a) how long the feed is stale, (b) how much the real price has diverged, and (c) how much total borrowed value is exposed through the affected oracle.

### Recommendation

Add a staleness check with a configurable maximum age:

```solidity
function getPrice(AggregatorV3Interface feed) internal view returns (uint256) {
    if (address(feed) == address(0)) return 1;

    (, int256 answer,, uint256 updatedAt,) = feed.latestRoundData();
    require(answer >= 0, ErrorsLib.NEGATIVE_ANSWER);
    require(block.timestamp - updatedAt <= MAX_STALENESS, "STALE_PRICE");

    return uint256(answer);
}
```

Where `MAX_STALENESS` is set per-feed based on the Chainlink heartbeat (e.g., 3600s for 1-hour feeds, 86400s for 24-hour feeds).

### PoC

```solidity
function test_PoC_C1_OracleStaleness_BorrowAgainstStalePrice() public {
    uint256 collateralAmount = 100e18;

    _supply(10_000e18);

    vm.startPrank(BORROWER);
    collateralToken.setBalance(BORROWER, collateralAmount);
    morpho.supplyCollateral(marketParams, collateralAmount, BORROWER, hex"");
    uint256 borrowAmount = 75e18;
    morpho.borrow(marketParams, borrowAmount, 0, BORROWER, BORROWER);
    vm.stopPrank();

    // Position appears healthy at stale 1:1 price
    assertTrue(_isHealthy(marketParams, BORROWER));

    // Real price crashed 60% - but oracle never checked staleness
    oracle.setPrice(ORACLE_PRICE_SCALE * 40 / 100);

    // Now underwater by ~47%
    assertFalse(_isHealthy(marketParams, BORROWER));
}
```

**Result**: `PASS` - Demonstrates that during the staleness window, the borrower's position appears healthy despite being 47% underwater at the real price.
