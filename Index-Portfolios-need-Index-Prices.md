**Product Requirements Document**  
**Indexed Portfolio Valuation Enhancement**

### **1. Overview**
This document outlines the requirements for enhancing the valuation methodology of indexed portfolios within the Portfolio Management System (PMS). The goal is to ensure that indexed portfolios are valued using start-of-day prices from the respective index provider to improve tracking accuracy and portfolio performance alignment.

### **2. Business Justification**
Currently, indexed portfolios rely on a generic price provider, leading to price differences due to varying indexing methodologies. These discrepancies introduce tracking errors that negatively impact both portfolio management and performance reporting. Sourcing prices directly from the index provider will help portfolio managers maintain the portfolio’s performance as close as possible to the underlying index.

### **3. Requirements**
#### **3.1 Must-Have (2025 Implementation)**
- **Valuation Source:** Indexed portfolios must be valued using start-of-day prices from the respective index provider.
- **Usage Across Organization:** The valuations derived from index provider prices should be consistently applied across all relevant functions within the organization, including performance measurement, reporting, and risk management.
- **System Integration:** The Portfolio Management System must support the automated ingestion of index provider price feeds and apply them systematically to indexed portfolios.
- **Tracking Error Reduction:** The updated valuation approach should minimize tracking error caused by price discrepancies, aligning portfolio valuation closer to the index.

#### **3.2 Nice-to-Have (Future Consideration, Beyond 2025)**
- **Corporate Actions Source:** Corporate actions (e.g., dividends, stock splits, mergers) should also be sourced directly from the index provider to further improve alignment between portfolio valuations and index performance.
- **Extended Data Coverage:** Future enhancements may include supporting multiple index providers to accommodate different portfolio strategies.

### **4. Stakeholders**
- Portfolio Managers
- Performance & Risk Teams
- Reporting Teams
- IT & Data Engineering Teams

### **5. Implementation Considerations**
- **Data Feeds & Contracts:** Evaluate existing index provider agreements to ensure access to start-of-day pricing data and corporate actions.
- **Technical Integration:** Design and implement API or file-based integrations for retrieving index provider prices and corporate actions.
- **Validation & Reconciliation:** Ensure that the retrieved prices align with expected index values through automated validation checks.
- **Change Management:** Communicate changes to all impacted teams and update valuation methodologies accordingly.

### **6. Success Criteria**
- **Reduction in Tracking Error:** A measurable reduction in portfolio tracking error compared to previous valuation methods.
- **Consistent Valuation:** Uniform application of index provider prices across performance reporting and risk calculations.
- **Stakeholder Satisfaction:** Positive feedback from portfolio managers and reporting teams on improved accuracy and usability of valuations.

This requirement ensures that indexed portfolios are valued in a way that optimally reflects index performance while laying the groundwork for future enhancements in corporate action sourcing.

For the same ticker (i.e., the same underlying security), different indices can have varying market capitalizations due to differences in their **index methodologies**. Here are some common types of indices where market cap differences may arise:  

### **1. Price-Weighted Index**  
- Market cap impact: **Ignores market capitalization; weights stocks by price per share**.  
- Example: Dow Jones Industrial Average (DJIA).  
- A high-priced stock in the index has a greater influence, regardless of its market cap.  

### **2. Market-Cap Weighted Index**  
- Market cap impact: **Weights stocks based on their total market capitalization**.  
- Example: S&P 500, MSCI World, FTSE 100.  
- Larger companies have a higher weight in the index.  

### **3. Float-Adjusted Market-Cap Weighted Index**  
- Market cap impact: **Only considers the publicly available (free-float) shares in market cap weighting**.  
- Example: MSCI Global Investable Market Indexes (GIMI), FTSE Russell Indices.  
- Stocks with high insider or government ownership have lower weights than in a full-market-cap index.  

### **4. Equal-Weighted Index**  
- Market cap impact: **Ignores market capitalization; assigns equal weight to all stocks in the index**.  
- Example: S&P 500 Equal Weight Index (EWI).  
- Smaller stocks receive the same weight as larger stocks, affecting overall index market cap.  

### **5. Fundamental/Factor-Weighted Index**  
- Market cap impact: **Weights stocks based on metrics like earnings, revenue, or dividends instead of market cap**.  
- Example: RAFI Fundamental Indexes, MSCI Value/Growth Indices.  
- Companies with strong fundamentals may have higher weights than their actual market capitalization.  

### **6. Sector or Thematic Indices**  
- Market cap impact: **Only includes stocks from a specific sector, leading to different aggregate index market caps**.  
- Example: S&P 500 Information Technology Index, NASDAQ-100.  
- A company may have different weights across multiple sector indices.  

### **7. Custom/Proprietary Indices**  
- Market cap impact: **Created for specific investment strategies, ESG factors, or regional adjustments**.  
- Example: MSCI ESG Leaders Index, FTSE Climate Transition Index.  
- A stock’s weighting may differ based on ESG scoring or regional exposure.  

### **8. Country or Regional Indices**  
- Market cap impact: **Same company can be included in different regional indices with different market caps**.  
- Example: MSCI USA, MSCI Emerging Markets, MSCI Europe.  
- If a company is cross-listed or has substantial operations in multiple regions, its weighting will vary.  

Each of these index types can lead to **differences in total index market cap** and a stock’s weighting, which in turn affects **tracking error** if portfolios use different index providers or methodologies.  

Would you like a deeper dive into any specific type?
