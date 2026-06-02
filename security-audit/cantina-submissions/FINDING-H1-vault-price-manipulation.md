# FINDING H-1: ERC4626 Vault Oracle Price Manipulation via Flash Loans

## Submission Fields

- **Target Asset**: Morpho Chainlink Oracle V2 Factory
- **Severity**: High
- **Likelihood**: Medium
- **Impact**: High

## Finding Title

MorphoChainlinkOracleV2.price() uses live vault.convertToAssets() which is atomically manipulable via flash loan donation attacks

## Finding Description

### Summary

`MorphoChainlinkOracleV2.price()` calls `vault.convertToAssets()` in real-time to price collateral. If the base or quote vault is susceptible to donation attacks (direct token transfers inflate the share-to-asset ratio), an attacker can use a flash loan to inflate the oracle price by 100x+ within a single transaction, borrow against the inflated value, then drain the protocol.

### Finding Description

In `morpho-blue-oracles/src/morpho-chainlink/MorphoChainlinkOracleV2.sol`, lines 150-155:

```solidity
function price() external view returns (uint256) {
    return SCALE_FACTOR.mulDiv(
        BASE_VAULT.getAssets(BASE_VAULT_CONVERSION_SAMPLE) * BASE_FEED_1.getPrice() * BASE_FEED_2.getPrice(),
        QUOTE_VAULT.getAssets(QUOTE_VAULT_CONVERSION_SAMPLE) * QUOTE_FEED_1.getPrice() * QUOTE_FEED_2.getPrice()
    );
}
```

`BASE_VAULT.getAssets()` calls `vault.convertToAssets(shares)` from `VaultLib.sol`:

```solidity
function getAssets(IERC4626 vault, uint256 shares) internal view returns (uint256) {
    if (address(vault) == address(0)) return 1;
    return vault.convertToAssets(shares);
}
```

For many ERC4626 vaults, `convertToAssets()` is computed as `shares * totalAssets / totalShares`. If `totalAssets` includes the vault's token balance (as most implementations do), a direct token transfer (donation) to the vault inflates `totalAssets` without increasing `totalShares`, thereby inflating the conversion rate.

The constructor comment warns:
> "vaults that can receive donations shouldn't be used as loan/quote assets"

However, market creation on Morpho Blue is **permissionless** via `createMarket()`. Anyone can create a market with a vulnerable oracle configuration.

### Impact

**Critical loss of funds.** Full attack path:

1. Attacker flash loans 10,000 tokens
2. Donates them directly to the ERC4626 vault (`transfer()`, not `deposit()`)
3. `convertToAssets(1e18)` jumps from 1e18 to 101e18 (101x inflation)
4. Attacker calls `borrow()` on the Morpho market using the inflated oracle price
5. Borrows 100x more loan tokens than their collateral is actually worth
6. Withdraws the donation from the vault (or the flash loan reverts and restores it)
7. Repays the flash loan, keeping the overborrowed funds

The entire attack executes atomically in a single transaction. The overborrowed position is immediately undercollateralized, and the bad debt is socialized to all suppliers.

### Recommendation

1. **Use TWAP or time-weighted conversion rates** instead of spot `convertToAssets()` for vault-based pricing.
2. **Validate that oracle price hasn't changed more than X% within a single block** (manipulation detection).
3. **Restrict market creation** to only allow whitelisted oracle configurations, or add a mandatory review process for oracle parameters.

### PoC

```solidity
function test_PoC_H1_VaultPriceManipulation() public {
    DonationVulnerableVault vault = new DonationVulnerableVault(loanToken);

    // Initial deposit: 100 tokens = 100 shares
    loanToken.setBalance(address(this), 100e18);
    loanToken.approve(address(vault), 100e18);
    vault.deposit(100e18, address(this));

    uint256 priceBefore = vault.convertToAssets(1e18);

    // Flash loan attack: donate 10,000 tokens directly
    loanToken.setBalance(address(this), 10_000e18);
    loanToken.transfer(address(vault), 10_000e18);

    uint256 priceAfter = vault.convertToAssets(1e18);
    uint256 inflationFactor = priceAfter / priceBefore;

    assertTrue(inflationFactor >= 100, "Price inflated >= 100x");
}
```

**Result**: `PASS` - Share price inflated from 1e18 to 101e18 (101x) via a single direct transfer.
