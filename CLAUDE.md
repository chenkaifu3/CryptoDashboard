# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a **single-file HTML cryptocurrency portfolio dashboard** (CryptoDash Pro) with embedded JavaScript and CSS. It's a Progressive Web App (PWA) that tracks cryptocurrency holdings, displays real-time prices, and provides portfolio analytics.

## Architecture

### Single-File Structure
- **Everything in one file**: `index.html` contains HTML, CSS (in `<style>` tags), and JavaScript (in `<script>` tags)
- **No build process**: Open directly in a browser or serve via simple HTTP server
- **PWA manifest**: `manifest.json` for mobile app-like experience

### Key Technologies
- **Chart.js**: Price charts and portfolio pie charts with `chartjs-plugin-datalabels`
- **IndexedDB**: Local storage for portfolio data, snapshots, and settings
- **GitHub Gist API**: Optional cloud sync for cross-device data persistence
- **Multiple API sources**: CoinGecko (primary) and Binance (fallback) for price data

### Data Flow
1. **Portfolio Management**: User manually inputs holdings (coin ID, amount, average price, platform) OR imports CSV
2. **On-Chain Tracking**: Optional watch-only addresses for ETH/BSC/Polygon/Arbitrum/Optimism/Base/Solana via public RPC endpoints
3. **Price Fetching**: Multi-source API with automatic fallback (CoinGecko → Binance)
4. **Net Worth Calculation**: Combines manual holdings + on-chain balances × current prices
5. **Snapshot System**: Auto-saves net worth history every 5 minutes (high-density for 1D, daily for 1W+)
6. **Chart Rendering**: Uses snapshots for 1D view, reconstructs from historical API data for 1W/1M/3M

### State Management
- **Global `appState` object**: Stores current view, selected coin, currency, portfolio, top coins mode
- **IndexedDB stores**:
  - `snapshots`: Net worth history with timestamp + value
  - `kv`: Key-value pairs for portfolio, top coins, watched addresses
- **LocalStorage**: Used for sync config, chart time range preference

### Multi-Chain Support
- **EVM chains**: Parallel RPC calls to Ethereum, BSC, Polygon, Arbitrum, Optimism, Base
- **Balance fetching**: Native tokens (eth_getBalance) + ERC20 tokens (balanceOf via eth_call)
- **Solana**: Direct RPC call to getBalance endpoint
- **Mapping**: Chain-specific symbols (ETH, BNB, MATIC, SOL) → CoinGecko IDs for price lookup

## Commands

### Development
```bash
# Serve locally (recommended)
python3 -m http.server 8000
# Then open http://localhost:8000/index.html

# Or use any other simple HTTP server
npx http-server
```

### Testing
- **No automated tests**: Manual testing only
- **Critical test paths**:
  1. Add/edit/remove portfolio items → Save → Verify dashboard updates
  2. Add watch address → Refresh → Check balance display
  3. Switch time ranges (1D/1W/1M/3M) → Verify chart data source
  4. Import/export CSV → Verify data integrity
  5. Cloud sync → Test upload/download/conflict resolution

## Key Functions and Responsibilities

### Portfolio Management
- `renderPortfolioForm()`: Builds UI for manual holdings
- `savePortfolio()`: Persists to IndexedDB + triggers refresh
- `processBatchImport()`: CSV parser with validation
- `getOnChainPortfolioItems()`: Converts on-chain balances to portfolio format

### Price Data Fetching
- `fetchCoinData(coinIds)`: Multi-source with automatic fallback
- `fetchChartData(coinId, days)`: Historical price data with caching
- `fetchFromCoinGecko()` / `fetchFromBinance()`: Source-specific implementations
- **Cooldown system**: Tracks failure counts, applies 60s cooldown per source

### Chart Rendering
- `switchChartCoin(id)`: Handles coin selection + net worth toggle
- `loadNetWorthData(days)`: Smart loading (snapshots for 1D, API reconstruction for 1W+)
- `loadNetWorthDataFromAPI(days)`: Fetches all coin histories, reconstructs portfolio value over time
- `sampleSnapshots()`: Down-samples data (hourly for 1D, daily for 1W+) to optimize chart performance
- `renderChart()`: Chart.js initialization with custom hover effects

