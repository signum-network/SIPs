---
sip: 63
title: NFT ownership registry
description: A registry contract that makes the owners of SRC-40 NFTs readable on-chain
author: ohager
discussions-to: https://github.com/signum-network/SIPs/issues/113
status: Draft
type: Standard
category: SRC
created: 2026-12-27
requires: 38, 40
---

## Abstract

This SIP defines a smart contract that records the owner of NFTs in its key-key-value maps ([SIP-38](./sip-38.md)). With it, any node can answer "which NFTs does account X own?" and "how many?", and other smart contracts can check who owns an NFT.

NFT contracts according to [SIP-40](./sip-40.md) cannot report to such a registry themselves. An authorized account, the *registrar*, therefore keeps it up to date. The registry is an index: the NFT contract itself always remains authoritative.

This SIP specifies the maps, the messages and their processing rules. A reference contract is live on mainnet.

## Motivation

An SRC-40 NFT keeps its owner in its own contract memory. This has two consequences:

- **No index.** A node cannot list the NFTs of an account without reading the memory of every NFT contract. Wallets, explorers and marketplaces depend on an off-chain indexer and its API.
- **Not readable for contracts.** A smart contract cannot read the memory of another contract. It can read the maps of another contract, but SRC-40 NFTs do not use maps.

Use cases that need ownership on-chain:

- **Wallets and explorers** show the NFTs of an account with nothing but a node.
- **Token gating.** A contract grants access, discounts or rewards to the holders of an NFT.
- **Holder rules.** A contract checks how many NFTs an account owns.

A common interface lets all of them work with any registry in the same way.

## Specification

The key words “MUST”, “MUST NOT”, “REQUIRED”, “SHALL”, “SHALL NOT”, “SHOULD”, “SHOULD NOT”, “RECOMMENDED”, “MAY”, and “OPTIONAL” in this document are to be interpreted as described in RFC 2119.

### Roles

| Role | Permission |
| --- | --- |
| Creator | The account that deployed the registry. Sets the registrar and the allowed code hashes. |
| Registrar | Reports owners. One account at a time; MAY be a smart contract. |
| Reader | Anyone. Reading needs no permission and no transaction. |

### Maps

All keys and values are unsigned 64-bit integers.

| Key 1 | Key 2 | Value |
| --- | --- | --- |
| `1` | NFT ID | Account ID of the owner |
| `2` | Owner ID | Number of NFTs |
| `3` | Code hash ID | `1` = allowed, otherwise not allowed |
| Owner ID | NFT ID | `1` = owned, `0` or unset = not owned |

- **Burned NFTs** are owned by account `0`. They are listed and counted like those of any other owner: `[0][NFT ID]` is `1` and `[2][0]` is the number of burned NFTs.
- **Unknown NFTs.** An unset map value reads as `0`. `[1][NFT ID]` is therefore `0` for burned *and* for unknown NFTs. Readers MUST treat an NFT as burned only if `[0][NFT ID]` is `1`.
- **Reserved IDs.** Owner IDs from 1 to 1023 are reserved for map keys. For such an owner the registry MUST set `[1][NFT ID]` only, without list and count.

### Messages

Messages are binary: a sequence of 64-bit integers, little endian. The first one is the method. The amount sent MUST be at least the activation amount of the contract.

| Method | Message | Sender |
| --- | --- | --- |
| Register owners | `[1, count, 0, 0, nftId, ownerId, nftId, ownerId, ...]` | Registrar |
| Set registrar | `[2, accountId]` | Creator |
| Set code hash | `[3, codeHashId, 1 or 0]` | Creator |

The registry MUST ignore messages from any other sender and unknown methods.

A message holds at most 60 pairs, which follows from the limit of 1000 bytes. A registry MUST ignore a message with a larger `count` as a whole.

### Registering an owner

For every pair of NFT ID and new owner, in the given order:

