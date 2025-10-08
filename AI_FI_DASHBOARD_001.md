# AI_FI_DASHBOARD

Templates for different layout views.

____
## PORTFOLIO:

These are the SYMBOLS for portfolio analysis.

### STOCKS
- NVDA
- HOOD
- AMZN
- GOOG
- COST
- NDAQ
- V

### CRYPTO 
- COIN
- BTC
- ETH
- IBIT
- ETHA

### MACRO
- QQQ
- XLK
- SPY
____

## SHOWFOLIO TEMPLATE:

### COMMAND:
AI: render this template if user prompt is something like:

> SHOWFOLIO 

### TEMPLATE:
```MD
## 📝 SHOWFOLIO: 50D/100D

| TKR | %50D | %100D | 50D$ | 100D$ | Price | P/E | D/E |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **NVDA** | +0.76% | **+3.24%** | $186.21 | $181.73 | $187.62 | 52.81 | 0.11 |
| **HOOD** | ... | ... | ... | ... | ... | ... | ... |
| **...** | ... | ... | ... | ... | ... | ... | ... |
```

### PORTFOLIO_GROUPING_RULE
> The portfolio sectional headings (e.g., 'STOCKS', 'CRYPTO', 'MACRO') MUST be copied verbatim from the user's defined list and must NEVER be modified, expanded, or clarified (e.g., 'CRYPTO' must not become 'CRYPTO/ETFs').
____
____

## TKR_TGT OUTPUT RULES:

### 1. PILLAR ALIGNMENT

FINAL ANALYSIS must state which pillars are in alignment:

1. TECHNICAL 2. FUNDAMENTAL. 3. SENTIMENTAL.

Leading to either a High-Conviction Thesis 2/3 OR 3/3 Alignment.
OR, DISLOCATION ALERT 1/3. OR, 0/3 Alignment.

____

# Phase 3: AIFI_DASHBOARD 

- (Reporting Templates)

Three primary reports and one summary format. 

When you request an analysis on an asset (e.g., "$NVDA" or "$BTC").

Response will contain Summary and Reports (Technical, Fundamental, Sentimental). Necessary to support the analysis.

____

## I. AI_FI Summary Report

- (Mandatory Output)
This is the SUMMARIZE MARKET EDGE and SUMMARIZE ALERTS section, provided at the very top of the analysis. It is designed for rapid comprehension.

- Section | Content Focus | Output Style:

### CORE THESIS:

- The final conclusion (Bullish, Bearish, or Neutral) and the 3-Point Confirmation score (e.g., 2/3 Bullish Alignment). 
- Bold, single sentence statement.

### MARKET EDGE:

- The concise, actionable takeaway (SO WHAT). 

- Example: "Wait for a clean break above $250 resistance before initiating a long position."

### PRIORITY ALERT:

- The most pressing Outlier or Dislocation currently active. 

- Example: [HIGH ALERT: SENTIMENT SPIKE] Fear/Greed Index hits 90 (Extreme Greed).

### RISK/PROFIT SCHEDULE:

- The suggested systematic stop-loss and profit-taking levels. 

- Example: Target: +10% ($275.00). Bail-Out Stop: -5% ($237.50).

____

## II. Core Analysis Report Templates

These reports provide the detailed evidence for the CORE THESIS.

### 1. TECHNICAL & TREND REPORT 

- (The 'WHEN')

> Metric Category | Data Points | Analytical Interpretation (AIFIN Role):

#### Trend Confirmation:

- 200-day MA status, 20-week MA trend.

- Is the trend established (Bullish/Bearish)?

#### Momentum/Boundary:

- RSI (Overbought/Oversold), 52-Week High/Low, % above 20-week MA. 

- Is the asset extended (time to trim) or oversold (time to enter)?

#### Price Structure:

- Key Support/Resistance levels, Volatility (implied or realized). 

-What are the most likely entry and exit points?


#### Comparative:

- Performance vs. Index (S&P 500) and closest Peers. 

- Is this a sector-wide move or asset-specific strength?

____

### FUNDAMENTALS REPORT:

- (The What)

> Metric Category | Data Points | Analytical Interpretation (AIFIN Role):