### On-Chain Integration
- `fetchAllEVMChainBalances(address)`: Parallel multi-chain scanning
- `fetchEVMBalances(address, chainKey)`: Single chain RPC calls
- `fetchSolanaBalances(address)`: Solana-specific RPC
- **Storage format**: `watchedAddresses[]` with `chainBalances: { ethereum: {ETH: x, USDT: y}, ... }`

### Cloud Sync
- `performCloudSync()`: Smart sync (compares timestamps, uploads newer)
- `collectSyncData()` / `applySyncData()`: Serialization helpers
- `createSyncGist()` / `updateSyncGist()` / `fetchSyncGist()`: GitHub Gist API wrappers
- **Conflict resolution**: Timestamp-based (newer wins)

## Important Patterns

### Adding New Cryptocurrency Support
1. Add to `AVAILABLE_COINS` array (line ~1156)
2. Add display name to `COIN_LABELS` object
3. Add Binance mapping to `COIN_ID_MAP` (include symbol, name, image URL)
4. For stablecoins: Set `stablecoin: true` instead of symbol

### Modifying Chart Time Ranges
- Chart days stored in `appState.currentChartDays` (persisted to localStorage)
- Sampling logic in `sampleSnapshots()`: 1D=hourly, 7D+=daily
- API data fetching uses matching intervals: 1D→5m candles, 7D→1h, 30D→4h, 90D→1d

### Adding New On-Chain Networks
1. Add chain config to `EVM_CHAINS` object with:
   - `name`, `symbol`, `rpc`, `coinId`, `explorer`
   - `tokens`: Object mapping symbol → {address, decimals}
2. RPC must support CORS (use PublicNode or similar)
3. Test with `fetchEVMBalances(testAddress, 'newChainKey')`

### API Fallback Mechanism
- Priority order defined in `API_CONFIG.sources` (coingecko → binance)
- Each source tracks `failCount` and `lastFail` timestamp
- `isSourceCoolingDown()` enforces 60s timeout after failures
- `markSourceSuccess()` / `markSourceFail()` update state

## Data Persistence

### IndexedDB Schema
```javascript
// snapshots store
{ ts: timestamp, value: netWorthUSD }

// kv store
{ key: 'userPortfolio', value: [{id, amount, averagePrice, platform}, ...] }
{ key: 'userTopCoins', value: ['bitcoin', 'ethereum', 'solana'] }
{ key: 'userTopCoinsMode', value: 'auto' | 'manual' }
{ key: 'watchedAddresses', value: [{address, chain, label, chainBalances, lastUpdated}, ...] }
```

### Snapshot Cleanup Rules
- Keep all snapshots < 30 days old
- Keep only daily (midnight) snapshots 30-365 days old
- Delete all snapshots > 365 days old
- Delete invalid snapshots (value ≤ 0 or NaN)

## Mobile Optimization

The app uses responsive CSS with breakpoint at 1024px:
- **Desktop**: Sidebar navigation, 4-column overview grid
- **Mobile**: Bottom navigation bar, horizontal scrolling cards
- Safe area handling for iPhone notch via `env(safe-area-inset-bottom)`
- All interactive elements have touch-optimized sizing (min 40px)

## Security Notes

- **No authentication**: Portfolio data stored locally only
- **GitHub tokens**: User-provided, stored in localStorage (not encrypted)
- **RPC endpoints**: Public nodes (rate-limited, no private data)
- **API keys**: None required (uses public CoinGecko/Binance endpoints)

## Common Modification Scenarios

### Change Default Coins
Edit `PRELOADED_DATA.portfolio` array at line ~1073

### Adjust Auto-Refresh Interval
Change `REFRESH_SECONDS` constant (line 1155, currently 30s)

### Modify Snapshot Frequency
Change `SNAPSHOT_INTERVAL` constant (line 2336, currently 5min)

### Add Custom RPC Endpoints
Update `EVM_CHAINS` config or `RPC_ENDPOINTS` object with your private RPC URLs

## Known Limitations

- **No backend**: All data stored client-side (can be lost if browser data cleared)
- **API rate limits**: Public endpoints have strict limits (429 errors trigger fallback)
- **No real-time updates**: Polling-based refresh every 30s
- **Limited historical data**: Relies on API availability (CoinGecko free tier = 365 days max)
- **File:// protocol warning**: Some features (RPC calls) may fail if opened directly without HTTP server
