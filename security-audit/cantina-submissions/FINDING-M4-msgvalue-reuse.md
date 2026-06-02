# FINDING M-4: Bundler msg.value Reusability Across Delegatecalls

## Submission Fields

- **Target Asset**: EthereumBundler
- **Severity**: Low
- **Likelihood**: Low
- **Impact**: Medium

## Finding Title

BaseBundler multicall delegatecalls preserve msg.value across all operations, enabling potential double-spend if future extensions use msg.value

## Finding Description

### Summary

All bundler functions are `payable` because they are `delegatecall`ed from the `payable multicall()` function. The `msg.value` remains constant across all delegatecalls in a multicall batch, meaning the same ETH value can be "checked" multiple times. While current implementations safely use `address(this).balance`, any future extension that checks `msg.value` would be vulnerable to double-spending.

### Finding Description

In `morpho-blue-bundlers/src/BaseBundler.sol`, lines 51-72:

```solidity
function multicall(bytes[] memory data) external payable {
    _initiator = msg.sender;
    _multicall(data);
    _initiator = UNSET_INITIATOR;
}

function _multicall(bytes[] memory data) internal {
    for (uint256 i; i < data.length; ++i) {
        (bool success, bytes memory returnData) = address(this).delegatecall(data[i]);
        if (!success) _revert(returnData);
    }
}
```

The comment in the contract warns:
> "All functions delegatecalled must be `payable` if `msg.value` is non-zero. It is recommended not to rely on `msg.value` as the same value can be reused for multiple calls."

Current safe implementations (e.g., `WNativeBundler.wrapNative()`):
```solidity
amount = Math.min(amount, address(this).balance); // Uses balance, not msg.value
```

But the `reallocateTo()` function in `MorphoBundler.sol` uses `value` parameter:
```solidity
IPublicAllocator(publicAllocator).reallocateTo{value: value}(vault, withdrawals, supplyMarketParams);
```

### Impact

Currently low risk because existing implementations use `address(this).balance`. However, this is a latent vulnerability that becomes exploitable if any future bundler extension uses `msg.value` instead of `address(this).balance` to determine ETH amounts.

### Recommendation

Add explicit documentation to all bundler extension guidelines warning against `msg.value` usage, or implement a mechanism that tracks spent ETH and reduces available balance across delegatecalls.
