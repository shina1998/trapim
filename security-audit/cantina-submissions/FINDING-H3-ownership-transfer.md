# FINDING H-3: One-Step Ownership Transfer Without Confirmation

## Submission Fields

- **Target Asset**: Morpho Blue
- **Severity**: Medium
- **Likelihood**: Low
- **Impact**: High

## Finding Title

Morpho.setOwner() uses single-step transfer without confirmation, risking permanent loss of protocol governance

## Finding Description

### Summary

`Morpho.setOwner()` transfers ownership in a single step without requiring the new owner to accept. A typo in the `newOwner` address permanently loses governance over the entire Morpho singleton. The owner can also be set to `address(0)`, making the protocol permanently ownerless.

### Finding Description

In `morpho-blue/src/Morpho.sol`, lines 95-101:

```solidity
function setOwner(address newOwner) external onlyOwner {
    require(newOwner != owner, ErrorsLib.ALREADY_SET);

    owner = newOwner;

    emit EventsLib.SetOwner(newOwner);
}
```

There is no two-step transfer pattern (nominate + accept). The `newOwner` address is not validated beyond `!= owner`. Setting it to an uncontrolled address (typo, contract without ownership claim function, or `address(0)`) is irreversible.

The owner controls critical protocol functions:
- `setFee()` - Setting market fees
- `setFeeRecipient()` - Changing fee recipient
- `enableIrm()` - Enabling new interest rate models
- `enableLltv()` - Enabling new loan-to-value ratios
- `setOwner()` - Transferring ownership

All of these become permanently inaccessible if ownership is lost.

### Impact

**Permanent loss of protocol governance.** If ownership is transferred to a wrong address:

1. No new IRMs can ever be enabled (markets are stuck with existing models)
2. No new LLTVs can ever be enabled (limiting future market configurations)
3. Fees cannot be adjusted on any market
4. Fee recipient cannot be changed
5. The protocol becomes effectively immutable in a way that was not intended

This is especially dangerous because Morpho Blue is a singleton contract managing all markets. Losing governance affects every market on the deployment.

### Recommendation

Implement OpenZeppelin's `Ownable2Step` pattern:

```solidity
address public pendingOwner;

function transferOwnership(address newOwner) external onlyOwner {
    pendingOwner = newOwner;
}

function acceptOwnership() external {
    require(msg.sender == pendingOwner, "NOT_PENDING_OWNER");
    owner = pendingOwner;
    pendingOwner = address(0);
}
```

### PoC

```solidity
function test_PoC_H3_OwnershipLostForever() public {
    address WRONG = address(0xdead);

    vm.prank(OWNER);
    morpho.setOwner(WRONG);
    assertEq(morpho.owner(), WRONG);

    // Original owner locked out
    vm.prank(OWNER);
    vm.expectRevert(bytes(ErrorsLib.NOT_OWNER));
    morpho.enableIrm(address(9999));

    // Can even set to address(0) - permanently ownerless
    vm.prank(WRONG);
    morpho.setOwner(address(0));
    assertEq(morpho.owner(), address(0));
}
```

**Result**: `PASS` - Ownership irrevocably transferred to wrong address, then set to `address(0)`. Protocol becomes permanently ownerless.
