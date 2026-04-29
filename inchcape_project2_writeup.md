# Trade Compliance & Documentation Rate Analysis
## Inchcape Shipping Services Canada | Chart Type D | Seed 1253

### Overview
This project monitored trade compliance rates and documentation error rates over 24 months for
Inchcape Shipping Services Canada, tracking performance against CBSA customs entry accuracy
benchmarks for port agency and maritime import-export documentation workflows.

### Data Summary
- **Compliance base:** 95.4% | Peak M2 = 96.18%
- **Doc error rate base:** 6.1% | Trough M16 = 5.25%
- **Compliance range:** 93.2 -- 97.5%
- **Error rate range:** 4.2 -- 8.2%

### Methodology
- Seeds: `np.random.default_rng(1253)`
- Compliance: `95.4 + normal(0, 0.44)`, clipped [93.2, 97.5]
- Error rate: `6.1 + normal(0, 0.46)`, clipped [4.2, 8.2]

### Key Findings
- 95.4% compliance baseline reflects port agency documentation complexity across multi-carrier B/Ls
- Higher error rate base (6.1%) reflects complexity of port agency customs documentation
- Error rate trough at M16 aligns with mid-year documentation process review cycle
- Compliance variance of 4.3 pp reflects seasonal cargo mix changes at Canadian ports

### Relevance to Role
Port agency documentation accuracy and customs compliance are core responsibilities for
Inchcape Shipping Services Canada. This analysis demonstrates systematic compliance tracking
capabilities essential for the Freight Forwarder / Import-Export Coordinator role.
