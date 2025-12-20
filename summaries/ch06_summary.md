# Chapter 6: Transactions - Summary

## Overview

Bitcoin transactions are the mechanism for transferring value on the Bitcoin network. Unlike physical cash (bearer tokens), bitcoins don't exist as digital data that can be handed over. Instead, Bitcoin maintains a database on every full node that records who controls which bitcoins. A transaction is the data used to convince full nodes to update their databases.

## Key Components of a Bitcoin Transaction

### 1. Version (4 bytes)
- **Version 1**: Original Bitcoin transaction rules
- **Version 2**: Introduced with BIP68, adds constraints on the sequence field for relative timelocks
- **Version 3**: Proposed for additional policy constraints (not consensus rules)

### 2. Extended Marker and Flag (Segwit)
- **Marker**: Must be 0x00 if witness structure is present
- **Flag**: Must be 0x01 (non-zero) for current protocol
- These fields signal the use of extended (segwit) serialization format

### 3. Inputs
Each input contains:
- **Outpoint**: References a previous transaction output (32-byte txid + 4-byte output index)
- **Input Script**: Legacy field for spending data (empty for native segwit)
- **Sequence**: Multi-purpose field used for:
  - Original transaction replacement (historical, now disabled)
  - Opt-in RBF signaling (BIP125): sequence < 0xfffffffe signals replaceability
  - Relative timelocks (BIP68): for v2+ transactions, sequence < 2^31 enforces time-based spending restrictions

### 4. Outputs
Each output contains:
- **Amount**: 8-byte signed integer in satoshis (100 million satoshis = 1 BTC)
- **Output Script**: Conditions that must be fulfilled to spend the output

**Important Concepts:**
- **Uneconomical outputs**: Outputs where spending costs more in fees than their value
- **Dust policy**: Nodes refuse to relay transactions creating very small outputs (typically <546 satoshis)
- **OP_RETURN outputs**: Can have zero value; used for data storage without bloating UTXO set

### 5. Witness Structure
Introduced with segregated witness (segwit) to solve:
- **Circular dependencies**: Problem where Tx1 needs Tx0's txid, but Tx0's txid depends on signatures
- **Third-party malleability**: Anyone could modify transaction signatures, changing the txid
- **Second-party malleability**: Protocol participants could generate alternative signatures

**Segwit solution**: Witnesses (signatures) are excluded from txid calculation, placed in a separate witness structure.

### 6. Lock Time (4 bytes)
Controls when a transaction can be included in a block:
- **0**: No restriction
- **< 500,000,000**: Block height restriction (must wait until that block height)
- **≥ 500,000,000**: Unix epoch time restriction (must wait until that timestamp, compared against median time past)

## Special Transaction Types

### Coinbase Transactions
The first transaction in each block, created by miners:
- Only one input with null txid (all zeros) and max output index (0xffffffff)
- Coinbase field: 2-100 bytes, arbitrary data (with BIP34 block height prefix)
- Claims block reward = transaction fees + block subsidy
- Outputs require 100 confirmations before spending (maturity rule)

## Transaction Sizing

### Weight Units
- Maximum block weight: 4 million units
- **Weight factors:**
  - Non-witness data: 4x multiplier
  - Witness data: 1x multiplier
- **Vbytes**: 4 weight units = 1 vbyte

This structure incentivizes spending UTXOs (witness data has lower weight) and discourages UTXO creation.

## Serialization Formats

1. **Extended serialization**: Includes marker, flag, and witness structure (used for segwit transactions)
2. **Legacy serialization**: Excludes marker, flag, and witness (required for transactions with empty witness)

## Key Technical Terms

| Term | Definition |
|------|------------|
| **UTXO** | Unspent Transaction Output - bitcoins available to spend |
| **Outpoint** | Reference to a specific output (txid + index) |
| **Segwit** | Segregated Witness - separates signatures from txid calculation |
| **RBF** | Replace-By-Fee - allows replacing unconfirmed transactions with higher fees |
| **CompactSize** | Variable-length integer encoding used in Bitcoin |
| **Dust** | Outputs too small to be economically spent |
| **MTP** | Median Time Past - used for timelock enforcement |

## Data Flow Summary

```
Previous Output → Outpoint → Input → Transaction → Output → Future Spending
     ↓              ↓          ↓          ↓           ↓
   (txid)      (reference)  (unlock)   (transfer)  (lock)
```

The chapter establishes that transactions are requests to update the distributed database of bitcoin ownership, with sophisticated mechanisms for authorization (output scripts/witness programs) and authentication (input scripts/witness structure).
