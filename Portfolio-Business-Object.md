**Portfolio Business Object Model**

---

## **1. Portfolio Object**  
Represents an investment portfolio managed by the asset manager.

| **Attribute**          | **Type**       | **Description** |
|------------------------|---------------|----------------|
| `portfolio_id`        | String (UUID)  | Unique identifier for the portfolio. |
| `portfolio_name`      | String         | Descriptive name of the portfolio. |
| `portfolio_type`      | Enum           | Type of portfolio (Equity, Fixed Income, Multi-Asset, Alternatives). |
| `strategy`           | String         | Investment strategy (Growth, Income, Market Neutral). |
| `base_currency`      | String (ISO 4217) | Primary currency (USD, EUR, GBP). |
| `aum`               | Decimal        | Assets under management in base currency. |
| `benchmark`         | String         | Reference index (S&P 500, MSCI World). |
| `inception_date`    | Date           | Date when the portfolio was created. |
| `mandate_restrictions` | List<String>  | Client-specific restrictions (e.g., ESG exclusions). |
| `client_id`         | String         | Identifier for the client associated with the portfolio. |
| `status`            | Enum           | Active, Closed, or Inactive. |

---

## **2. Position Object**  
Represents individual holdings within the portfolio.

| **Attribute**          | **Type**       | **Description** |
|------------------------|---------------|----------------|
| `position_id`         | String (UUID)  | Unique identifier for the position. |
| `portfolio_id`        | String (FK)    | Foreign key linking to `Portfolio`. |
| `instrument_id`       | String (FK)    | Foreign key linking to `Instrument`. |
| `quantity`           | Decimal        | Number of units/shares held. |
| `market_value`       | Decimal        | Current market value in portfolio’s base currency. |
| `cost_basis`         | Decimal        | Original cost of acquisition. |
| `currency`          | String (ISO 4217) | Currency of the position. |
| `unrealized_pnl`     | Decimal        | Unrealized profit/loss. |
| `sector`            | String         | Sector classification (Technology, Healthcare). |
| `country_exposure`   | String         | Country of risk exposure. |
| `last_updated`       | Timestamp      | Last time the position was updated. |

---

## **3. Instrument Object**  
Represents financial instruments in the portfolio.

| **Attribute**          | **Type**       | **Description** |
|------------------------|---------------|----------------|
| `instrument_id`       | String (UUID)  | Unique identifier for the instrument. |
| `instrument_name`     | String         | Name of the security (Apple Inc.). |
| `ticker`             | String         | Exchange ticker symbol (AAPL, TSLA). |
| `isin`               | String (ISO 6166) | International Securities Identification Number. |
| `asset_class`        | Enum           | Equity, Fixed Income, Derivative, Alternative. |
| `sub_asset_class`    | String         | More granular classification (Corporate Bonds, REITs). |
| `currency`          | String (ISO 4217) | Currency the instrument is traded in. |
| `exchange`          | String         | Trading exchange (NYSE, LSE). |
| `liquidity_profile`  | String         | Classification of liquidity (High, Medium, Low). |
| `credit_rating`      | String         | If applicable, credit rating for fixed income instruments. |
| `issue_date`        | Date           | Date the security was issued. |

---

## **4. Transaction Object**  
Represents a historical record of financial activities in a portfolio.

| **Attribute**          | **Type**       | **Description** |
|------------------------|---------------|----------------|
| `transaction_id`      | String (UUID)  | Unique identifier for the transaction. |
| `portfolio_id`        | String (FK)    | Foreign key linking to `Portfolio`. |
| `trade_id`           | String (FK)    | If applicable, links to a trade order. |
| `instrument_id`       | String (FK)    | Foreign key linking to `Instrument`. |
| `transaction_type`    | Enum           | Trade, Dividend, Coupon Payment, Fee, Tax. |
| `transaction_date`    | Timestamp      | Date and time of the transaction. |
| `amount`            | Decimal        | Monetary value of the transaction. |
| `currency`          | String (ISO 4217) | Transaction currency. |

---

## **5. Portfolio Optimization Output Object**  
Represents recommended portfolio adjustments from an optimization engine.

| **Attribute**          | **Type**       | **Description** |
|------------------------|---------------|----------------|
| `optimization_run_id`  | String (UUID)  | Unique identifier for the optimization run. |
| `portfolio_id`        | String (FK)    | Foreign key linking to `Portfolio`. |
| `objective`         | Enum           | Maximize Return, Minimize Risk, ESG Alignment. |
| `recommended_trades` | List<Trade>    | Suggested trades to meet optimization goals. |
| `risk_metrics`      | JSON           | Output metrics (VaR, Tracking Error, Drawdown). |
| `expected_return`   | Decimal        | Projected portfolio return post-optimization. |
| `constraints_applied` | List<String>   | Constraints used in optimization (Sector Limits, ESG). |

---

## **Relationships**  
- **Portfolio ↔ Positions** (One-to-Many)  
- **Portfolio ↔ Transactions** (One-to-Many)  
- **Portfolio ↔ Trades** (One-to-Many)  
- **Portfolio ↔ Cash Flows** (One-to-Many)  
- **Portfolio ↔ Portfolio Optimization** (One-to-One per run)  

This structured model ensures scalability for event-driven architectures and aligns with real-time investment processing, risk assessment, and performance reporting.

