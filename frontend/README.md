# DeFi Super-App Frontend

Web interface for the DeFi Super-App protocol on **Arbitrum Sepolia** (`421614`), built with React 19, TypeScript, Vite, Tailwind CSS, Wagmi/Viem, RainbowKit, and Apollo Client.

## Environment Variables

Copy `.env.example` to `.env` before running locally:

```bash
cp .env.example .env
```

| Variable | Required | Description |
| --- | --- | --- |
| `VITE_ARBITRUM_SEPOLIA_RPC_URL` | Recommended | Dedicated Arbitrum Sepolia JSON-RPC URL (e.g., Alchemy/Infura). Falls back to the public RPC if unset. |
| `VITE_SUBGRAPH_URL` | Yes (for Subgraph views) | The Graph query endpoint (`https://api.studio.thegraph.com/query/<id>/defi-superapp/<version>`). |
| `VITE_WALLETCONNECT_PROJECT_ID` | Optional | WalletConnect Cloud project ID for WalletConnect modal support; browser wallets work without it. |

## Local Development

```bash
npm ci
npm run dev
```

## Lint & Production Build

```bash
npm run lint
npm run build
npm run preview
```

## Deploying to Vercel

The included [`vercel.json`](vercel.json) configures Vite output and SPA client-side route rewrites (`/(.*) -> /index.html`).

1. Import the repository in Vercel and set **Root Directory** to `frontend`.
2. Keep **Framework Preset** as `Vite` (**Install Command**: `npm ci`, **Build Command**: `npm run build`, **Output Directory**: `dist`).
3. Configure `VITE_ARBITRUM_SEPOLIA_RPC_URL`, `VITE_SUBGRAPH_URL`, and `VITE_WALLETCONNECT_PROJECT_ID` in **Environment Variables**.