1. The NFT is *known* if `[1][NFT ID]` is not `0` or `[0][NFT ID]` is `1`.
2. If the NFT is known and has this owner already, nothing changes.
3. If the NFT is not known, the code hash ID of the contract with this ID MUST be allowed in map `3`. Otherwise the pair is skipped. The remaining pairs are still processed.
4. If the NFT is known, it is removed from its previous owner: `[previous owner][NFT ID]` is set to `0` and `[2][previous owner]` is reduced by 1.
5. `[1][NFT ID]` is set to the new owner, `[new owner][NFT ID]` to `1`, and `[2][new owner]` is increased by 1.

Steps 4 and 5 change no list and no count of reserved owner IDs.

Revoking a code hash blocks new NFTs only. Entries that exist already MUST remain updatable.

### Requirements for registrars

- The registrar MUST take the owner from the NFT contract itself and MUST NOT rely on transactions or messages alone.
- The registrar MUST NOT send two different owners of the same NFT within one block. Messages of the same block are not processed in the order they were sent.
- The registrar SHOULD report changes promptly and SHOULD compare the registry with the NFT contracts regularly.

### Reading from a node

| Question | Request |
| --- | --- |
| Who owns an NFT? | `getATMapValue&at=<registry>&key1=1&key2=<NFT ID>` |
| How many NFTs does an account own? | `getATMapValue&at=<registry>&key1=2&key2=<account ID>` |
| Which NFTs does an account own? | `getATMapValues&at=<registry>&key1=<account ID>&value=1` |
| Is an NFT burned? | `getATMapValue&at=<registry>&key1=0&key2=<NFT ID>` |

`getATMapValues` returns the list in pages (`firstIndex`, `lastIndex`). Nodes sort the entries by height only, so entries of the same block can be missing or appear twice across pages, depending on the database. Clients that read more than one page SHOULD remove duplicates and compare the result with the count in map `2`.

### Reading from a smart contract

In SmartC:

```c
// Does the account own this NFT?
if (getExtMapValue(1, nftId, REGISTRY) == account) { ... }

// Does the account own any NFT?
if (getExtMapValue(2, account, REGISTRY) > 0) { ... }
```

Contracts that compare with an owner MUST make sure that `account` is not `0`, as unknown NFTs read as `0`.

Contracts cannot list the NFTs of an account.

## Rationale

- **A registrar instead of self-registration.** SRC-40 contracts are immutable and send their messages to fixed tracker addresses. Existing NFTs can never report to a new contract, and a contract cannot read the owner from their memory. An authorized reporter is the only way to include them.
- **Code hash check.** A contract can read the code hash of another contract. The registry uses this to accept genuine NFT contracts only, so that a registrar cannot add arbitrary IDs.
- **Several code hashes.** New versions of NFT contracts can be added without a new registry.
- **The owner as first key.** Nodes can filter map entries by the first key only. With the owner as first key, one request returns the NFTs of an account.
- **A separate count.** Contracts cannot iterate over a map. The count also lets clients check whether a list is complete.
- **Entries set to 0.** Map entries cannot be deleted. The filter `value=1` hides former owners.
- **Batches.** Up to 60 NFTs per message keep the costs of the first import low.
- **No payout.** The contract keeps surplus gas for later messages. This avoids code that can move funds.

### Alternatives considered

- **Aliases or an off-chain API.** Neither can be read by smart contracts.
- **A protocol-level owner.** SIP-60 (draft) proposes an owner that nodes index themselves. This would be the better source for future NFT contracts. It does not help for existing ones, as their owner cannot be moved to the protocol.

## Backwards Compatibility

No consensus change is needed. Existing NFT contracts, wallets and marketplaces work as before. SRC-40 NFTs need no action by their owners.

## Reference Implementation

