**Product Requirements Document: Look-Through for Portfolio Management System**

## **1. Introduction**
### **1.1 Purpose**
The purpose of this document is to define the requirements for implementing look-through functionality within the portfolio management system. The feature will provide transparency into the underlying securities of various investment vehicles, ensuring accurate exposure analysis and risk management.

### **1.2 Scope**
The system will support look-through for:
- Indexed portfolios containing index futures
- Non-indexed portfolios containing fund-of-funds, internal funds, third-party funds, and hedge funds

## **2. Business Requirements**
### **2.1 Look-Through for Indexed Portfolios**
For indexed portfolios, the system will perform a **direct look-through** into the underlying constituents of the index. This means:
- If a portfolio holds an index future (e.g., S&P 500 futures), the system will decompose the position into the weighted underlying securities of the index.
- The weights of each underlying security will be derived based on the index’s composition and the portfolio’s exposure.
- The system should update the index composition dynamically based on the latest index rebalancing data.

### **2.2 Look-Through for Non-Indexed Portfolios**
For non-indexed portfolios containing fund-of-funds, internal funds, third-party funds, and hedge funds, a **proxy-based look-through** mechanism will be required. The system should support:
- **Index Proxy Approach:** Assigning a representative index to approximate the underlying security composition of a fund when detailed holdings data is unavailable.
- **Custom Proxy Approach:** Using historical performance, asset class mappings, or fund fact sheets to approximate exposure.
- **Hybrid Approach:** Combining index-based approximation with known holdings to improve accuracy.
- **Manual Overrides:** Allowing data analysts to adjust proxies where necessary based on available information.

### **2.3 Data Sources and Integration**
The system must be able to integrate with:
- Market data providers for index compositions and fund exposures
- Internal databases containing fund holdings (where available)
- External fund reporting sources for fund-of-funds and third-party funds
- Manual input mechanisms for hedge funds with limited disclosure

## **3. Functional Requirements**
### **3.1 Data Processing and Calculation**
- The system must automatically decompose index futures into their weighted underlying securities.
- Proxy-based look-through must be configurable at the fund level.
- Weight calculations must adjust dynamically based on changing portfolio positions and market data.

### **3.2 User Interface and Reporting**
- Portfolio managers should be able to view look-through exposures at different levels (e.g., asset class, sector, region, individual security).
- The system should support drill-down functionality to show the underlying components of each investment vehicle.
- Reports should indicate whether exposures are based on direct look-through or proxy-based approximations.

### **3.3 Audit and Governance**
- The system must log adjustments to look-through settings and manual overrides.
- A governance framework should be implemented to review and validate proxy mappings periodically.

## **4. Non-Functional Requirements**
- **Performance:** Look-through calculations must be performed in near real-time for daily portfolio valuations.
- **Scalability:** The system must handle large portfolios with multiple layers of nested fund holdings.
- **Security:** Access controls should be in place to restrict sensitive fund holdings data.

## **5. Open Questions**
- How frequently will proxy mappings need to be updated?
- What level of transparency can we obtain for third-party hedge funds?
- Are there regulatory considerations for reporting proxy-based exposures?

## **6. Conclusion**
This look-through capability will enhance portfolio transparency, improve risk management, and ensure accurate exposure reporting. A combination of direct look-through and intelligent proxy mechanisms will enable a comprehensive view of the portfolio’s underlying securities.

