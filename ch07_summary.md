# Chapter 7: Authorization and Authentication — Summary

## Overview

Chapter 7 explains how Bitcoin determines **who** is allowed to spend bitcoins (authorization) and **how** the network verifies that a spender is legitimate (authentication). It traces the evolution from simple public key payments to the modern taproot system, covering Bitcoin's scripting language, timelocks, segregated witness, and advanced constructs like MAST.

## Key Topics

### Transaction Scripts and the Script Language

Bitcoin uses a stack-based programming language called **Script** for transaction validation. Script is deliberately **Turing incomplete** (no loops or complex flow control) to prevent denial-of-service attacks, and it is **stateless**, meaning all information needed for execution is self-contained within the script and transaction.

Transactions are validated by combining two scripts:
- **Output script**: specifies conditions that must be met to spend a UTXO (set by the receiver).
- **Input script**: provides the data that satisfies those conditions (provided by the spender).

Scripts execute on a stack using push/pop operations, with the transaction being valid if the top of the stack is `TRUE` after execution.

### Pay to Public Key Hash (P2PKH)

The most common legacy transaction type. The output script contains a hash of the recipient's public key. To spend, the recipient provides their public key and a digital signature. The script verifies the public key matches the hash and that the signature is valid.

### Scripted Multisignatures

Multisignature scripts require **t-of-k** signatures (e.g., 2-of-3) to spend funds. They use `OP_CHECKMULTISIG`, which has an historical oddity: it pops one extra item from the stack (the "dummy element"), requiring an `OP_0` workaround that became a consensus rule.

### Pay to Script Hash (P2SH)

Introduced in 2012, P2SH simplifies complex scripts by replacing the full script in the output with a **hash commitment**. The actual script (the "redeem script") is only revealed when spending. Benefits include:
- Simpler addresses (base58check starting with "3")
- Shifts fee burden from sender to recipient
- Reduces UTXO set bloat

### Data Recording with OP_RETURN

`OP_RETURN` outputs allow embedding non-payment data (e.g., document hashes for proof-of-existence) in transactions. These outputs are **provably unspendable** and are not stored in the UTXO set, avoiding permanent bloat.

### Timelocks

The chapter covers four timelock mechanisms:

1. **Transaction lock time**: Prevents a transaction from being included in a block before a specified time/block height, but doesn't prevent the spender from creating a conflicting transaction.
2. **OP_CHECKLOCKTIMEVERIFY (OP_CLTV)**: A per-output **absolute** timelock (BIP65). Restricts a UTXO so it cannot be spent until a specific block height or time.
3. **Relative timelocks (sequence-based)**: Transaction-level relative timelocks using the `sequence` field (BIP68).
4. **OP_CHECKSEQUENCEVERIFY (OP_CSV)**: A script-level **relative** timelock (BIP112). Restricts spending until a certain number of blocks or seconds have elapsed since the UTXO was confirmed. Essential for off-chain protocols like Lightning Network.

### Flow Control (Conditional Clauses)

Bitcoin Script supports `OP_IF`, `OP_ELSE`, `OP_ENDIF`, and `OP_NOTIF` for branching logic, enabling scripts with multiple execution paths. `VERIFY` opcodes serve as guard clauses that halt execution on failure. Nested conditionals can create complex "mazes" of redemption paths.

### Complex Script Example

A practical example demonstrates Mohammed's company account combining multisig and timelocks with three execution paths:
1. **Immediate**: 2-of-3 multisig among partners.
2. **After 30 days**: Lawyer + 1-of-3 partner signatures.
3. **After 90 days**: Lawyer alone.

### Segregated Witness (Segwit)

Segwit moves signature data into a separate **witness structure** outside the traditional transaction input:
- **P2WPKH**: Segwit equivalent of P2PKH — a 20-byte witness program.
- **P2WSH**: Segwit equivalent of P2SH — a 32-byte witness program (using SHA256 for stronger 128-bit security vs. P2SH's 80-bit).
- **Nested segwit (P2SH-P2WPKH / P2SH-P2WSH)**: Embeds segwit programs inside P2SH for backward compatibility with older wallets.

### Merklized Alternative Script Trees (MAST)

MAST uses merkle trees to commit to multiple spending conditions efficiently. Only the condition actually used needs to be revealed, providing:
- **Lower cost**: Logarithmic growth in proof size vs. linear for `OP_IF` chains.
- **Greater capacity**: Supports billions of conditions with minimal overhead.
- **Better privacy**: Unused conditions remain hidden, and the total number of conditions is not disclosed.

### Pay to Contract (P2C)

P2C uses **key tweaking** — adding a hash of some data (e.g., a contract description) to a public key. The receiver can still spend by tweaking their private key. This is private by default and forms the foundation for taproot.

### Scriptless Multisignatures and Threshold Signatures

Unlike scripted multisig, **scriptless multisignatures** combine partial keys and partial signatures so the result looks identical to a single-key transaction. This provides:
- **Constant size**: Regardless of participant count.
- **Full privacy**: No way to distinguish single-signer from multi-signer transactions.
- **Trade-offs**: Requires more interaction rounds and makes it impossible to prove who signed (which can reduce auditability).

### Taproot

Activated in November 2021, taproot combines P2C and MAST. A public key is tweaked with the merkle root of a script tree, enabling two spending paths:
- **Keypath spending**: A single signature satisfies the output — used for the common case (mutual satisfaction). Indistinguishable from any other single-key spend.
- **Scriptpath spending**: Reveals the internal key, a leaf script, and merkle proof — used when parties disagree or special conditions apply.

### Tapscript

Tapscript is the updated Script language used within taproot's script tree. Key changes:
- Replaces `OP_CHECKMULTISIG` with `OP_CHECKSIGADD` for compatibility with schnorr batch validation.
- All signatures use the **schnorr** algorithm (BIP340).
- Failed signature checks must be fed `OP_FALSE` (not a dummy signature).
- Unused opcodes are redefined as `OP_SUCCESSx` to enable future soft fork upgrades.

## Progression of Bitcoin's Authorization Model

| Era | Mechanism | Key Innovation |
|-----|-----------|---------------|
| Original | Pay to Public Key | Direct public key in output |
| Early | P2PKH | Hash-based addresses |
| 2012 | P2SH | Script hash commitments |
| 2015-2016 | OP_CLTV / OP_CSV | Absolute and relative timelocks |
| 2017 | Segwit v0 (P2WPKH/P2WSH) | Witness separation, malleability fix |
| 2021 | Taproot + Tapscript | MAST, schnorr signatures, keypath/scriptpath spending |
