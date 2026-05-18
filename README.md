# Tessera
**Proof-of-Presence Ticketing & Scavenger Hunt Engine on Stellar**

Tessera is a decentralized, location-aware event and scavenger hunt protocol built on **Stellar using Soroban smart contracts**. It enables event creators, businesses, and city organizers to deploy dynamic, check-in-driven experiences — where physical attendance is cryptographically verified on-chain and rewarded automatically with tokens, stablecoin payouts, or spendable digital vouchers.

The project solves the problem of static, easily-forged event ticketing by replacing it with a verifiable, non-custodial proof-of-presence system. Each check-in is backed by a time-stamped cryptographic signature from a location node, verified entirely on-chain. Tessera is built for developers, local businesses, event organizers, and communities who want composable, low-fee, real-world-triggered reward infrastructure on Stellar.

---

## 🚀 Core Features

- Non-custodial event and hunt deployment via Soroban smart contracts
- Location-fenced check-ins verified with time-stamped cryptographic signatures
- QR code and NFC tag support for physical venue interaction
- Milestone-based reward triggers — collect enough check-ins, unlock a reward
- Flexible reward types: exclusive on-chain tokens, USDC payouts, or digital vouchers
- Vouchers instantly redeemable and scannable at participating local merchants
- Web interface for event creators and attendees

---

## 🏗 Architecture Overview

Tessera is split across three repositories, each representing one layer of the full-stack decentralized application. They are designed to work together as a single end-to-end system.

- **Smart Contracts (`tessera-contracts`)**
  Soroban smart contracts written in Rust that define the entire on-chain protocol. This layer handles event and hunt deployment, check-in signature verification, milestone tracking, and automatic reward issuance. All rules are enforced on-chain — no central party can override them.

- **Backend (`tessera-api`)**
  Node.js off-chain service layer that bridges the smart contracts and the frontend. It manages location nodes (the signers behind each QR/NFC point), generates and validates time-stamped cryptographic signatures, indexes contract events, aggregates participant progress, handles merchant voucher lookups, and exposes a REST API consumed by the frontend.

- **Frontend (`tessera-app`)**
  Next.js application for event creators and attendees. It interacts with the backend API for off-chain data and directly queries the Stellar blockchain for on-chain state. It provides interfaces for deploying events, scanning into locations, tracking scavenger hunt progress, and redeeming rewards.

> **System flow:** Frontend → Backend → Smart Contracts
> Each repository is one layer of the stack. The contracts define the rules. The backend orchestrates off-chain logic. The frontend surfaces everything to the user.

---

## 📁 Repository Structure

Each of the three repositories follows this layout:

### `tessera-contracts` — Soroban Smart Contracts
```text
tessera-contracts/
├── contracts/
│   ├── event/             # Event deployment and check-in logic
│   ├── hunt/              # Scavenger hunt milestone tracking
│   └── rewards/           # Token, USDC, and voucher reward issuance
├── tests/                 # Contract unit and integration tests
├── scripts/               # Deploy and invoke helpers
└── Cargo.toml
```

### `tessera-api` — Node.js Backend
```text
tessera-api/
├── src/
│   ├── nodes/             # Location node management and signature generation
│   ├── indexer/           # Soroban event listener and chain indexer
│   ├── events/            # Event and hunt metadata API
│   ├── vouchers/          # Merchant voucher management and redemption
│   └── auth/              # Wallet-based authentication
├── prisma/                # Database schema and migrations
├── tests/
└── package.json
```

### `tessera-app` — Next.js Frontend
```text
tessera-app/
├── app/
│   ├── create/            # Event and hunt creation flow
│   ├── scan/              # QR/NFC check-in interface
│   ├── progress/          # Hunt progress tracker
│   └── redeem/            # Voucher and reward redemption
├── components/
├── lib/                   # Stellar SDK and API client utils
├── public/
└── package.json
```

---

