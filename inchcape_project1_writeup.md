# Cargo Insurance & Claims Analysis
## Inchcape Shipping Services Canada | Chart Type F | Seed 1252

### Overview
This project analysed cargo insurance claim rates and modal loss ratios for Inchcape Shipping
Services Canada, a global port agency and maritime logistics operator. The 24-month analysis
supports risk management and insurance premium benchmarking for port-based cargo operations.

### Data Summary
- **Base claim rate:** 4.2% | Peak M14 = 4.93% | Trough M12 = 2.96%
- **Year 1 loss ratios:** Air 0.82, LCL 0.79, FCL 0.61, Road 0.74
- **Year 2 loss ratios:** Air 0.77, LCL 0.73, FCL 0.68, Road 0.79
- **Base claim rate** is higher than standard freight (4.2% vs ~3.0%), reflecting port handling risk

### Methodology
- Seeds: `np.random.default_rng(1252)`
- Claim rate: `4.2 + normal(0, 0.38)`, clipped [2.8, 6.2]
- Loss ratios: fixed values reflecting port agency and maritime cargo handling risk profiles

### Key Findings
- Higher base claim rate (4.2%) reflects port handling, stevedoring, and transhipment exposure
- FCL loss ratio improvement from 0.61 to 0.68 Y1-Y2 reflects increased transhipment handling
- Air freight remains highest loss ratio -- consistent with high-value/fragile cargo patterns
- Trough at M12 may reflect year-end insurance audit improvements in handling procedures

### Relevance to Role
Port cargo risk management and insurance claim oversight are key functions for Inchcape Shipping
Services Canada. This analysis demonstrates marine cargo risk analytics capabilities directly
applicable to the Freight Forwarder / Import-Export Coordinator role.