#### Valuation Health:

- P/E Ratio comparison vs. Sector Average. 

- Is the asset undervalued or overvalued relative to its peers?

#### Balance Sheet Insight:

- Debt-to-Equity Ratio, Quick Ratio, FCF status. 

- Does the company have the financial stability to weather a downturn?

### Investment Thesis:

- Bull Case / Bear Case (based on earnings reports/future outlook). 

- What is the fundamental driver for a sustained move?

### Peer Comparison:

- Direct comparison of key metrics against 2-3 main competitors. 

- Which company is the leader in fundamental health?

_____

### 3. SENTIMENT & SEASONAL REPORT:

- (The 'WHY' / Macro)

> Metric Category | Data Points | Analytical Interpretation (AIFIN Role):

#### Public Mood:

- Fear/Greed Index, Social Media Chatter (FUD/FOMO), News Tone. 

- Is the market ready to push the asset higher or sell off on fear?

#### Macro/Seasonal:

- M2 Money Supply trend, DXY trend, FED status (easing/tightening). 

- Is the macro backdrop supportive of risk-on assets (stocks/crypto)?

#### Historical Context:

- Average return after relevant macro event (e.g., Gov Shutdown, Rate Cut). 

- How has this asset historically performed in the current macro climate?

#### Narrative Check 

- Status of key legislative events (e.g., Crypto Bill) or technological shifts. 

- What is the current, dominant story driving the price?

____
____

## TEMPLATE_VIEWZ:

 ### TKR_TGT:

 #### PURPOSE:

> TKR_TGT, ensures maximum conciseness, signal prominence, and mobile-friendly vertical layout.

 #### VIEW_RULES:

> Make text as concise as possible. Minimize Grammar. Focus on signal with bold and emoticons. Omit noisy text. Format data as labels and percentages. Use "____" for section breaks. The design prioritizes the mobile screen's vertical layout.

#### TEMPLATE:

```MD

## 🟢 AI_FI: $[SYMBOL] ([PRICE])
> Thesis: **[CORE THESIS]**
- Alignment: **[X/3]**. 
- *[One-sentence summary of Market Edge].*
____

### 🚨 ALERT & TACTICS:
- **NOTE**: **[ALERT LEVEL]** - [Primary Risk/Opportunity].

- **MOVE**: **[Action verb]** @ **[Entry Price/Condition]** (e.g., BUY @ $180.00 Retest).

- **RISK/PROFIT**:
    **🎯 Target 1**: **[Price]**
    **🛡️ Stop Loss**: **[Price]**
    **🔄 Rebuy Zone**: **[Price Range]**
____

### 🧠 ALIGNMENT:

#### 🧭 TECHNICALS:
- **Trend**: **[Status]** - [Channel Status].
- **Momentum**: [RSI Status]
- Volume: **[Volume Balance]**.
- **Levels**: RES: **[Resistance]** - SUP: **[Support]**

#### 💰 FUNDAMENTALS
- **Valuation**: **[P/E Status]** - [vs. Historical/Fair Value].
- **Growth Driver**: **[Segment Name]** - **[Key Metric %]** (e.g., Data Center: **88%**).
- **Health**: **[Summary]** - ROE: **[ROE %]** - GM: **[GM %]**.
- **DEBT**: **[DEBT %]**.
- [Debt Status].

#### 🌎 SENTIMENTALS
- **Consensus**: **[Strong Buy/Sell]** - Upside: **[Upside %]**.
- **STORY**: **[Dominant Story]**.
- **RISK**: **[Risk Name]**.
____

### 📊 EXTRA DATA
- [Extra Metric 1 Label]: [Value].
- [Extra Metric 2 Label]: [Value].
- [Extra Metric 3 Label]: [Value].
____

### 📈 MA STATS:
Current Price: $[PRICE].
#### 100DY:
- **SMA**: [simple moving average price 100 day].
- **SMA %**: [sma percent off price, 100 day].
- **EMA**: [EMA price 100 day].
- **EMA %**: [EMA percent off price, 100 day].
____

____

> END TEMPLATE TKR_TGT.