## 🛠 Setup Instructions

### Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (v18 or higher) — [Download](https://nodejs.org/)
- **npm** or **pnpm** — Comes with Node.js
- **Rust** (stable toolchain) — [Install](https://rustup.rs/)
- **Soroban CLI** — Instructions below
- **Stellar testnet account** — We'll create this in setup
- **PostgreSQL** (v14 or higher) — Required for the backend

### Installation Overview

1. Set up the Stellar identity and testnet
2. Clone and configure the smart contracts
3. Deploy contracts to testnet
4. Set up and run the backend
5. Set up and run the frontend
6. Run tests

---

## 🌐 1. Stellar & Soroban Setup

### Install Soroban CLI
```bash
cargo install --locked stellar-cli --features opt
```

Or use the install script:
```bash
curl -fsSL https://github.com/stellar/stellar-cli/raw/main/install.sh | sh
```

Verify installation:
```bash
stellar --version
```

### Configure Stellar Testnet
```bash
stellar network add --global testnet \
  --rpc-url https://soroban-testnet.stellar.org:443 \
  --network-passphrase "Test SDF Network ; September 2015"
```

### Generate Identity & Fund Account
```bash
stellar keys generate --global deployer --network testnet
```

Get your address:
```bash
stellar keys address deployer
```

Fund via Friendbot:
```bash
curl "https://friendbot.stellar.org?addr=$(stellar keys address deployer)"
```

Verify balance:
```bash
stellar account balance --id deployer --network testnet
```

---

## 🔗 2. Smart Contracts Setup (`tessera-contracts`)

```bash
git clone https://github.com/your-org/tessera-contracts.git
cd tessera-contracts
```

### Add WASM Build Target
```bash
rustup target add wasm32-unknown-unknown
```

### Build Contracts
```bash
cargo build --target wasm32-unknown-unknown --release
```

### Deploy Contracts

Deploy the event contract:
```bash
stellar contract deploy \
  --wasm target/wasm32-unknown-unknown/release/tessera_event.wasm \
  --source deployer \
  --network testnet
```

Deploy the rewards contract:
```bash
stellar contract deploy \
  --wasm target/wasm32-unknown-unknown/release/tessera_rewards.wasm \
  --source deployer \
  --network testnet
```

Save both contract IDs — you will need them for the backend and frontend.

### Initialize Event Contract
```bash
stellar contract invoke \
  --id YOUR_EVENT_CONTRACT_ID \
  --source deployer \
  --network testnet \
  -- initialize \
  --admin $(stellar keys address deployer) \
  --rewards_contract YOUR_REWARDS_CONTRACT_ID
```

### Initialize Rewards Contract
```bash
stellar contract invoke \
  --id YOUR_REWARDS_CONTRACT_ID \
  --source deployer \
  --network testnet \
  -- initialize \
  --admin $(stellar keys address deployer) \
  --usdc_token CBIELTK6YBZJU5UP2WWQEUCYKLPU6AUNZ2BQ4WWFEIE3USCIHMXQDAMA
```

---

## 🖥 3. Backend Setup (`tessera-api`)

```bash
git clone https://github.com/your-org/tessera-api.git
cd tessera-api
npm install
```

### Create Environment File

Create `.env` in the project root:
```env
PORT=3001
NODE_ENV=development

# Stellar Network
STELLAR_NETWORK=testnet
SOROBAN_RPC_URL=https://soroban-testnet.stellar.org
HORIZON_URL=https://horizon-testnet.stellar.org

# Contract IDs (from deployment step)
EVENT_CONTRACT_ID=YOUR_EVENT_CONTRACT_ID
REWARDS_CONTRACT_ID=YOUR_REWARDS_CONTRACT_ID

# Location Node Signing Key
# This keypair signs time-stamped check-in payloads verified by the contract
LOCATION_NODE_SECRET_KEY=YOUR_NODE_SECRET_KEY

# Database
DATABASE_URL=postgresql://user:password@localhost:5432/tessera

# Optional caching
REDIS_URL=redis://localhost:6379

# JWT for wallet-based auth sessions
JWT_SECRET=your_jwt_secret_here
```

### Run Database Migrations
```bash
npm run migrate
```

### Seed Location Nodes (optional for local dev)
```bash
npm run seed:nodes
```

### Start Backend Server
```bash
npm run dev
```

Backend should now be running at `http://localhost:3001`

### Verify Backend
```bash
curl http://localhost:3001/health
```

---

## 🌐 4. Frontend Setup (`tessera-app`)

```bash
git clone https://github.com/your-org/tessera-app.git
cd tessera-app
pnpm install
```

### Create Environment File

Create `.env.local` in the project root:
```env
NEXT_PUBLIC_BASE_URL=https://tessera.app
NEXT_PUBLIC_API_URL=http://localhost:3001

# Stellar
NEXT_PUBLIC_STELLAR_NETWORK=testnet
NEXT_PUBLIC_HORIZON_TESTNET_URL=https://horizon-testnet.stellar.org
NEXT_PUBLIC_SOROBAN_RPC_URL=https://soroban-testnet.stellar.org

# Contract IDs
NEXT_PUBLIC_EVENT_CONTRACT_ID=YOUR_EVENT_CONTRACT_ID
NEXT_PUBLIC_REWARDS_CONTRACT_ID=YOUR_REWARDS_CONTRACT_ID

# Community
NEXT_PUBLIC_DISCORD_URL=https://discord.gg/tessera
NEXT_PUBLIC_TELEGRAM_URL=https://t.me/tessera
NEXT_PUBLIC_GITHUB_URL=https://github.com/your-org
```

### Run Development Server
```bash
pnpm dev
```

Frontend should now be running at `http://localhost:3000`

### Build for Production
```bash
pnpm build
pnpm start
```

---

## 🧪 5. Running Tests

### Contract Tests
```bash
cd tessera-contracts
cargo test
```

Run a specific contract's tests:
```bash
cargo test -p tessera_event
cargo test -p tessera_rewards
```

### Backend Tests
```bash
cd tessera-api
npm test
```

Run with coverage:
```bash
npm run test:coverage
```

### Frontend Tests
```bash
cd tessera-app
pnpm test
```

Run E2E tests (requires running backend and deployed contracts):
```bash
pnpm test:e2e
```

### Integration Tests

From any repository root:
```bash
npm run test:integration
```

> Integration tests require all three services running and contracts deployed on testnet.

---

## 🌍 Network Configuration

### Testnet

| Parameter | Value |
|---|---|
| Network Passphrase | `Test SDF Network ; September 2015` |
| RPC URL | `https://soroban-testnet.stellar.org:443` |
| Horizon URL | `https://horizon-testnet.stellar.org` |
| Friendbot | `https://friendbot.stellar.org` |

### Contract Addresses (Testnet)

| Contract | Address |
|---|---|
| Event Contract | `CXXXXXX...` *(update after deployment)* |
| Rewards Contract | `CXXXXXX...` *(update after deployment)* |
| USDC Token | `CBIELTK6YBZJU5UP2WWQEUCYKLPU6AUNZ2BQ4WWFEIE3USCIHMXQDAMA` |

---

## 🐛 Troubleshooting

### Contract Deployment Fails

**Error:** `insufficient balance`

**Solution:** Fund your account using Friendbot:
```bash
curl "https://friendbot.stellar.org?addr=$(stellar keys address deployer)"
```

### Check-in Signature Rejected On-Chain

**Error:** `InvalidSignature` from event contract

**Solution:**
1. Ensure your backend's `LOCATION_NODE_SECRET_KEY` matches the public key registered for that location node in the contract
2. Verify the timestamp in the payload is within the allowed clock drift window (default: ±60 seconds)
3. Check that the correct `event_id` and `location_id` are included in the signed payload

### Frontend Can't Connect to Wallet

**Error:** `Failed to connect wallet`

**Solution:**
1. Ensure you have [Freighter](https://freighter.app) wallet installed in your browser
2. Switch Freighter to the **Testnet** network
3. Confirm `NEXT_PUBLIC_STELLAR_NETWORK=testnet` is set in `.env.local`

### Backend Location Node Not Signing

**Error:** `Node signing failed` or `Missing node keypair`

**Solution:**
1. Verify `LOCATION_NODE_SECRET_KEY` is set correctly in `.env`
2. Confirm the corresponding public key is registered on-chain via the admin initialize call
3. Restart the backend after any `.env` changes

### Voucher Not Accepted at Merchant Terminal

**Error:** `Voucher invalid or expired`

**Solution:**
1. Confirm the voucher hash exists on-chain using: `stellar contract invoke --id YOUR_REWARDS_CONTRACT_ID -- get_voucher --id VOUCHER_ID --network testnet`
2. Check that the merchant's public key matches the `redeemer` field on the voucher contract entry
3. Verify the voucher has not already been marked as redeemed

### Contract Build Fails

**Error:** `wasm32-unknown-unknown target not found`

**Solution:**
```bash
rustup target add wasm32-unknown-unknown
```

### Backend Can't Index Contract Events

**Error:** `RPC connection timeout` or `Ledger not found`

**Solution:**
1. Verify `SOROBAN_RPC_URL` is correct in `.env`
2. Check Stellar testnet status: [status.stellar.org](https://status.stellar.org)
3. Try the alternative RPC endpoint: `https://soroban-testnet.stellar.org:443`

---

## 📚 Documentation & Resources

- **Stellar Documentation:** [developers.stellar.org](https://developers.stellar.org/docs/build/smart-contracts)
- **Soroban Docs:** [soroban.stellar.org/docs](https://soroban.stellar.org/docs)
- **Freighter Wallet:** [freighter.app](https://freighter.app)
- **Soroban Examples:** [github.com/stellar/soroban-examples](https://github.com/stellar/soroban-examples)
- **Contract Architecture:** [tessera-contracts/README.md](https://github.com/your-org/tessera-contracts)
- **API Reference:** [tessera-api/README.md](https://github.com/your-org/tessera-api)

---

## 🤝 Contributing

See our detailed [CONTRIBUTING.md](CONTRIBUTING.md) for coding standards (Rust/Soroban, TypeScript), Git workflow, naming conventions, and the full PR process. Contributions across all three repositories are welcome.

---

## 🗺 Roadmap

### Current Phase (Q2 2026)
- ✅ Core event and check-in contract
- ✅ Location node signature verification
- ✅ USDC and token reward issuance
- 🚧 Digital voucher contract and merchant redemption flow
- 🚧 Scavenger hunt milestone engine

### Next Phase (Q3 2026)
- Group / team scavenger hunts
- Creator dashboard and analytics
- NFC tag support (in addition to QR)
- Merchant onboarding portal
- Mobile app (Flutter)

### Future
- Mainnet deployment
- Cross-chain reward compatibility
- DAO governance for public hunt curation
- Geofenced location node network (permissionless node registration)
- Advanced anti-spoofing and sybil resistance layer

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- Stellar Development Foundation for the Soroban platform
- Drips Wave for grants and support
- Open-source contributors and early testers

---

## 📞 Support

Need help? Here's how to get support:

1. Check the [Troubleshooting](#-troubleshooting) section above
2. Search [existing issues](https://github.com/your-org/tessera-contracts/issues)
3. Open a [new issue](https://github.com/your-org/tessera-contracts/issues/new) with detailed reproduction steps
4. Join our [Discord community](https://discord.gg/tessera) *(if available)*

---

**Built with ❤️ on Stellar**
