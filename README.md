# Hyperquest

Hyperquest is a prototype monorepo with a React/Vite frontend, an Express API, and a small Hardhat contracts package.

## Components

- `frontend/`: React pages for the dashboard, challenges, and profiles.
- `backend/`: Express health, quest-list, and wallet-evaluation endpoints.
- `contracts/`: a Hardhat `HelloWorld` example contract. It is not a quest or NFT implementation.
- `QUESTS.md`: the project quest concepts and conditions.

## Current data flow

The frontend's challenge, holdings, and claim screens use `frontend/src/lib/mockApi.js`. It produces placeholder data locally from the supplied wallet address. Claiming adds a placeholder item to the current page state; it does not mint an NFT or persist a claim. The optional browser wallet integration reads the connected account and chain ID. Connecting requests account access from the injected wallet provider.

The backend listens on port `4000` by default and exposes:

- `GET /health` for the service health check.
- `GET /v1/quests` for quest definitions from the local seed file.
- `GET /v1/wallets/:address` for a quest evaluation.

The wallet evaluator currently derives placeholder metrics from the address string. It does not verify activity on Hyperliquid. Hyperliquid client modules are present in the backend tree, but the current quest routes do not use them. The frontend uses its own mock API for challenge data rather than these backend endpoints; it checks `/health` only for the backend status indicator.

The contracts package contains only `HelloWorld`. Its deploy script is not part of the mock frontend flow and does not implement quest verification or NFT claims.

## Run the local demo

Install and start the frontend:

```bash
cd frontend
npm ci
npm run dev
```

To run the API separately, open another terminal:

```bash
cd backend
npm ci
npm run dev
```

The backend uses `PORT` when set and otherwise listens on port `4000`. The Vite development server proxies `/health` to that local port. Example API requests:

```bash
curl http://localhost:4000/health
curl http://localhost:4000/v1/quests
curl http://localhost:4000/v1/wallets/0xabc123
```

The contracts package contains a compile script for its example contract:

```bash
cd contracts
npm ci
npm run compile
```

The `deploy` script deploys the example contract with Hardhat and writes an artifact for the frontend. It is not needed for local UI development. Treat it as a deployment operation and verify the configured network and wallet before using it.

There are currently no contract test files in the repository.

## Safe offline use

After frontend dependencies are installed, the mock dashboard and challenge data can be viewed locally without a backend, wallet extension, exchange connection, or blockchain data. The backend indicator will show offline when the API is not running. Keep the wallet disconnected for a fully local demo; the Connect action requests account access. Mock claims only change browser state and are lost on refresh.

The backend's current health and quest endpoints also run locally without contacting Hyperliquid. They return seeded or mock data, not verified account history. Do not present their results as real quest eligibility or on-chain holdings.
