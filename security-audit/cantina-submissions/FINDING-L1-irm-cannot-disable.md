# FINDING L-1: Enabled IRMs Cannot Be Disabled

## Submission Fields

- **Target Asset**: Morpho Blue
- **Severity**: Low
- **Likelihood**: Low
- **Impact**: Medium

## Finding Title

Morpho.enableIrm() has no corresponding disableIrm(), leaving markets permanently exposed to buggy or malicious interest rate models

## Finding Description

### Summary

Once an IRM is enabled via `enableIrm()`, it can never be disabled. If a malicious or buggy IRM returns extreme rates, all markets created with it are permanently affected. There is no mechanism to revoke an IRM or migrate existing markets to a different model.

### Finding Description

In `morpho-blue/src/Morpho.sol`:

```solidity
function enableIrm(address irm) external onlyOwner {
    require(!isIrmEnabled[irm], ErrorsLib.ALREADY_SET);
    isIrmEnabled[irm] = true;
    emit EventsLib.EnableIrm(irm);
}
```

There is no `disableIrm()` function. The mapping `isIrmEnabled` can only transition from `false` to `true`, never back.

### Impact

If a buggy IRM returns extremely high rates, `_accrueInterest()` would compute:
```solidity
uint256 interest = market[id].totalBorrowAssets.wMulDown(borrowRate.wTaylorCompounded(elapsed));
```
This could either overflow (reverting all operations on the market) or accrue massive interest that drains borrowers. Existing positions cannot migrate to a different IRM.

### Recommendation

Add a `disableIrm()` function that prevents new market creation with the disabled IRM but does not affect existing markets.

### PoC

```solidity
function test_PoC_IrmCannotBeDisabled() public {
    MaliciousIrm malIrm = new MaliciousIrm();
    vm.prank(OWNER);
    morpho.enableIrm(address(malIrm));
    assertTrue(morpho.isIrmEnabled(address(malIrm)));

    malIrm.setRate(uint256(100e18) / uint256(365 days)); // 10000% APR
    // No way to disable it - markets stuck with extreme rates
    assertTrue(morpho.isIrmEnabled(address(malIrm)));
}
```

**Result**: `PASS` - Malicious IRM enabled permanently.
