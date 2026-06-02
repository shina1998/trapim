# FINDING M-6: MetaMorpho Allocator Can Instantly Shift All Deposits to Maximum-Risk Markets

## Submission Fields

- **Target Asset**: MetaMorpho Factory
- **Severity**: Medium
- **Likelihood**: Low
- **Impact**: High

## Finding Title

MetaMorpho.reallocate() allows allocators to shift all vault deposits to the riskiest enabled market within existing caps without any time delay

## Finding Description

### Summary

`MetaMorpho.reallocate()` only enforces `totalWithdrawn == totalSupplied` and per-market supply caps. An allocator (which is a less-trusted role than owner/curator) can instantly move all vault deposits from safe, low-LLTV markets to high-risk, high-LLTV markets, maximizing the vault's exposure to potential bad debt.

### Finding Description

In `metamorpho/src/MetaMorpho.sol`, the `reallocate()` function:

```solidity
function reallocate(MarketAllocation[] calldata allocations) external onlyAllocatorRole {
    uint256 totalSupplied;
    uint256 totalWithdrawn;

    for (uint256 i; i < allocations.length; ++i) {
        // ... withdraw from some markets, supply to others ...
        // Only checks: market is enabled, supply <= cap
    }

    require(totalWithdrawn == totalSupplied, ErrorsLib.InconsistentReallocation());
}
```

The function:
- Only checks that `totalWithdrawn == totalSupplied` (zero-sum)
- Only checks that each market stays within its `cap`
- Does NOT require a timelock for reallocation
- Does NOT limit how much can be moved in a single call
- Does NOT restrict which direction funds can be moved

While supply cap changes go through the timelock (1 day to 2 weeks), reallocation within existing caps is **instant**.

### Impact

**Vault depositors' funds moved to high-risk markets.** Attack scenario:

1. A MetaMorpho vault has two enabled markets:
   - Market A: USDC/ETH, 60% LLTV, cap = 10M (safe, liquid)
   - Market B: USDC/SHITCOIN, 98% LLTV, cap = 10M (risky)
2. Currently: 10M in Market A, 0 in Market B
3. Compromised allocator calls `reallocate()`: withdraw 10M from A, supply 10M to B
4. Check passes: `totalWithdrawn (10M) == totalSupplied (10M)`
5. Cap check passes: Market B supply (10M) <= cap (10M)
6. SHITCOIN crashes -> borrowers default -> bad debt of 9.8M
7. Vault depositors lose nearly everything

### Recommendation

1. Add a rate limit on reallocation (max % that can be moved per time period)
2. Require a timelock for reallocations above a certain threshold
3. Allow guardian to set per-market allocation bounds (min/max)
4. Implement a cooldown period between reallocations

### PoC

This is a logic-level demonstration since MetaMorpho requires a full deployment:

```
1. Vault has Market A (safe, 60% LLTV) cap=1M and Market B (risky, 98% LLTV) cap=1M
2. Allocator calls reallocate: withdraw 1M from A, supply 1M to B
3. Check: totalWithdrawn == totalSupplied -> PASSES
4. Cap check: Market B supply <= cap -> PASSES
5. All vault deposits now in risky market
6. Token crash -> bad debt -> suppliers lose funds
```

**Result**: Logic verified - `reallocate()` has no restrictions beyond zero-sum and caps.
