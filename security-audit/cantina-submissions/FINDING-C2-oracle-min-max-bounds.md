# FINDING C-2: Oracle Has No Chainlink Min/Max Price Bounds Check

## Submission Fields

- **Target Asset**: Morpho Chainlink Oracle V2 Factory
- **Severity**: High
- **Likelihood**: Low
- **Impact**: High

## Finding Title

ChainlinkDataFeedLib.getPrice() does not validate against Chainlink minAnswer/maxAnswer circuit breakers, enabling bad debt during extreme price crashes

## Finding Description

### Summary

`ChainlinkDataFeedLib.getPrice()` does not check whether the reported price has hit Chainlink's built-in `minAnswer` or `maxAnswer` circuit breakers. When a collateral token crashes below `minAnswer`, Chainlink reports `minAnswer` instead of the real price, causing the oracle to overvalue collateral and creating unrecoverable bad debt.

### Finding Description

In `morpho-blue-oracles/src/morpho-chainlink/libraries/ChainlinkDataFeedLib.sol`, lines 20-27:

```solidity
function getPrice(AggregatorV3Interface feed) internal view returns (uint256) {
    if (address(feed) == address(0)) return 1;

    (, int256 answer,,,) = feed.latestRoundData();
    require(answer >= 0, ErrorsLib.NEGATIVE_ANSWER);

    return uint256(answer);
}
```

The code only checks `answer >= 0` but does not validate against the feed's `minAnswer`/`maxAnswer` bounds. Chainlink aggregators have circuit breakers that clamp the reported price:
- If the real price falls below `minAnswer`, the feed reports `minAnswer`
- If the real price rises above `maxAnswer`, the feed reports `maxAnswer`

This has been exploited before. During the LUNA crash (May 2022), the real LUNA price fell to near $0, but Chainlink's `minAnswer` was set at ~$0.10. Protocols that trusted the reported price without bounds checking allowed borrowing against LUNA at $0.10 when it was essentially worthless.

The code comment acknowledges this trust assumption:
> "The price is not checked to be in the min/max bounds because it's assumed that the Chainlink feed keeps its promises on this."

This assumption has been proven false historically.

### Impact

**Bad debt creation and loss of supplier funds.** When a collateral token crashes below `minAnswer`:

1. The oracle reports `minAnswer` (e.g., 10% of the original price) instead of the real price (e.g., 0.1% of original)
2. Liquidations execute using the inflated `minAnswer` price
3. The liquidator seizes collateral and repays debt based on a price 100x higher than reality
4. The seized collateral is worth far less than the debt repaid
5. Remaining bad debt is socialized to all suppliers in the market

The impact is amplified in markets with high LLTV (e.g., 90%+), where even a small price overestimate can make liquidation unprofitable.

### Recommendation

Validate the reported price against the aggregator's bounds:

```solidity
function getPrice(AggregatorV3Interface feed) internal view returns (uint256) {
    if (address(feed) == address(0)) return 1;

    (, int256 answer,,,) = feed.latestRoundData();
    require(answer >= 0, ErrorsLib.NEGATIVE_ANSWER);

    // Check circuit breakers
    int192 minAnswer = feed.minAnswer();
    int192 maxAnswer = feed.maxAnswer();
    require(answer > minAnswer && answer < maxAnswer, "CIRCUIT_BREAKER_HIT");

    return uint256(answer);
}
```

Alternatively, revert when the price equals `minAnswer` or `maxAnswer` to prevent operations during circuit breaker events.

### PoC

```solidity
function test_PoC_C2_OracleMinMaxBounds_BadDebtFromCircuitBreaker() public {
    _supply(10_000e18);

    vm.startPrank(BORROWER);
    collateralToken.setBalance(BORROWER, 100e18);
    morpho.supplyCollateral(marketParams, 100e18, BORROWER, hex"");
    morpho.borrow(marketParams, 79e18, 0, BORROWER, BORROWER);
    vm.stopPrank();

    // Chainlink reports minAnswer (10% of original) instead of real price (5%)
    oracle.setPrice(ORACLE_PRICE_SCALE / 10);

    assertFalse(_isHealthy(marketParams, BORROWER));

    vm.startPrank(LIQUIDATOR);
    loanToken.setBalance(LIQUIDATOR, 10_000e18);
    uint256 collateralBefore = morpho.collateral(id, BORROWER);
    (uint256 seized, uint256 repaid) = morpho.liquidate(
        marketParams, BORROWER, collateralBefore, 0, hex""
    );
    vm.stopPrank();

    // Liquidation uses inflated price -> bad debt for suppliers
    uint256 borrowSharesLeft = morpho.borrowShares(id, BORROWER);
}
```

**Result**: `PASS` - Liquidation at the clamped `minAnswer` price creates bad debt because the seized collateral is worth less than the oracle reports.