| | |
| --- | --- |
| Contract ID | [7396805537704757103](https://chain.signum.network/address/7396805537704757103) |
| Address | S-KKVH-GBBS-XH83-8VPBF |
| Code hash ID | 5731840049659959155 |
| Full hash of the creation transaction | 6fc7885372bba66694dc38f115edb9c115e2497c0fe6ab2c386922cc19fd4981 |
| Creation block | 1620356 |
| Creator and registrar | S-UX3P-7XME-MQBR-3BQRZ |
| Allowed code hash | 15155055045342098571 (SRC-40) |
| Activation amount | 0.65 SIGNA |

The registry was deployed on 2026-12-26. The import of the existing NFTs started on the same day.

Costs, without transaction fees:

| Item | SIGNA |
| --- | --- |
| Base costs per message | 0.17 |
| First registration, per NFT | 0.27 |
| Change of owner, per NFT (at most) | 0.32 |
| Unchanged entry, per NFT | 0.10 |

A full batch of 60 new NFTs costs 16.42 SIGNA on mainnet. The other values were measured in a simulator.

The project files for [SmartC Studio](https://smartc-studio.signum-network.dev/) and instructions to import, verify and deploy the contract are in [SRC/src-63](../SRC/src-63/README.md).

Source code in SmartC:

```c
#program name NftOwnershipRegistry
#program description Maps SIP-40 NFTs to their owners. Maps: [1][nft]=owner, [2][owner]=count, [3][codeHash]=allowed, [owner][nft]=1 while owned. Owner 0 means burned.
#program activationAmount 6500_0000

#pragma maxAuxVars 4
#pragma optimizationLevel 3
#pragma version 2.3.0

// ---- METHOD CODES ----
// [1, count, 0, 0, nftId, ownerId, nftId, ownerId, ...]   registrar only
#define REGISTER_BATCH 1
// [2, accountId]                                          creator only
#define SET_REGISTRAR 2
// [3, codeHashId, 0|1]                                    creator only
#define SET_CODE_HASH 3

// ---- MAP KEYS ---- (public interface, never change after deployment)
#define MAP_OWNER 1
#define MAP_COUNT 2
#define MAP_CODE_HASH 3

// Burned NFTs are owned by account 0 and listed like those of any other owner.
#define BURN_ADDRESS 0
// Owner ids from 1 up to this limit would collide with the map keys above when
// used as first key. They get no list and no count.
#define FIRST_REGULAR_ID 1024
// A message has at most 1000 bytes: one header page and 30 pages of two pairs.
#define MAX_BATCH_SIZE 60

// ---- INITIALIZABLE ----
long registrar;

#ifdef TESTBED
    const registrar = TESTBED_registrar;
#endif

struct TXINFO {
    long txId;
    long sender;
    long message[4];
} currentTx;

long pairs[4];

void main() {
    while ((currentTx.txId = getNextTx()) != 0) {
        currentTx.sender = getSender(currentTx.txId);
        readMessage(currentTx.txId, 0, currentTx.message);
        switch (currentTx.message[0]) {
            case REGISTER_BATCH:
                registerBatch(currentTx.message[1]);
                break;
            case SET_REGISTRAR:
                setRegistrar(currentTx.message[1]);
                break;
            case SET_CODE_HASH:
                setCodeHash(currentTx.message[1], currentTx.message[2]);
                break;
        }
    }
}

// ---- HANDLERS ----

void registerBatch(long count) {
    if (currentTx.sender != registrar || count > MAX_BATCH_SIZE) {
        return;
    }
    long page = 1;
    while (count > 0) {
        readMessage(currentTx.txId, page, pairs);
        _register(pairs[0], pairs[1]);
        if (count > 1) {
            _register(pairs[2], pairs[3]);
        }
        count -= 2;
        ++page;
    }
}

void setRegistrar(long accountId) {
    if (currentTx.sender == getCreator()) {
        registrar = accountId;
    }
}

void setCodeHash(long codeHashId, long isAllowed) {
    // Accounts that are no contracts report code hash 0.
    if (currentTx.sender == getCreator() && codeHashId != 0) {
        setMapValue(MAP_CODE_HASH, codeHashId, isAllowed);
    }
}

// ---- HELPERS ----

void _register(long nftId, long newOwner) {
    long oldOwner = getMapValue(MAP_OWNER, nftId);
    // An unset owner reads as 0 as well, only the list tells it from burned.
    long isKnown = 1;
    if (oldOwner == BURN_ADDRESS) {
        isKnown = getMapValue(BURN_ADDRESS, nftId);
    }

    if (isKnown) {
        if (oldOwner == newOwner) {
            return;
        }
        if (!_isReserved(oldOwner)) {
            setMapValue(oldOwner, nftId, 0);
            setMapValue(MAP_COUNT, oldOwner, getMapValue(MAP_COUNT, oldOwner) - 1);
        }
    } else if (getMapValue(MAP_CODE_HASH, getCodeHashOf(nftId)) != 1) {
        // Checked for new NFTs only. Revoking a code hash must not freeze the
        // entries that exist already.
        return;
    }

    setMapValue(MAP_OWNER, nftId, newOwner);
    if (!_isReserved(newOwner)) {
        setMapValue(newOwner, nftId, 1);
        setMapValue(MAP_COUNT, newOwner, getMapValue(MAP_COUNT, newOwner) + 1);
    }
}

long _isReserved(long accountId) {
    return accountId > 0 && accountId < FIRST_REGULAR_ID;
}
```

## Security Considerations

The registry is as trustworthy as its registrar and its creator. It proves that an entry was reported by the registrar, not that it is correct.

| Threat | Mitigation |
| --- | --- |
| **Wrong owner reported**, by mistake or on purpose. | The contract cannot detect it. Anyone can compare an entry with the memory of the NFT contract. Contracts MUST NOT use the registry as the only protection of significant value. |
| **Registrar key stolen.** | The creator replaces the registrar. The new one corrects the entries. |
| **Creator key stolen or lost.** | The creator cannot be changed. A stolen key controls the registry for good; a lost one freezes registrar and code hashes. In both cases a new registry is needed. Creator and registrar SHOULD be different accounts, and the creator key SHOULD be kept offline. |
| **Outdated entries.** The registry lags behind the NFT contract by several blocks, or longer if the registrar is offline. | Trades MUST rely on the NFT contract. Contracts that grant something to holders have to expect that an NFT was sold shortly before. |
| **Same NFT used twice.** A holder claims a benefit, sells the NFT, and the buyer claims it again. | Contracts SHOULD record claims per NFT ID, not per account. |
| **Unknown read as burned.** | Both read as `0` in map `1`. Readers check `[0][NFT ID]`. |
| **Missing entries.** | A missing entry only means that the NFT was not reported. |
| **Manipulated NFT contracts.** | Only contracts with an allowed code hash are accepted. The creator MUST review the code before allowing a hash. |
| **Contract runs out of gas.** It pauses, possibly in the middle of an update; owner, list and count of one NFT may then contradict each other. | It continues with the next payment that covers the activation amount. Registrars SHOULD send enough for the worst case. |
| **Imitated registries.** Anyone can deploy the same code. | The code hash proves the code, not the operator. Readers MUST use a known contract ID. |

## Test Cases

`A` and `B` are regular accounts, `N` is a contract with an allowed code hash.

| Case | Expected |
| --- | --- |
| Register new `N` for `A` | `[1][N]` = `A`, `[A][N]` = 1, `[2][A]` + 1 |
| Register `N` for `A` again | Nothing changes |
| Register `N` for `B` | `[1][N]` = `B`, `[A][N]` = 0, `[B][N]` = 1, `[2][A]` - 1, `[2][B]` + 1 |
| Register `N` for `0` | `[1][N]` = 0, `[0][N]` = 1, `[2][0]` + 1 |
| Register `N` for `0` again | Nothing changes |
| Register new `N` for `5` (reserved) | `[1][N]` = 5, no list, no count |
| Register a contract whose code hash is not allowed, or an ordinary account | Skipped, following pairs are processed |
| Register `N` for `B` after its code hash was revoked | Updated |
| `count` = 61 | Whole message ignored |
| Register by anyone but the registrar | Ignored |
| Set registrar or code hash by anyone but the creator | Ignored |

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
