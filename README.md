# 🪙 CoinPulse

CoinPulse is a modern, high-performance cryptocurrency tracking dashboard built with **Next.js 16 (App Router)**, **React 19**, and **TailwindCSS v4**. It integrates with the **CoinGecko Pro API** and WebSocket service to deliver real-time asset tracking, interactive charting, currency conversion, and search capability.

---

## ✨ Features

- **⚡ Real-Time Price Streaming**: Built-in connection to the CoinGecko WebSocket feeds (`CGSimplePrice`, `OnchainTrade`, and `OnchainOHLCV`) for instantaneous price updates, recent trade logs (Buy/Sell tracking), and real-time candlestick streaming.
- **📈 Interactive Candlestick Charts**: Financial charting powered by TradingView's `lightweight-charts`. Supports toggling between historical timeframes (1D, 1W, 1M, 3M, 6M, 1Y, Max) and live updates (1s vs 1m frequency).
- **🔍 Quick Command Search**: Command-palette search modal built with `cmdk` and `swr` featuring debounced queries and pre-populated global trending coins.
- **💱 Dynamic Currency Converter**: Instant token-to-currency converter supporting multiple target fiat and crypto options.
- **📊 Detailed Market Insights**: Detailed individual coin pages containing exchange listings, ticker information, asset platform metadata, and on-chain pool address tracking.
- **🏷️ Category & Performance Indexes**: Home view with cryptocurrency categories sorted by 24h performance and dedicated Top Gainers/Losers widgets.
- **🔢 Smart Pagination**: Adaptive server-side pagination component designed to expand dynamically as users navigate lists.

---

## 🛠️ Technology Stack

- **Framework**: [Next.js 16](https://nextjs.org/) (App Router, Server Actions)
- **UI & Styling**: [React 19](https://react.dev/), [TailwindCSS v4](https://tailwindcss.com/), [Radix UI](https://www.radix-ui.com/)
- **Charts**: [lightweight-charts](https://tradingview.github.io/lightweight-charts/) (TradingView)
- **Data Fetching & Hooks**: [SWR](https://swr.vercel.app/), [react-use](https://github.com/streamich/react-use)
- **Icons**: [Lucide React](https://lucide.dev/)
- **Language**: [TypeScript](https://www.typescriptlang.org/)

---

## 📁 Codebase Directory Structure

```text
├── app/
│   ├── coins/
│   │   ├── [id]/
│   │   │   └── page.tsx           # Coin Details page (exchanges, converter, stats, websocket wrapper)
│   │   └── page.tsx               # Main coins listing page with server-side pagination
│   ├── favicon.ico
│   ├── globals.css                # Global CSS stylesheet & Tailwind CSS configurations
│   ├── layout.tsx                 # Root layout enclosing navigation header
│   └── page.tsx                   # Landing page (Coin Overview, Trending, Categories)
├── components/
│   ├── coin-details/
│   │   ├── Converter.tsx          # Dynamic token converter
│   │   └── TopGainersLosers.tsx   # Top daily gainers/losers tabs
│   ├── home/
│   │   ├── Categories.tsx         # List of top crypto categories
│   │   ├── CoinOverview.tsx       # Bitcoin overview with chart
│   │   ├── Fallback.tsx           # Loading skeletons for dashboard sections
│   │   └── TrendingCoins.tsx      # Main page trending assets list
│   ├── ui/                        # Low-level Radix UI wrapper primitives (dialog, button, table, input)
│   ├── CandlestickChart.tsx       # TradingView lightweight-charts chart wrapper component
│   ├── CoinCard.tsx               # Individual mini asset cards
│   ├── CoinHeader.tsx             # Coin details header showing current/live pricing and percentage badges
│   ├── CoinsPagination.tsx        # Smart pagination controls
│   ├── DataTable.tsx              # Reusable responsive data table component
│   ├── Header.tsx                 # Global application header with search modal
│   ├── LiveDataWrapper.tsx        # Client wrapper establishing WebSocket connections for live details
│   └── SearchModal.tsx            # CMDK command palette for search functionality
├── hooks/
│   └── useCoinGeckoWebSocket.ts   # Custom hook managing WebSocket channels and data subscription
├── lib/
│   ├── coingecko.actions.ts       # Server Actions for CoinGecko REST endpoints
│   ├── constants.ts               # Chart configs, navigation configs, period defaults
│   └── utils.ts                   # Formatting helpers, class merges, and utility calculations
├── types.d.ts                     # TypeScript definitions and interface declarations
├── postcss.config.mjs
├── tailwind.config.js             # Tailwind configuration (if applicable)
├── tsconfig.json
├── package.json
└── eslint.config.mjs
```

---

## ⚙️ Environment Configuration

To run CoinPulse locally, create a `.env.local` file in the root directory and add the following keys:

```env
COINGECKO_BASE_URL=https://pro-api.coingecko.com/api/v3
COINGECKO_API_KEY=your_coingecko_pro_api_key

NEXT_PUBLIC_COINGECKO_WEBSOCKET_URL=wss://pro-api.coingecko.com/api/v3/websocket
NEXT_PUBLIC_COINGECKO_API_KEY=your_coingecko_pro_api_key
```

---

## 🚀 Getting Started

### 1. Install Dependencies
```bash
npm install
```

### 2. Run the Development Server
```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser to view the application.

### 3. Build for Production
```bash
npm run build
npm start
```
