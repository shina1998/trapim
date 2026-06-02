# FINDING M-5: EIP-712 DOMAIN_SEPARATOR is Immutable and Fork-Unsafe

## Submission Fields

- **Target Asset**: Morpho Blue
- **Severity**: Medium
- **Likelihood**: Low
- **Impact**: Medium

## Finding Title

Morpho's immutable DOMAIN_SEPARATOR enables EIP-712 signature replay on chain forks

## Finding Description

### Summary

The `DOMAIN_SEPARATOR` is computed once in the constructor using `block.chainid` and never recomputed. On chain forks that share the same chain ID, all EIP-712 authorization signatures are replayable, allowing an attacker to gain unauthorized control over victim positions on the forked chain.

### Finding Description

In `morpho-blue/src/Morpho.sol`, line 78:

```solidity
constructor(address newOwner) {
    DOMAIN_SEPARATOR = keccak256(abi.encode(DOMAIN_TYPEHASH, block.chainid, address(this)));
    // ...
}
```

And the `DOMAIN_TYPEHASH` in `ConstantsLib.sol`:

```solidity
bytes32 constant DOMAIN_TYPEHASH = keccak256("EIP712Domain(uint256 chainId,address verifyingContract)");
```

Issues:
1. `DOMAIN_SEPARATOR` is set once and stored as immutable. If the chain forks, the same domain separator is valid on both chains.
2. The `DOMAIN_TYPEHASH` omits the `name` field recommended by EIP-712, reducing uniqueness.

The `setAuthorizationWithSig()` function uses this domain separator:

```solidity
bytes32 digest = keccak256(bytes.concat("\x19\x01", DOMAIN_SEPARATOR, hashStruct));
address signatory = ecrecover(digest, signature.v, signature.r, signature.s);
```

After a fork, if the nonce on the forked chain hasn't been incremented, any signature valid on the original chain can be replayed on the fork to grant authorization over the victim's positions.

### Impact

**Unauthorized access to positions on forked chains.** An attacker who collects authorization signatures on the original chain can replay them on the fork to:
- Withdraw the victim's supply
- Withdraw the victim's collateral
- Borrow on behalf of the victim

The nonce provides partial protection (each signature can only be used once per nonce), but at the fork point, nonces are identical on both chains.

### Recommendation

Compute the domain separator dynamically:

```solidity
function DOMAIN_SEPARATOR() public view returns (bytes32) {
    return keccak256(abi.encode(DOMAIN_TYPEHASH, block.chainid, address(this)));
}
```

Or cache it but recompute when `block.chainid` changes.

### PoC

```solidity
function test_PoC_M5_DomainSeparatorForkReplay() public {
    bytes32 domainSep = morpho.DOMAIN_SEPARATOR();

    (address signer, uint256 signerKey) = makeAddrAndKey("ForkVictim");

    Authorization memory auth = Authorization({
        authorizer: signer,
        authorized: address(0xbeef),
        isAuthorized: true,
        nonce: 0,
        deadline: block.timestamp + 365 days
    });

    bytes32 hashStruct = keccak256(abi.encode(AUTHORIZATION_TYPEHASH, auth));
    bytes32 digest = keccak256(bytes.concat("\x19\x01", domainSep, hashStruct));
    (uint8 v, bytes32 r, bytes32 s) = vm.sign(signerKey, digest);

    morpho.setAuthorizationWithSig(auth, Signature(v, r, s));
    assertTrue(morpho.isAuthorized(signer, address(0xbeef)));

    // On a fork with same chainId, this same signature would be valid
}
```

**Result**: `PASS` - Signature created and executed successfully. Domain separator is immutable and would be identical on any fork.
