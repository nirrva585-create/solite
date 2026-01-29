# Solana Meme Coin Whale Tracker

Real-time Solana meme coin analysis tool with whale tracking, scam detection, and entry point signals.

![License](https://img.shields.io/badge/license-MIT-green)
![API](https://img.shields.io/badge/API-DexScreener-blue)

## Features

- **Real-Time Data** - Auto-updates every 30 seconds from DexScreener API
- **Whale Buy Detection** - Identifies large transactions and whale activity
- **Scam Alert System** - Detects potential honeypots and rug pulls
- **Bot Detection** - Identifies suspicious trading patterns
- **Risk Scoring** - Comprehensive risk analysis (0-100 scale)
- **Entry Point Signals** - Buy/Hold/Avoid recommendations
- **Advanced Filters** - Filter by liquidity, age, volume, and risk level

## Risk Detection Criteria

| Factor | Risk Points | Severity |
|--------|-------------|----------|
| Very Low Liquidity (<$1K) | +30 | Danger |
| No Sells (Honeypot) | +40 | Danger |
| Very New Token (<1h) | +20 | High |
| Extreme Volatility (>500%) | +15 | High |
| Unusual Buy/Sell Ratio | +15 | High |
| High FDV/Liquidity Ratio | +10 | Medium |
| Bot Activity Pattern | +10 | Medium |

## Risk Levels

- **SAFE** (0-14 points) - Low risk, verified patterns
- **MEDIUM** (15-29 points) - Some concerns, proceed with caution
- **HIGH** (30-49 points) - Significant risks detected
- **DANGER** (50+ points) - Avoid, potential scam/rug

## API Usage

This tool uses the free DexScreener API:

```
Base URL: https://api.dexscreener.com
Rate Limit: 300 requests/minute
```

### Endpoints Used

- `/latest/dex/search?q={query}` - Search for tokens
- `/token-profiles/latest/v1` - Get latest token profiles
- `/token-boosts/top/v1` - Get boosted tokens

## Installation

### Option 1: GitHub Pages

1. Fork this repository
2. Go to Settings > Pages
3. Select "main" branch and save
4. Access at `https://yourusername.github.io/solana-memecoin-tracker`

### Option 2: Local Development

```bash
# Clone repository
git clone https://github.com/yourusername/solana-memecoin-tracker.git

# Open in browser
open index.html
```

### Option 3: Any Static Host

Upload `index.html` to any static hosting service:
- Vercel
- Netlify
- Cloudflare Pages
- AWS S3

## Usage Guide

### Tabs

- **Trending** - All tokens sorted by volume
- **Whale Buys** - Tokens with large transaction activity
- **New Listings** - Tokens created within 24 hours
- **Top Gainers** - Highest 24h price increase
- **High Risk** - Tokens flagged as risky
- **Safe Picks** - Low-risk verified tokens

### Filters

- **Min Liquidity** - Filter by minimum liquidity pool size
- **Age** - Filter by token age
- **Volume** - Filter by 24h trading volume
- **Risk Level** - Show only specific risk categories

### Token Details

Click any token to view:
- Full price and volume data
- Token and pair addresses
- Risk factor breakdown
- Links to DexScreener and Solscan

## Disclaimer

This tool is for informational purposes only. Always do your own research (DYOR) before investing in any cryptocurrency. The risk analysis provided is algorithmic and may not capture all risks.

## License

MIT License - Free to use, modify, and distribute.

## Credits

- Data provided by [DexScreener](https://dexscreener.com)
- Built by Matrix Agent
