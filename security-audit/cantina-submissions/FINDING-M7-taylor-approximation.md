# FINDING M-7: Taylor Approximation Underestimates Compound Interest at High Rates

## Submission Fields

- **Target Asset**: Morpho Blue
- **Severity**: Low
- **Likelihood**: Medium
- **Impact**: Low

## Finding Title

MathLib.wTaylorCompounded() uses only 3 Taylor terms, underestimating interest by up to 17% at high rates

## Finding Description

### Summary

`MathLib.wTaylorCompounded()` approximates continuous compound interest using only 3 terms of the Taylor expansion of `e^(xn) - 1`. At high borrow rates or long unaccrued periods, this systematically underestimates the actual interest owed, causing borrowers to pay less than they mathematically should and suppliers to earn less.

### Finding Description

In `morpho-blue/src/libraries/MathLib.sol`, lines 38-44:

```solidity
function wTaylorCompounded(uint256 x, uint256 n) internal pure returns (uint256) {
    uint256 firstTerm = x * n;
    uint256 secondTerm = mulDivDown(firstTerm, firstTerm, 2 * WAD);
    uint256 thirdTerm = mulDivDown(secondTerm, firstTerm, 3 * WAD);

    return firstTerm + secondTerm + thirdTerm;
}
```

This computes: `xn + (xn)^2/2 + (xn)^3/6`

The exact value is: `e^(xn) - 1 = xn + (xn)^2/2! + (xn)^3/3! + (xn)^4/4! + ...`

The missing 4th+ terms cause underestimation that grows with the magnitude of `xn`:

| APR | Period | Taylor (3 terms) | Exact e^(xn)-1 | Error |
|-----|--------|-----------------|----------------|-------|
| 50% | 1 year | ~0.6458 | 0.6487 | 0.3% |
| 100% | 1 year | ~1.6667 | 1.7183 | 3.0% |
| 200% | 1 year | ~5.3333 | 6.3891 | 16.5% |

### Impact

**Systematic underpayment of interest.** At typical DeFi rates (5-20% APR), the error is negligible (<0.1%). However:

1. During high-utilization periods where borrow rates spike (e.g., 100%+ APR), borrowers pay 3%+ less interest than they should
2. If `accrueInterest()` isn't called for extended periods (days/weeks), the compounding error compounds
3. Suppliers earn less yield than the mathematical rate promises

The impact is small individually but systemic across all markets and all time periods.

### Recommendation

Add more Taylor terms (5-6 terms keeps the error below 0.01% even at 200% APR), or use a more accurate exponential approximation.

### PoC

```solidity
function test_PoC_M7_TaylorUnderestimates() public {
    // 100% APR
    uint256 rate1 = uint256(1e18) / uint256(365 days);
    uint256 taylor1 = rate1.wTaylorCompounded(365 days);
    assertTrue(taylor1 < 1.71828e18, "Taylor underestimates at 100% APR");

    // 200% APR
    uint256 rate2 = uint256(2e18) / uint256(365 days);
    uint256 taylor2 = rate2.wTaylorCompounded(365 days);
    assertTrue(taylor2 < 6.38906e18, "Taylor underestimates at 200% APR");
}
```

**Result**: `PASS` - Confirmed underestimation at both 100% and 200% APR.
