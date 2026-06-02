# FINDING L-3: Bad Debt Not Socialized When Dust Collateral Remains

## Submission Fields

- **Target Asset**: Morpho Blue
- **Severity**: Low
- **Likelihood**: Medium
- **Impact**: Low

## Finding Title

Morpho.liquidate() only socializes bad debt when collateral reaches exactly zero, allowing phantom interest to accrue on positions with dust collateral

## Finding Description

### Summary

Bad debt socialization in `liquidate()` only triggers when `position[id][borrower].collateral == 0`. If a liquidator seizes all but 1 wei of collateral, the position's bad debt is NOT socialized. The remaining debt continues accruing interest, inflating `totalSupplyAssets` with phantom yield that will eventually be clawed back when bad debt is finally socialized.

### Finding Description

In `morpho-blue/src/Morpho.sol`, lines 389-402:

```solidity
if (position[id][borrower].collateral == 0) {
    badDebtShares = position[id][borrower].borrowShares;
    badDebtAssets = UtilsLib.min(
        market[id].totalBorrowAssets,
        badDebtShares.toAssetsUp(market[id].totalBorrowAssets, market[id].totalBorrowShares)
    );
    market[id].totalBorrowAssets -= badDebtAssets.toUint128();
    market[id].totalSupplyAssets -= badDebtAssets.toUint128();
    market[id].totalBorrowShares -= badDebtShares.toUint128();
    position[id][borrower].borrowShares = 0;
}
```

The condition `collateral == 0` is strict. If 1 wei remains, no socialization occurs.

Meanwhile, `_accrueInterest()` adds interest based on `totalBorrowAssets`:
```solidity
uint256 interest = market[id].totalBorrowAssets.wMulDown(borrowRate.wTaylorCompounded(elapsed));
market[id].totalBorrowAssets += interest.toUint128();
market[id].totalSupplyAssets += interest.toUint128();
```

The bad-debt position's borrow shares contribute to `totalBorrowAssets`, so interest accrues on them. This interest is added to `totalSupplyAssets`, making suppliers think they've earned more yield. When the bad debt is eventually socialized, `totalSupplyAssets` is reduced, clawing back the phantom yield.

### Impact

Suppliers see inflated yield that will later be clawed back. The dust collateral (1 wei) is not economically worth liquidating (gas costs far exceed the value), so the position can persist indefinitely, accumulating phantom interest.

### Recommendation

Consider socializing bad debt when `collateral < DUST_THRESHOLD` rather than only at exactly zero, or allow governance to force-socialize positions with negligible collateral.

### PoC

```solidity
function test_PoC_L3_BadDebtPhantomInterest() public {
    _supply(10_000e18);

    vm.startPrank(BORROWER);
    collateralToken.setBalance(BORROWER, 100e18);
    morpho.supplyCollateral(marketParams, 100e18, BORROWER, hex"");
    morpho.borrow(marketParams, 79e18, 0, BORROWER, BORROWER);
    vm.stopPrank();

    oracle.setPrice(ORACLE_PRICE_SCALE * 80 / 100);

    // Liquidate all but 1 wei of collateral
    uint256 collat = morpho.collateral(id, BORROWER);
    vm.startPrank(LIQUIDATOR);
    loanToken.setBalance(LIQUIDATOR, 10_000e18);
    morpho.liquidate(marketParams, BORROWER, collat - 1, 0, hex"");
    vm.stopPrank();

    assertTrue(morpho.collateral(id, BORROWER) > 0, "Dust remains");
    assertTrue(morpho.borrowShares(id, BORROWER) > 0, "Debt remains");

    // 1 year later: phantom interest accrued
    uint256 tsa1 = morpho.totalSupplyAssets(id);
    _forward(365 days);
    morpho.accrueInterest(marketParams);
    uint256 tsa2 = morpho.totalSupplyAssets(id);

    assertTrue(tsa2 > tsa1, "Phantom interest accrued on bad debt");
}
```

**Result**: `PASS` - Phantom interest confirmed accruing on the bad-debt position.
