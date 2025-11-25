# Aqar Real Estate Marketplace (AQRT)

A blockchain-based solution for property title management using ERC721 non-fungible tokens (NFTs) on the Ethereum blockchain. This project addresses the challenges of paper-based property titles, including fraud risks, errors, and high legal fees.

## Problem Statement

Property titles are often paper-based, creating opportunities for errors and fraud. According to the American Land Title Association, title professionals find defects in 25% of all titles during the transaction process. Any identified defect makes it illegal to transfer a property title to a buyer until it is rectified, resulting in high legal fees for property owners.

Title fraud poses a significant risk to homeowners worldwide. This project mitigates these issues by using blockchain technology to create immutable digital records of land titles, enabling transparent transactions and reducing the risk of title fraud.

## Solution

Aqar Marketplace is an Ethereum token compliant with the ERC721 non-fungible standard. The project implements:

- **ERC721 Token Standard**: Full implementation of the ERC721 NFT standard with metadata support
- **Zero-Knowledge Proofs**: Integration with ZoKrates for zkSNARK-based verification
- **Unique Solution Tracking**: Prevents duplicate proof submissions using cryptographic hashing
- **Pausable Functionality**: Contract owner can pause operations when needed
- **Ownership Management**: Secure ownership transfer capabilities

## Contract Address

AQRT is deployed to Rinkeby testnet at: `0xb309dfa248050c2ab200ddcec275fac355a45d34`

View on Etherscan: [Rinkeby Etherscan](https://rinkeby.etherscan.io/address/0xb309dfa248050c2ab200ddcec275fac355a45d34)

## Features

### Core Functionality

- **Minting**: Only contract owner can mint new tokens after zkSNARK proof verification
- **Transfer**: Standard ERC721 transfer functionality with approval mechanisms
- **Metadata**: Token URI support for off-chain metadata storage
- **Enumeration**: Query tokens by owner and index
- **Verification**: Zero-knowledge proof verification before minting

### Security Features

- **Proof Verification**: Each mint requires a valid zkSNARK proof
- **Duplicate Prevention**: Cryptographic hashing prevents proof reuse
- **Access Control**: Owner-only minting and administrative functions
- **Pausable**: Emergency pause functionality for contract owner

## Project Structure

```
real-estate-marketplace/
├── eth-contracts/
│   ├── contracts/
│   │   ├── ERC721Mintable.sol      # Main ERC721 implementation
│   │   ├── SolnSquareVerifier.sol  # Solution verifier with zkSNARK
│   │   ├── SquareVerifier.sol      # ZoKrates generated verifier
│   │   ├── Migrations.sol          # Truffle migrations
│   │   └── Oraclize.sol            # Oraclize API for string operations
│   ├── migrations/
│   │   ├── 1_initial_migration.js
│   │   └── 2_deploy_contracts.js
│   ├── test/
│   │   ├── TestERC721Mintable.js
│   │   ├── TestSolnSquareVerifier.js
│   │   └── TestSquareVerifier.js
│   └── truffle-config.js
├── zokrates/
│   └── code/
│       └── square/                 # ZoKrates proof generation files
└── package.json
```

## Technology Stack

- **Truffle Framework**: Development environment and testing framework
- **Ganache**: Local blockchain for development
- **OpenZeppelin**: Secure smart contract libraries
- **ZoKrates**: zkSNARK toolbox for Ethereum
- **Solidity**: Smart contract programming language (v0.5.2)

## Installation

### Prerequisites

- Node.js (v10 or higher)
- npm or yarn
- Truffle (v5.x)
- Ganache CLI

### Install Truffle

```bash
npm install -g truffle
```

### Install Ganache CLI

```bash
npm install -g ganache-cli
```

### Install Project Dependencies

```bash
npm install
```

## Setup

### Compile Contracts

```bash
cd eth-contracts
truffle compile
```

### Deploy Contracts

For local development:
```bash
truffle migrate --reset
```

For Rinkeby testnet:
```bash
truffle migrate --network rinkeby --reset
```

**Note**: Ensure you have a `.secret` file in the `eth-contracts` directory with your mnemonic phrase for Rinkeby deployment.

## Testing

Run the test suite:

```bash
cd eth-contracts
truffle test
```

Or from the root directory:

```bash
npm test
```

## ZoKrates Setup (Optional)

The project includes pre-generated proof files in `./zokrates/code/square/`. If you want to generate proofs yourself:

### Step 1: Install ZoKrates with Docker

```bash
docker run -v <path to your project folder>:/home/zokrates/code -ti zokrates/zokrates /bin/bash
```

### Step 2: Compile the Program

```bash
/path/to/zokrates compile -i <program_name>.code
```

### Step 3: Generate Trusted Setup

```bash
/path/to/zokrates setup
```

### Step 4: Compute Witness

```bash
/path/to/zokrates compute-witness -a <a> <b> ... <n>
```

### Step 5: Generate Proof

```bash
/path/to/zokrates generate-proof
```

### Step 6: Export Verifier

```bash
/path/to/zokrates export-verifier
```

## Optimizations

The project has been optimized with the following improvements:

1. **Compiler Optimization**: Enabled Solidity optimizer with 200 runs for gas efficiency
2. **Bug Fixes**: 
   - Fixed inverted verification logic in `SolnSquareVerifier.mint()`
   - Fixed `getBaseTokenURI()` returning incorrect value
   - Added missing `_setTokenURI()` call in mint function
3. **Code Cleanup**: Removed unnecessary empty lines and improved code structure
4. **Dependency Updates**: Updated to latest compatible versions of dependencies

## Contract Details

### ERC721Mintable

- **Name**: Aqar Token
- **Symbol**: AQRT
- **Base URI**: `https://s3-us-west-2.amazonaws.com/udacity-blockchain/capstone/`

### SolnSquareVerifier

Extends `ERC721Mintable` with:
- Zero-knowledge proof verification before minting
- Solution tracking to prevent duplicate proofs
- Event emission for solution submissions

## Usage

### Minting a Token

Only the contract owner can mint tokens. The mint function requires:
- Valid zkSNARK proof components (a, a_p, b, b_p, c, c_p, h, k)
- Input values for verification
- Recipient address
- Unique token ID

### Transferring Tokens

Standard ERC721 transfer functions are available:
- `transferFrom()`: Transfer token to another address
- `safeTransferFrom()`: Safe transfer with receiver check
- `approve()`: Approve another address to transfer a specific token
- `setApprovalForAll()`: Approve operator for all tokens

## Development

### Local Development

1. Start Ganache:
```bash
ganache-cli
```

2. In another terminal, compile and migrate:
```bash
cd eth-contracts
truffle compile
truffle migrate --reset
```

3. Run tests:
```bash
truffle test
```

## Security Considerations

- The contract uses OpenZeppelin's battle-tested implementations
- All external functions include proper access control
- Zero-knowledge proofs ensure privacy while maintaining verifiability
- Duplicate proof prevention protects against replay attacks
- Pausable functionality allows emergency stops

## License

MIT
