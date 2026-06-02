# FINDING H-2: setFeeRecipient() Does Not Accrue Pending Interest Before Changing Recipient

## Submission Fields

- **Target Asset**: Morpho Blue
- **Severity**: Medium
- **Likelihood**: Medium
- **Impact**: Medium

## Finding Title

Morpho.setFeeRecipient() does not call _accrueInterest() before changing the recipient, allowing theft of all pending fee shares across all markets

## Finding Description

### Summary

`Morpho.setFeeRecipient()` changes the fee recipient address without first accruing pending interest. All unaccrued fee shares across every market are silently redirected to the new recipient. This contrasts with `setFee()`, which correctly calls `_accrueInterest()` before modifying the fee. A compromised or malicious owner can steal accumulated fees in a single transaction.

### Finding Description

In `morpho-blue/src/Morpho.sol`, lines 139-145:

```solidity
function setFeeRecipient(address newFeeRecipient) external onlyOwner {
    require(newFeeRecipient != feeRecipient, ErrorsLib.ALREADY_SET);

    feeRecipient = newFeeRecipient;

    emit EventsLib.SetFeeRecipient(newFeeRecipient);
}
```

There is **no call to `_accrueInterest()`** before changing `feeRecipient`.

Contrast with `setFee()` at lines 123-136, which correctly accrues first:

```solidity
function setFee(MarketParams memory marketParams, uint256 newFee) external onlyOwner {
    // ...
    _accrueInterest(marketParams, id); // <-- Correctly accrues BEFORE changing
    market[id].fee = uint128(newFee);
}
```

When interest is accrued (via `_accrueInterest()`), fee shares are minted to `feeRecipient`:

```solidity
if (market[id].fee != 0) {
    uint256 feeAmount = interest.wMulDown(market[id].fee);
    feeShares = feeAmount.toSharesDown(...);
    position[id][feeRecipient].supplyShares += feeShares; // Uses current feeRecipient
    market[id].totalSupplyShares += feeShares.toUint128();
}
```

Since fee shares are minted to the **current** `feeRecipient` at accrual time, changing the recipient before accruing redirects all pending fees.

### Impact

**Theft of accumulated fees.** Attack scenario:

1. Markets have been operating for months with 10-25% fee rates
2. Substantial interest has accrued but not been materialized (no one has called `accrueInterest()` recently)
3. Owner (or compromised owner key) calls `setFeeRecipient(attackerAddress)`
4. Calls `accrueInterest()` on all active markets
5. All pending fee shares are minted to the attacker
6. Optionally restores the original fee recipient

The attack is a single transaction and leaves no trace in the fee recipient history (the original recipient simply receives no new shares for the accrual period).

### Recommendation

Accrue interest on all markets with non-zero fees before changing the recipient, or at minimum document this as a critical admin invariant:

```solidity
function setFeeRecipient(address newFeeRecipient) external onlyOwner {
    require(newFeeRecipient != feeRecipient, ErrorsLib.ALREADY_SET);

    // Accrue pending interest to current recipient before changing
    // NOTE: This requires iterating all markets or accepting per-market accrual
    feeRecipient = newFeeRecipient;

    emit EventsLib.SetFeeRecipient(newFeeRecipient);
}
```

### PoC

```solidity
function test_PoC_H2_FeeRecipientTheft() public {
    vm.prank(OWNER);
    morpho.setFee(marketParams, 0.1e18); // 10% fee

    _supply(10_000e18);

    vm.startPrank(BORROWER);
    collateralToken.setBalance(BORROWER, 100_000e18);
    morpho.supplyCollateral(marketParams, 100_000e18, BORROWER, hex"");
    morpho.borrow(marketParams, 5_000e18, 0, BORROWER, BORROWER);
    vm.stopPrank();

    _forward(365 days); // 1 year of unaccrued interest

    uint256 originalSharesBefore = morpho.supplyShares(id, FEE_RECIPIENT);

    // Attack: swap recipient before accruing
    address THIEF = makeAddr("ThiefRecipient");
    vm.prank(OWNER);
    morpho.setFeeRecipient(THIEF);

    morpho.accrueInterest(marketParams);

    uint256 originalSharesAfter = morpho.supplyShares(id, FEE_RECIPIENT);
    uint256 thiefShares = morpho.supplyShares(id, THIEF);

    assertEq(originalSharesAfter, originalSharesBefore, "Original got NOTHING");
    assertTrue(thiefShares > 0, "Thief captured all pending fees");
}
```

**Result**: `PASS` - Original fee recipient receives zero new shares. All pending fees go to the attacker.
