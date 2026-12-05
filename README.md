![DeFi Super-App Dashboard](docs/screenshots/dashboard.png)

# DeFi Super-App Protocol

Full-stack DeFi protocol combining a constant-product AMM, Chainlink-backed lending market, ERC-4626 yield vault, UUPS treasury, and timelocked DAO governance on Arbitrum Sepolia.

[![CI](https://github.com/alikhan-s/defi-superapp/actions/workflows/ci.yml/badge.svg)](https://github.com/alikhan-s/defi-superapp/actions/workflows/ci.yml)
[![Solidity 0.8.24](https://img.shields.io/badge/Solidity-0.8.24-363636?logo=solidity&logoColor=white)](foundry.toml)
[![Built with Foundry](https://img.shields.io/badge/Built%20with-Foundry-FFDB1C)](https://book.getfoundry.sh/)
[![Arbitrum Sepolia](https://img.shields.io/badge/Network-Arbitrum%20Sepolia-28A0F0)](https://sepolia.arbiscan.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Live Demo](https://img.shields.io/badge/Live%20Demo-TODO-lightgrey)](#deployment)

**Links:** Live Demo (`TODO` — pending Vercel deployment) · [Subgraph Studio](https://thegraph.com/studio/subgraph/defi-superapp/) · [Architecture & Docs](docs/architecture.md)

---

## Features

- **AMM (`Pair`, `PairFactory`, `LPPositionNFT`, `PairMathYul`)**: Constant-product (`x * y = k`) swaps with `0.3%` fees, ERC-721 LP position NFTs, flash swaps, CREATE2 pair deployment, and inline Yul swap math.
- **Lending & Oracle (`LendingPool`, `ChainlinkPriceOracle`)**: Overcollateralized borrowing, interest accrual, and liquidations powered by Chainlink price feeds with staleness thresholds.
- **Yield Vault (`YieldVault`)**: Auto-compounding ERC-4626 tokenized vault supplying idle USDC into `LendingPool` to earn borrower interest.
- **UUPS Treasury (`TreasuryV1`, `TreasuryV2`)**: Upgradeable fee collector and protocol reserve vault gated by `AccessControl` and `Pausable`.
- **DAO Governance (`ProtocolGovernor`, `ProtocolTimelock`, `GovernanceToken`)**: `ERC20Votes` snapshot voting (`1%` proposal threshold, `4%` quorum) enforcing a 2-day timelock delay on protocol administration.
- **Subgraph (`subgraph/`)**: The Graph indexer tracking pools, swaps, lending positions, and governance proposals on Arbitrum Sepolia.
- **Web dApp (`frontend/`)**: React 19, TypeScript, Vite, Wagmi/Viem, RainbowKit, and Apollo Client interface supporting Swap, Pool, Lending, Vault, Governance, and Portfolio views.

---

## Architecture

```mermaid
flowchart LR
    User(["Web3 User"]) --> Frontend["dApp Frontend (React / Wagmi / RainbowKit)"]
    Frontend -- "Reads & Transactions (Wagmi / Viem)" --> Contracts
    Frontend -- "GraphQL Queries (Apollo Client)" --> Subgraph["The Graph Subgraph"]

    subgraph Contracts ["Smart Contracts — Arbitrum Sepolia (421614)"]
        AMM["AMM (PairFactory, Pair, LPPositionNFT)"]
        Lending["LendingPool"]
        Vault["YieldVault (ERC-4626)"]
        Treasury["TreasuryProxy (UUPS)"]
        Gov["ProtocolGovernor + ProtocolTimelock"]
    end

    AMM -- "Protocol Fee Share" --> Treasury
    Vault -- "Supplies Idle USDC" --> Lending
    Lending -- "getPriceSafe()" --> Oracle["ChainlinkPriceOracle"]
    Oracle -- "latestRoundData()" --> Chainlink(["Chainlink Price Feeds"])
    Gov -- "Admin & Fund Allocation" --> Treasury
    Gov -- "Timelocked Admin" --> Lending
    Gov -- "Timelocked Admin" --> AMM
    Gov -- "Timelocked Admin" --> Vault
    Contracts -. "Indexed Events" .-> Subgraph
```

```text
src/
├── amm/         # Constant-product AMM, LP Position NFTs, flash swaps & Yul math
├── governance/  # On-chain OpenZeppelin Governor and 2-day Timelock
├── lending/     # Overcollateralized lending pools and interest rate models
├── oracle/      # Chainlink price feed adapters and staleness checks
├── security/    # Intentional vulnerable references used in attack test suites
├── tokens/      # GovernanceToken (ERC20Votes + Permit) and LPPositionNFT (ERC-721)
├── treasury/    # UUPS-upgradeable protocol fee collection and allocation (V1 -> V2)
└── vault/       # ERC-4626 yield vault supplying idle liquidity to LendingPool
```

### Documentation

- **Architecture & Storage Layouts:** [docs/architecture.md](docs/architecture.md) · [docs/storage-layout-treasury.md](docs/storage-layout-treasury.md)
- **Security & Static Analysis:** [docs/security-audit.md](docs/security-audit.md) · [docs/slither-findings.md](docs/slither-findings.md) · [docs/governance-attacks.md](docs/governance-attacks.md)
- **Testing & Gas Benchmarks:** [docs/test-inventory.md](docs/test-inventory.md) · [docs/coverage-report.md](docs/coverage-report.md) · [docs/gas-report.md](docs/gas-report.md) · [docs/gas-yul-vs-solidity.md](docs/gas-yul-vs-solidity.md) · [docs/gas-comparison-l1-l2.md](docs/gas-comparison-l1-l2.md)
- **Operations & Deployment:** [docs/deployment-runbook.md](docs/deployment-runbook.md) · [docs/post-deployment-report.md](docs/post-deployment-report.md)

---

## Deployed Contracts — Arbitrum Sepolia (Chain ID `421614`)

Populated by `script/Deploy.s.sol`. All contracts are verified on the block explorer; canonical addresses live in [`deployments/421614.json`](deployments/421614.json).

| Contract | Address | Explorer |
| --- | --- | --- |
| GovernanceToken | `0x75126A3c6A49a595246b82a08DA73d7608337C36` | [Arbiscan](https://sepolia.arbiscan.io/address/0x75126A3c6A49a595246b82a08DA73d7608337C36) |
| ChainlinkPriceOracle | `0x65DBbd9B7d2a04474dafAE487557ECCE805f33a9` | [Arbiscan](https://sepolia.arbiscan.io/address/0x65DBbd9B7d2a04474dafAE487557ECCE805f33a9) |
| LPPositionNFT | `0x038F1A0E06E36EF33fdB963CF2DE4570F319eA0c` | [Arbiscan](https://sepolia.arbiscan.io/address/0x038F1A0E06E36EF33fdB963CF2DE4570F319eA0c) |
| PairFactory | `0xf56921ef32f00C65836E99324e350F97C5c39229` | [Arbiscan](https://sepolia.arbiscan.io/address/0xf56921ef32f00C65836E99324e350F97C5c39229) |
| SamplePair (WETH/USDC) | `0xC139a14BCA5e03Da3C3ea6be458A5E592e37BFF4` | [Arbiscan](https://sepolia.arbiscan.io/address/0xC139a14BCA5e03Da3C3ea6be458A5E592e37BFF4) |
| LendingPool | `0x0013766F7fb601E43aF9b4b1F40C9bE667E53205` | [Arbiscan](https://sepolia.arbiscan.io/address/0x0013766F7fb601E43aF9b4b1F40C9bE667E53205) |
| YieldVault (yvUSDC) | `0xfb72FBbA8cbeb5D3C8E5871912A4884B7492C852` | [Arbiscan](https://sepolia.arbiscan.io/address/0xfb72FBbA8cbeb5D3C8E5871912A4884B7492C852) |
| TreasuryProxy (UUPS) | `0x9C0005C1E5d91BadDE2941f021bD8d66748495fe` | [Arbiscan](https://sepolia.arbiscan.io/address/0x9C0005C1E5d91BadDE2941f021bD8d66748495fe) |
| ProtocolTimelock | `0x85dBA7e4Ef173DD5daFcD6977f070bAD6fe2e61C` | [Arbiscan](https://sepolia.arbiscan.io/address/0x85dBA7e4Ef173DD5daFcD6977f070bAD6fe2e61C) |
| ProtocolGovernor | `0xdED11a6Fa7062B7b6422061B54998C4002c2d80b` | [Arbiscan](https://sepolia.arbiscan.io/address/0xdED11a6Fa7062B7b6422061B54998C4002c2d80b) |

---

## Testing & Coverage

Running `forge test` executes **231 tests across 25 suites** (0 failed, 0 skipped):

| Suite Category | Count | Details |
| --- | ---: | --- |
| **Unit, Lifecycle & Gas** | 196 | AMM, LendingPool, YieldVault, ChainlinkPriceOracle, Treasury V1/V2, Tokens, Governor |
| **Fuzz** | 13 | Property-based fuzzing (`1,000` default runs / `5,000` CI runs) across AMM, LendingPool, YieldVault, Treasury |
| **Invariant** | 6 | Stateful handlers (`256` runs x `15` depth = `3,840` calls per invariant) verifying AMM `k`, collateral sums, and vault solvency |
| **Fork (Arbitrum Sepolia)** | 5 | Live Chainlink feed checks (`ChainlinkPriceOracle.fork.t.sol`) and vault yield cycle (`YieldVault.fork.t.sol`) |
| **Security & Attack Suites** | 11 | Reentrancy (`ReentrancyAttack.t.sol`), access control (`AccessControlAttack.t.sol`), flash-loan & governance attacks (`Attacks.t.sol`) |

Coverage across `src/*` (from [`docs/coverage-report.md`](docs/coverage-report.md)):

- **Lines:** `100.00%` (`504 / 504`)
- **Branches:** `97.12%` (`101 / 104`)
- **Functions:** `100.00%` (`94 / 94`)

See [`docs/test-inventory.md`](docs/test-inventory.md) and [`docs/coverage-report.md`](docs/coverage-report.md) for per-contract details.

---

## Security

- **Static Analysis (Slither):** Audited with `slither-analyzer 0.11.5` (`slither.config.json`) yielding **0 High** and **0 Medium** findings (`19` Low, `8` Informational, `1` Optimization triaged in [docs/slither-findings.md](docs/slither-findings.md)).
- **Exploit & Attack Reproductions:** Dedicated test suites reproduce vulnerable implementations alongside fixed protocol contracts to verify reentrancy guards ([ReentrancyAttack.t.sol](test/security/ReentrancyAttack.t.sol)), role enforcement ([AccessControlAttack.t.sol](test/security/AccessControlAttack.t.sol)), and governance flash-loan / sub-threshold / timelock bypass mitigations ([Attacks.t.sol](test/governance/Attacks.t.sol)).
- **Decentralized Admin Handover:** Post-deployment checks ([docs/post-deployment-report.md](docs/post-deployment-report.md)) confirm deployer EOA admin roles are renounced and `DEFAULT_ADMIN_ROLE` is held by `ProtocolTimelock` (`minDelay = 2 days`).

Reports: [docs/security-audit.md](docs/security-audit.md) · [docs/slither-findings.md](docs/slither-findings.md) · [docs/governance-attacks.md](docs/governance-attacks.md) · [docs/storage-layout-treasury.md](docs/storage-layout-treasury.md)

---

## Gas Benchmarks

- **Yul vs. Solidity AMM Math (`PairMathYul.getAmountOut`):** **291 gas** per call in inline Yul vs. **676 gas** in Solidity (**~56.9% reduction**; see [docs/gas-yul-vs-solidity.md](docs/gas-yul-vs-solidity.md)).
- **L1 vs. Arbitrum L2 Execution Costs** (see [docs/gas-comparison-l1-l2.md](docs/gas-comparison-l1-l2.md) and [docs/gas-report.md](docs/gas-report.md)):
  - **Swap (`WETH -> USDC`):** `14,555` gas — `~$1.53` on L1 vs. `~$0.0001` on Arbitrum L2
  - **Borrow against collateral:** `82,866` gas — `~$8.70` on L1 vs. `~$0.0004` on Arbitrum L2
  - **ERC-4626 Vault deposit:** `210,440` gas — `~$22.10` on L1 vs. `~$0.0011` on Arbitrum L2

---

## Screenshots

| Swap | Liquidity Pool |
| --- | --- |
| ![Swap UI](docs/screenshots/swap.png) | ![Liquidity Pool UI](docs/screenshots/liquidity.png) |

| Lending Market | Yield Vault |
| --- | --- |
| ![Lending Market UI](docs/screenshots/lending.png) | ![Yield Vault UI](docs/screenshots/vault.png) |

| DAO Governance | |
| --- | --- |
| ![DAO Governance UI](docs/screenshots/governance.png) | |

---

## Local Development

### Smart Contracts (Foundry)

```bash
git clone --recurse-submodules https://github.com/alikhan-s/defi-superapp.git
cd defi-superapp

forge build --sizes
forge fmt --check
ARBITRUM_SEPOLIA_RPC_URL=https://sepolia-rollup.arbitrum.io/rpc forge test -vvv
make coverage
```

### Frontend (`frontend/`)

```bash
cd frontend
cp .env.example .env
npm ci
npm run dev
```

See [`frontend/README.md`](frontend/README.md) for environment variables, linting, and Vercel deployment instructions.

### Subgraph (`subgraph/`)

- **Studio Dashboard:** [defi-superapp](https://thegraph.com/studio/subgraph/defi-superapp/)
- **Query Endpoint:** `https://api.studio.thegraph.com/query/1753772/defi-superapp/v0.0.1`
- **Sample Queries:** [`subgraph/queries.md`](subgraph/queries.md)

```bash
cd subgraph
npm install
npx graph codegen
npx graph build
```

---

## Deployment

### Protocol Contracts

Configure `RPC_URL`, `PRIVATE_KEY`, and `ARBISCAN_API_KEY` in `.env`, then run [`script/Deploy.s.sol`](script/Deploy.s.sol):

```bash
forge script script/Deploy.s.sol --rpc-url $RPC_URL --broadcast --verify --etherscan-api-key $ARBISCAN_API_KEY
```

### Frontend (Vercel)

[`frontend/vercel.json`](frontend/vercel.json) is preconfigured for Vite builds and SPA rewrites. Import the repository into Vercel with **Root Directory** set to `frontend`, **Build Command** `npm run build`, and **Output Directory** `dist`.

---

## Project Structure

```text
defi-superapp/
├── .github/workflows/ci.yml   # Foundry (build, fmt, test, coverage) + Node 22 frontend lint/build
├── .gitattributes             # Marks lib/** vendored and broadcast/** generated
├── .gitmodules                # Pinned submodules: forge-std, openzeppelin, openzeppelin-upgradeable, chainlink-brownie
├── foundry.toml
├── remappings.txt
├── deployments/421614.json    # Arbitrum Sepolia verified deployment addresses
├── src/                       # Protocol Solidity contracts
├── test/                      # Unit, fuzz, invariant, fork, and security attack suites
├── script/                    # Deployment, upgrade, post-deploy check, and gas scripts
├── frontend/                  # React 19 + Wagmi + RainbowKit + Apollo Client dApp
├── subgraph/                  # The Graph schema, manifest, mappings, and sample queries
├── docs/                      # Architecture, security audit, Slither, coverage, gas reports, screenshots
└── LICENSE
```

---

## Team & Credits

Developed by:

- **Yeraly Zhumagul**
- **Alikhan**
- **Alizhan**

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE).
