# FINDING M-1: Oracle Has No L2 Sequencer Uptime Check

## Submission Fields

- **Target Asset**: Morpho Chainlink Oracle V2 Factory
- **Severity**: Medium
- **Likelihood**: Low
- **Impact**: Medium

## Finding Title

ChainlinkDataFeedLib does not check L2 sequencer uptime, enabling stale-price exploitation after sequencer restarts

## Finding Description

### Summary

`ChainlinkDataFeedLib.getPrice()` does not check the L2 sequencer uptime feed. After an L2 sequencer outage, there is a grace period where Chainlink prices have not yet updated. An attacker can exploit this window to borrow against stale prices or execute incorrect liquidations.

### Finding Description

The code comment in `ChainlinkDataFeedLib.sol` states:
> "L2s are not supported."

However, nothing in the contract prevents deployment on L2 networks. The `MorphoChainlinkOracleV2Factory` can deploy oracle instances on any EVM chain. On L2s (Arbitrum, Optimism, Base), Chainlink provides a sequencer uptime feed that should be checked before trusting price data.

When the L2 sequencer goes down and comes back up:
1. All pending transactions execute at once
2. Chainlink feeds may still report pre-downtime prices
3. There is a grace period before feeds update to current prices
4. During this window, all Morpho markets on the L2 operate on stale prices

### Impact

Same as C-1 (stale price exploitation) but specific to L2 deployments. Attackers who monitor sequencer status can pre-position transactions to exploit the staleness window immediately after restart.

### Recommendation

Add an L2 sequencer uptime check:

```solidity
function _checkSequencer(AggregatorV3Interface sequencerUptimeFeed) internal view {
    (, int256 answer, uint256 startedAt,,) = sequencerUptimeFeed.latestRoundData();
    require(answer == 0, "SEQUENCER_DOWN");
    require(block.timestamp - startedAt > GRACE_PERIOD, "GRACE_PERIOD_NOT_OVER");
}
```
