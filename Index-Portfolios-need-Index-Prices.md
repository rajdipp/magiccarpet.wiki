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

