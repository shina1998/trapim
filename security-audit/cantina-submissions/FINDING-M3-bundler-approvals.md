# FINDING M-3: Bundler Grants Persistent Max Token Approvals

## Submission Fields

- **Target Asset**: EthereumBundler
- **Severity**: Low
- **Likelihood**: Low
- **Impact**: Medium

## Finding Title

BaseBundler._approveMaxTo() sets permanent type(uint256).max approvals that persist across all transactions

## Finding Description

### Summary

`BaseBundler._approveMaxTo()` grants `type(uint256).max` token approval to spenders (Morpho, ERC4626 vaults, etc.) that persists indefinitely across all transactions. If any approved spender contract is compromised or has a future vulnerability, all approved token types can be drained from the bundler.

### Finding Description

In `morpho-blue-bundlers/src/BaseBundler.sol`, lines 92-97:

```solidity
function _approveMaxTo(address asset, address spender) internal {
    if (ERC20(asset).allowance(address(this), spender) == 0) {
        ERC20(asset).safeApprove(spender, type(uint256).max);
    }
}
```

This is called from many bundler functions: `morphoSupply()`, `morphoSupplyCollateral()`, `morphoRepay()`, `morphoFlashLoan()`, `erc4626Deposit()`, `erc4626Mint()`, `aaveV2Repay()`, `aaveV3Repay()`, etc.

Once set, the approval is **never revoked**. It persists permanently because:
1. The check `allowance == 0` prevents re-approval but never resets to 0
2. There is no function to revoke approvals
3. The `type(uint256).max` value is assumed to be "large enough to never need increasing"

### Impact

If any approved spender contract (e.g., a future Morpho upgrade, an ERC4626 vault, or an Aave pool) has a vulnerability, all token types that have been approved through the bundler can be drained. The bundler is designed to not hold tokens between transactions (mitigating factor), but:
- Tokens could be in transit during multicall sequences
- Leftover dust from rounding could accumulate
- A malicious multicall could transfer tokens in and have the spender drain them before the next operation

### Recommendation

Reset approvals to 0 after each operation, or use exact approval amounts instead of `type(uint256).max`.
