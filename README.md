# 🛠️ HELIOS-SDK

> **Official Developer Toolkit for HELIOS CODEX**

[![Part of HELIOS CODEX](https://img.shields.io/badge/HELIOS-CODEX-orange)](https://github.com/GALACTIC-UNION/HELIOS-CODEX)
[![npm](https://img.shields.io/badge/npm-@helios--codex/sdk-red)](https://www.npmjs.com/)
[![PyPI](https://img.shields.io/badge/PyPI-helios--codex--sdk-blue)](https://pypi.org/)

The official SDK for integrating with the HELIOS CODEX protocol. Available in TypeScript, Python, and Rust.

## Installation

```bash
# TypeScript / Node.js
npm install @helios-codex/sdk

# Python
pip install helios-codex-sdk

# Rust
cargo add helios-codex-sdk
```

## Quick Start

```typescript
import { HeliosClient } from '@helios-codex/sdk';

const client = new HeliosClient({
  apiKey: 'your-api-key',
  network: 'mainnet' // or 'testnet'
});

// Get HELIOS peg status
const pegStatus = await client.atlas.getPegStatus();
console.log(`HELIOS: $${pegStatus.price} | Collateral: ${pegStatus.collateralRatio}%`);

// Mint HELIOS
const mintTx = await client.helios.mint({
  collateral: { type: 'RWA_GOLD', amount: 200 },
  heliosAmount: 100
});

// Get ARCHON defense status
const defenseStatus = await client.archon.getDefenseStatus();
```

## SDK Modules

| Module | Description |
|---|---|
| `client.atlas` | Monetary policy data, peg status, collateral |
| `client.archon` | Defense status, BFT consensus, bridge health |
| `client.vulcan` | zk-proofs, security status, proof-of-reserves |
| `client.helios` | Mint, burn, stake, yield |
| `client.codex` | Governance proposals, voting, staking |
| `client.tokenization` | RWA token creation and management |
| `client.snp` | Cross-chain settlement, bridge status |
| `client.visualia` | Dashboard data feeds |

---
*Built by GALACTIC-UNION — Architects of Light*
