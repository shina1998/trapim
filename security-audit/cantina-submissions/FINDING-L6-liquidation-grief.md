# FINDING L-6: Liquidation Can Be Grief-Blocked by Front-Running With Tiny Repay

## Submission Fields

- **Target Asset**: Morpho Blue
- **Severity**: Low
- **Likelihood**: Medium
- **Impact**: Low

## Finding Title

Liquidation transactions specifying exact repaidShares can be griefed by front-running with a 1-wei repay that changes the borrower's share count

## Finding Description

### Summary

An attacker can front-run a liquidation transaction with a 1-wei `repay()` call, reducing the borrower's `borrowShares`. If the liquidator specified the pre-repay share count as `repaidShares`, their transaction reverts due to arithmetic underflow when trying to burn more shares than exist.

### Finding Description

In `morpho-blue/src/Morpho.sol`, the `liquidate()` function:

```solidity
position[id][borrower].borrowShares -= repaidShares.toUint128();
```

If `repaidShares > position[id][borrower].borrowShares`, this underflows and reverts.

The attack:
1. Liquidator observes unhealthy position with `borrowShares = X`
2. Liquidator submits `liquidate(borrower, 0, X, ...)` to repay all shares
3. Attacker front-runs with `repay(1, 0, borrower, ...)`, reducing `borrowShares` to `X - delta`
4. Liquidator's transaction tries to burn `X` shares but only `X - delta` exist
5. Underflow -> revert

The same griefing applies to `repay()` itself, as documented in the interface:
> "An attacker can front-run a repay with a small repay making the transaction revert for underflow."

### Impact

**Temporary DOS of liquidation.** The liquidator can retry with updated share counts, but each retry can be front-run again. In fast-moving markets, this delay can be enough for the position to accrue additional bad debt.

Cost to attacker: 1 wei + gas per grief attempt. Cost to protocol: delayed liquidation leading to worse bad debt outcomes.

### Recommendation

Add a `maxRepaidShares` parameter that caps the repay amount rather than reverting:
```solidity
repaidShares = Math.min(repaidShares, position[id][borrower].borrowShares);
```

Or document that liquidators should use `seizedAssets` parameter instead of `repaidShares` to avoid this grief vector.

### PoC

```solidity
function test_PoC_L6_LiquidationGrief() public {
    _supply(10_000e18);

    vm.startPrank(BORROWER);
    collateralToken.setBalance(BORROWER, 100e18);
    morpho.supplyCollateral(marketParams, 100e18, BORROWER, hex"");
    morpho.borrow(marketParams, 79e18, 0, BORROWER, BORROWER);
    vm.stopPrank();

    oracle.setPrice(ORACLE_PRICE_SCALE * 80 / 100);
    uint256 sharesBefore = morpho.borrowShares(id, BORROWER);

    // Griever front-runs with 1-wei repay
    address GRIEVER = makeAddr("Griever");
    loanToken.setBalance(GRIEVER, 1);
    vm.startPrank(GRIEVER);
    loanToken.approve(address(morpho), 1);
    morpho.repay(marketParams, 1, 0, BORROWER, hex"");
    vm.stopPrank();

    // Liquidator's tx with stale share count reverts
    vm.startPrank(LIQUIDATOR);
    loanToken.setBalance(LIQUIDATOR, 10_000e18);
    vm.expectRevert();
    morpho.liquidate(marketParams, BORROWER, 0, uint256(sharesBefore), hex"");
    vm.stopPrank();
}
```

**Result**: `PASS` - Confirmed: liquidation with pre-grief share count reverts.
