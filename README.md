# Watch Indexer

A decentralized blockchain platform for verifying and tracking watch ownership, provenance, and authenticity using Stacks smart contracts. Watch Indexer provides a secure, transparent mechanism for digital watch certification and transfer.

## Overview

Watch Indexer enables:
- Cryptographic verification of watch authenticity
- Transparent ownership history tracking
- Secure digital certification of timepieces
- Immutable record of watch provenance
- Low-cost, blockchain-based watch registry

## Architecture

```mermaid
graph TD
    A[Watch Owner] -->|Register Watch| B[Digital Certificate]
    B -->|Transfer Ownership| C[New Owner]
    A -->|Verify Authenticity| D[Provenance Check]
    D -->|Validate History| E[Blockchain Record]
    E --> F[Manufacturer Verification]
    E --> G[Previous Ownership Log]
```

The system uses multiple data maps to track:
- Watch digital certificates
- Ownership transfer history
- Authentication status
- Manufacturer and model details
- Verification records

## Contract Documentation

### Main Contract: watch-indexer

Core functionalities:

1. **Watch Registration**
   - Create digital watch certificates
   - Record manufacturer details
   - Initial ownership assignment

2. **Ownership Management**
   - Transfer watch ownership
   - Track ownership history
   - Verify current and previous owners

3. **Authentication Verification**
   - Validate watch serial numbers
   - Check manufacturer signatures
   - Maintain immutable provenance records

## Getting Started

### Prerequisites
- Clarinet installation
- Stacks wallet
- STX tokens for transactions

### Basic Usage

**1. Register a Watch**
```clarity
(contract-call? .watch-indexer register-watch 
    "Rolex Submariner" 
    "G123456" 
    'SP2J6ZY48GV1EZ5V2V5RB9MP66SW86PYKKNRV9EJ7 ;; Manufacturer
)
```

**2. Transfer Watch Ownership**
```clarity
(contract-call? .watch-indexer transfer-watch 
    u1 ;; watch-id
    'SP2J6ZY48GV1EZ5V2V5RB9MP66SW86PYKKNRV9EJ7 ;; New Owner
)
```

**3. Verify Watch Authenticity**
```clarity
(contract-call? .watch-indexer verify-watch 
    u1 ;; watch-id
)
```

## Function Reference

### Watch Management Functions
- `register-watch`: Create new watch certificate
- `transfer-watch`: Change watch ownership
- `update-watch-details`: Modify watch metadata

### Verification Functions
- `verify-watch`: Check watch authenticity
- `get-watch-history`: Retrieve ownership log
- `validate-manufacturer-signature`: Confirm manufacturer verification

## Development

### Testing
Run tests using Clarinet:
```bash
clarinet test
```

### Security Considerations

1. **Data Integrity**
   - Immutable ownership records
   - Cryptographic signature verification
   - Manufacturer validation

2. **Access Control**
   - Owner-restricted transfers
   - Manufacturer verification checks
   - Transparent ownership tracking

3. **Edge Cases**
   - Handling lost/stolen watches
   - Multiple ownership transfers
   - International ownership tracking

### Important Limitations
- Requires manufacturer digital signatures
- Initial registration by authorized parties
- Digital certificates complement, not replace physical documentation