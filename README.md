# 📊 SMC Ultimate Edition - Smart Money Concept Institutional Pro

<div align="center">

![Version](https://img.shields.io/badge/version-1.00-blue.svg)
![License](https://img.shields.io/badge/license-Custom-green.svg)
![Platform](https://img.shields.io/badge/platform-MetaTrader%205-orange.svg)
![Language](https://img.shields.io/badge/language-MQL5-red.svg)

**Professional-Grade Smart Money Concepts Indicator for MetaTrader 5**

*Decode institutional trading patterns with precision and confidence*

[Features](#-features) • [Installation](#-installation) • [Configuration](#%EF%B8%8F-configuration) • [Usage](#-usage-guide) • [Screenshots](#-screenshots)

---

</div>

## 🎯 Overview

**SMC Ultimate Edition** adalah indikator MetaTrader 5 yang dirancang untuk trader profesional yang ingin memahami dan mengikuti pergerakan "Smart Money" atau institutional traders. Indikator ini mengintegrasikan konsep-konsep trading institusional tingkat lanjut dalam satu platform yang powerful dan user-friendly.

### 🏆 Kenapa SMC Ultimate Edition?

- ✅ **Deteksi Multi-Timeframe** - Analisis HTF, MTF, dan LTF secara bersamaan
- ✅ **Order Block Detection** - Identifikasi zona supply & demand institusional
- ✅ **Fair Value Gap (FVG)** - Deteksi imbalance market otomatis
- ✅ **Liquidity Mapping** - Visualisasi equal highs/lows dan liquidity pools
- ✅ **Market Structure Analysis** - BOS, CHoCH, HH/HL, LH/LL detection
- ✅ **PO3 Framework** - Power of Three cycle recognition
- ✅ **Smart Dashboard** - Real-time market analysis pada chart
- ✅ **Advanced Alerts** - Multi-channel notification system
- ✅ **Risk Management** - Built-in position sizing dan R:R calculator

---

## ⚡ Features

### 📈 Core SMC Features

#### 1. **Market Structure Detection**
- Break of Structure (BOS) identification
- Change of Character (CHoCH) detection
- Higher Highs / Higher Lows (HH/HL) tracking
- Lower Highs / Lower Lows (LH/LL) tracking
- Trend strength measurement
- Automatic bias determination (Bullish/Bearish/Neutral)

#### 2. **Order Block Analysis**
- Institutional order block detection
- Fresh vs mitigated OB classification
- OB strength scoring system
- Test count tracking (maximum 3 tests)
- Body ratio validation (minimum 60%)
- Automatic OB invalidation after mitigation
- Support for up to 10 active order blocks

#### 3. **Fair Value Gap (FVG) Detection**
- Bullish and bearish FVG identification
- Gap size validation (minimum 0.5 ATR)
- Volume spike confirmation
- FVG status tracking:
  - `[A]` Active
  - `[F]` Filling
  - `[X]` Filled
  - `[M]` Mitigated
- Auto-expiry after 100 candles
- Support for up to 15 active FVGs

#### 4. **Liquidity Analysis**
- Equal Highs (EQH) detection
- Equal Lows (EQL) detection
- Previous Day High/Low (PDH/PDL) levels
- Weekly Open/High/Low levels
- Monthly Open/High/Low levels
- Liquidity sweep detection
- Tolerance-based level clustering

#### 5. **PO3 (Power of Three) Framework**
- Accumulation phase detection
- Manipulation phase tracking
- Distribution phase identification
- Complete cycle recognition
- Visual phase indicators on dashboard

#### 6. **Trading Setup Generator**
- **OB+FVG Setup**: Combined order block and fair value gap
- **MSS+LIQ Setup**: Market structure shift with liquidity sweep
- **PO3 Full Setup**: Complete power of three cycle
- Automatic entry zone calculation
- Multi-level take profit targets (TP1, TP2, TP3)
- Stop loss placement with buffer
- Risk-to-reward ratio validation (minimum 2.5:1)
- Position sizing calculator

### 🎨 Visual Features

#### Interactive Dashboard
Real-time display of:
- Current market bias and structure
- Active bullish/bearish order blocks (top 2 each)
- Active bullish/bearish FVGs with status
- Equal highs and lows with test count
- PDH/PDL levels
- Current PO3 phase
- Active trading setup details
- Entry zones, SL, and TP levels
- Position size recommendation

#### Chart Elements
- Color-coded BOS markers (🟢 Lime for bullish)
- Color-coded CHoCH markers (🔵 Blue for bullish, 🟠 Orange for bearish)
- Order block rectangles with transparency
- FVG zones with distinct colors
- Liquidity level lines
- PO3 phase zones
- Custom labels and annotations

### 🔔 Alert System

Multi-channel notification system:
- **Screen Alerts** - Pop-up alerts on MetaTrader
- **Push Notifications** - Mobile app notifications
- **Email Alerts** - Email notifications for key events

Alert triggers:
- Break of Structure (BOS)
- Change of Character (CHoCH)
- New Order Block formation
- Fair Value Gap detection
- Liquidity sweep events
- High-probability trading setups

### 🎛️ Advanced Settings

#### SMC Core
- HTF/MTF/LTF timeframe selection
- Volume confirmation toggle
- Session filter (Asian/London/New York)
- Swing lookback period
- ATR multiplier for swing detection

#### Order Block
- Minimum candles requirement
- Body ratio threshold
- Strength scoring threshold
- Maximum test count
- Move multiplier validation
- Maximum active blocks limit

#### Fair Value Gap
- Minimum gap size
- Volume spike requirement
- Expiry candle count
- Maximum active FVGs

#### Liquidity
- Price tolerance for clustering
- Minimum test count
- PDH/PDL visibility toggle
- Weekly/Monthly levels toggle

#### Risk Management
- Risk per trade percentage
- Minimum risk-reward ratio
- Maximum daily loss limit
- Auto-trading toggle
- Partial close feature
- Stop loss buffer percentage

---

## 🚀 Installation

### Prerequisites
- MetaTrader 5 platform (build 3661 or higher recommended)
- Basic understanding of Smart Money Concepts
- Familiarity with MetaTrader 5 interface

### Installation Steps

1. **Download the Indicator**
   ```
   Download SMC_Ultimate_Edition.mq5
   ```

2. **Install to MetaTrader 5**
   - Open MetaTrader 5
   - Go to `File` → `Open Data Folder`
   - Navigate to `MQL5` → `Indicators`
   - Copy `SMC_Ultimate_Edition.mq5` to this folder

3. **Compile the Indicator**
   - Open MetaEditor (F4 in MT5)
   - Locate `SMC_Ultimate_Edition.mq5` in Navigator
   - Right-click → `Compile`
   - Ensure compilation is successful (0 errors)

4. **Apply to Chart**
   - In MT5, open Navigator (Ctrl+N)
   - Expand `Indicators` → `Custom`
   - Drag `SMC_Ultimate_Edition` onto your chart
   - Configure settings as needed
   - Click `OK`

---

## ⚙️ Configuration

### Quick Start Settings

#### For Scalping (M1-M5)
```
HTF = H1
MTF = M15
LTF = M5
SwingLookback = 2
FVGMinimumGap = 0.3
```

#### For Day Trading (M15-H1)
```
HTF = H4
MTF = H1
LTF = M15
SwingLookback = 2-3
FVGMinimumGap = 0.5
```

#### For Swing Trading (H4-D1)
```
HTF = D1
MTF = H4
LTF = H1
SwingLookback = 3-5
FVGMinimumGap = 0.8
```

### Recommended Settings

```mql5
// === SMC CORE ===
HTF = PERIOD_H4
MTF = PERIOD_H1
LTF = PERIOD_M15
UseVolumeConfirmation = true
UseSessionFilter = true
SwingLookback = 2
ATRMultiplierSwing = 1.5

// === ORDER BLOCK ===
OBMinimumCandles = 3
OBBodyRatio = 60.0
OBStrengthThreshold = 60.0
MaxOBTests = 3
MaxActiveOB = 10

// === FVG ===
FVGMinimumGap = 0.5
RequireVolumeSpike = true
FVGExpiryCandles = 100
MaxActiveFVG = 15

// === TRADING ===
RiskPerTrade = 1.0
MinRiskReward = 2.5
MaxDailyLoss = 3.0
EnableAutoTrading = false
UsePartialCloses = true
```

### Color Customization

```mql5
// Bullish Elements
BullishOBColor = clrLimeGreen
FVGBullishColor = clrDodgerBlue

// Bearish Elements
BearishOBColor = clrCrimson
FVGBearishColor = clrGold

// Structural Elements
LiquidityColor = clrMagenta
StructureColor = clrWhite

// PO3 Phases
PO3AccumColor = clrTeal
PO3ManipColor = clrOrangeRed
PO3DistColor = clrMediumPurple
```

---

## 📖 Usage Guide

### Understanding the Dashboard

The dashboard is divided into 6 panels:

#### Panel 1: Market Structure
- **BIAS**: Current market direction (BULL/BEAR/NEUTRAL)
- **TREND**: Structure type (HH/HL, LH/LL, RANGING)
- **BOS**: Break of structure count
- **CHoCH**: Change of character count

#### Panel 2: Order Blocks
- **BULL OB**: Active bullish order blocks count
  - Shows top 2 OBs with price ranges
- **BEAR OB**: Active bearish order blocks count
  - Shows top 2 OBs with price ranges

#### Panel 3: Fair Value Gaps
- **BULL FVG**: Active bullish FVGs with status
- **BEAR FVG**: Active bearish FVGs with status
- Status indicators: [A]ctive, [F]illing, [X] Filled, [M]itigated

#### Panel 4: Liquidity Levels
- **EQUAL HIGHS**: EQH levels with test count
- **EQUAL LOWS**: EQL levels with test count
- **PDH/PDL**: Previous day high and low

#### Panel 5: PO3 Phase
- **ACCUMULATION**: Green when active
- **MANIPULATION**: Orange when active
- **DISTRIBUTION**: Purple when active or "WAIT"

#### Panel 6: Trading Setup
When a setup is detected:
- **SETUP**: Type (OB+FVG, MSS+LIQ, PO3)
- **PROB**: Probability percentage
- **TYPE**: Direction (BULLISH/BEARISH)
- **ENTRY**: Entry zone range
- **SL**: Stop loss level
- **TP1/TP2/TP3**: Take profit targets
- **R:R**: Risk to reward ratio
- **SIZE**: Suggested position size

When no setup:
- Shows "NO ACTIVE SETUP"
- Displays HTF and LTF bias for context

### Trading Strategy Examples

#### Strategy 1: Order Block + FVG Confluence

```
1. Wait for HTF bias alignment
2. Identify fresh order block on MTF
3. Look for FVG in same direction
4. Wait for price to enter OB+FVG zone
5. Enter on LTF confirmation
6. SL below/above OB
7. TP at next liquidity level
```

#### Strategy 2: Liquidity Sweep + MSS

```
1. Identify equal highs/lows
2. Wait for liquidity sweep
3. Look for market structure shift
4. Enter on pullback to OB
5. SL beyond swept liquidity
6. TP at opposing liquidity
```

#### Strategy 3: PO3 Complete Cycle

```
1. Identify accumulation phase
2. Wait for manipulation (liquidity grab)
3. Enter during distribution phase
4. Use OB from manipulation as entry
5. SL beyond manipulation wick
6. TP at HTF target
```

### Risk Management Rules

1. **Maximum Risk per Trade**: 1-2% of account
2. **Minimum R:R Ratio**: 2.5:1
3. **Daily Loss Limit**: 3% maximum
4. **Partial Profit Taking**:
   - Close 30% at TP1
   - Close 30% at TP2
   - Let 40% run to TP3
5. **Stop Loss Management**:
   - Never move SL against you
   - Trail after TP1 is hit
   - Break-even after TP2

### Session-Based Trading

#### Asian Session (23:00-08:00 GMT)
- Range-bound trading
- Lower volatility
- Good for range plays

#### London Session (07:00-16:00 GMT)
- High volatility
- Major moves
- Best for trend trading

#### New York Session (12:00-21:00 GMT)
- Continuation or reversal
- High volume
- Good for momentum

#### Overlap (12:00-16:00 GMT)
- Maximum liquidity
- Best setups
- Highest probability

---

## 🎓 SMC Concepts Explained

### Break of Structure (BOS)
A break of structure occurs when price breaks beyond the previous swing high (in uptrend) or swing low (in downtrend), confirming trend continuation.

**Bullish BOS**: Price closes above previous swing high
**Bearish BOS**: Price closes below previous swing low

### Change of Character (CHoCH)
A change of character signals a potential trend reversal when price breaks against the current trend structure.

**Bullish CHoCH**: In downtrend, price breaks above previous lower high
**Bearish CHoCH**: In uptrend, price breaks below previous higher low

### Order Blocks (OB)
Order blocks are zones where institutional orders were placed. They represent areas of high buying or selling interest.

**Bullish OB**: Last down-candle before strong move up
**Bearish OB**: Last up-candle before strong move down

**Fresh OB**: Never tested
**Mitigated OB**: Already reacted to (loses validity)

### Fair Value Gap (FVG)
A fair value gap is a price imbalance created by aggressive buying or selling, leaving a gap in the chart.

**Bullish FVG**: Gap between candle 1 high and candle 3 low (upward move)
**Bearish FVG**: Gap between candle 1 low and candle 3 high (downward move)

Price tends to return to fill these gaps (50-75% fill common).

### Liquidity
Liquidity refers to areas where stop losses cluster, typically at obvious highs/lows.

**Buy-Side Liquidity**: Above equal highs, resistance levels
**Sell-Side Liquidity**: Below equal lows, support levels

Smart money often "sweeps" liquidity before reversing.

### PO3 (Power of Three)
The Power of Three is a daily cycle pattern:

1. **Accumulation** (Asian Session): Consolidation, positioning
2. **Manipulation** (London Open): Liquidity sweep, false moves
3. **Distribution** (London/NY): Real move, profit taking

---

## 🔧 Troubleshooting

### Dashboard Not Showing
- Check `ShowDashboard = true` in settings
- Adjust `DashboardX` and `DashboardY` if off-screen
- Ensure chart has enough space on left side

### No Order Blocks Detected
- Lower `OBStrengthThreshold` (try 50.0)
- Reduce `OBBodyRatio` (try 50.0)
- Check if `MaxActiveOB` limit is reached
- Ensure sufficient historical data is loaded

### Alerts Not Working
- Verify `EnableAlerts = true`
- Check specific alert toggles (AlertOnBOS, etc.)
- For push notifications, enable in MT5 settings
- For email, configure SMTP in MT5

### FVG Not Appearing
- Reduce `FVGMinimumGap` (try 0.3)
- Set `RequireVolumeSpike = false` for testing
- Check `MaxActiveFVG` limit
- Ensure timeframe has enough volatility

### Performance Issues
- Reduce `MaxActiveOB` and `MaxActiveFVG`
- Increase `FVGExpiryCandles` (faster cleanup)
- Disable `ShowAllElements` for cleaner chart
- Use on H1 or higher timeframes

---

## 📊 Screenshots

### Dashboard Overview
The comprehensive dashboard shows all critical SMC elements in real-time:
- Market bias and structure
- Active order blocks with price levels
- FVG zones and their status
- Liquidity levels (EQH/EQL)
- Current PO3 phase
- Active trading setups with entry/exit details

### Chart Elements
- **Green Arrows**: Bullish BOS
- **Red Arrows**: Bearish BOS
- **Blue Arrows**: Bullish CHoCH
- **Orange Arrows**: Bearish CHoCH
- **Green Boxes**: Bullish Order Blocks
- **Red Boxes**: Bearish Order Blocks
- **Blue Zones**: Bullish FVG
- **Gold Zones**: Bearish FVG
- **Magenta Lines**: Liquidity Levels

---

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. **Report Bugs**: Open an issue with detailed description
2. **Suggest Features**: Share your ideas for improvements
3. **Submit Pull Requests**: Code improvements, bug fixes
4. **Share Strategies**: Document successful trading strategies
5. **Improve Documentation**: Help make this README better

### Development Guidelines
- Follow MQL5 coding standards
- Comment your code thoroughly
- Test on multiple timeframes and symbols
- Ensure backward compatibility

---

## 📄 License

© Copyright by M4DI~UciH4

This indicator is provided as-is for educational and trading purposes. 

**Disclaimer**: Trading involves risk. Past performance does not guarantee future results. Use this indicator at your own risk. Always practice proper risk management.

---

## 📞 Support & Contact

- **GitHub**: [RizkyEvory](https://github.com/RizkyEvory)
- **Issues**: [Report Issues](https://github.com/RizkyEvory/SMC-Ultimate-Edition/issues)
- **Discussions**: [Community Forum](https://github.com/RizkyEvory/SMC-Ultimate-Edition/discussions)

---

## 🙏 Acknowledgments

Special thanks to:
- The SMC trading community
- MetaTrader 5 development team
- All contributors and testers
- Traders who provided feedback

---

## 📚 Additional Resources

### Recommended Reading
- **Smart Money Concepts**: Understanding institutional trading
- **ICT Concepts**: Inner Circle Trader methodologies
- **Order Flow Analysis**: Reading market microstructure
- **Volume Profile**: Understanding price acceptance

### Video Tutorials
- Order Block Trading Strategies
- Fair Value Gap Entry Techniques
- Liquidity Sweep Patterns
- PO3 Framework Application

### Trading Communities
- SMC Trading Discord Servers
- ICT Trading Forums
- MetaTrader Community

---

## 🗺️ Roadmap

### Version 1.1 (Planned)
- [ ] Multi-symbol analysis
- [ ] Strategy backtesting module
- [ ] Trade journal integration
- [ ] Advanced statistics panel

### Version 1.2 (Future)
- [ ] Machine learning setup scoring
- [ ] Correlation analysis
- [ ] News event integration
- [ ] Mobile app companion

### Version 2.0 (Long-term)
- [ ] Full automation capability
- [ ] Portfolio management
- [ ] Social trading features
- [ ] Cloud-based analytics

---

## 🔍 FAQ

**Q: What timeframes work best?**
A: M15, H1, and H4 provide the best balance of signals and reliability.

**Q: Can I use this for scalping?**
A: Yes, but adjust settings for lower timeframes and expect more signals.

**Q: How accurate are the setups?**
A: Accuracy depends on market conditions, typically 60-70% win rate with proper management.

**Q: Does it repaint?**
A: No, all signals are final once the candle closes.

**Q: Can I automate trading with this?**
A: Built-in auto-trading is available, but manual confirmation is recommended.

**Q: What symbols are supported?**
A: All MT5 symbols: Forex, Indices, Commodities, Crypto, Stocks.

**Q: Do I need special broker features?**
A: No, works with any MT5 broker. Hedge accounting recommended.

**Q: How much capital do I need?**
A: Minimum $500 recommended for proper risk management (1% risk = $5 per trade).

---

<div align="center">

### ⭐ If you find this indicator useful, please star this repository! ⭐

**Happy Trading! 📈🚀**

*Remember: The best indicator is the one between your ears. This tool assists your analysis, not replaces it.*

---

Made with ❤️ by **M4DI~UciH4**

</div>
