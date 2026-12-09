# Cobot ROI decision model

A five-year Excel model for a UR20-based palletizing cell in a hypothetical Swedish manufacturing company. It tests how shifts, labor cost, uptime and installed cost affect the investment decision.

**Version 0.2 | August 2026 | SEK**

[Download the workbook](Cobot_ROI_Model_v0.2.xlsx) · [Executive summary](Cobot_ROI_Executive_Summary.md) · [Model guide](docs/model-guide.md) · [Interactive website](https://mrling05.github.io/cobot-roi-decision-model/)

![Base-case dashboard with investment returns and technical checks](assets/executive_dashboard.png)

## Results

| Base case | Result |
|---|---:|
| Installed investment | SEK 1,732,500 |
| NPV at 8% | SEK 1,453,055 |
| IRR | 35.2% |
| Payback | 2.28 years |
| Five-year ROI | 131.8% |
| Payload / throughput headroom | 3 kg / 13.6% |

**Recommendation: run a pilot before committing capital.** The base case passes the model's investment thresholds, but installed cost, sustained throughput, uptime and labor savings still need to be verified with supplier quotes and site measurements.

## What changes the decision?

The workbook compares downside, base and upside cases and includes a sensitivity matrix for shifts and loaded labor cost.

| Scenario | NPV | Model decision |
|---|---:|---|
| Downside | −SEK 2,037,144 | Retain manual palletizing |
| Base case | SEK 1,453,055 | Invest now |
| Upside | SEK 7,332,078 | Invest now |

Utilization makes a substantial difference. At one shift and SEK 450 per labor hour, NPV falls to −SEK 165,642. The scenarios vary several assumptions together and should be read as a range of possible conditions.

## Use the workbook

1. Download and open the workbook in Excel.
2. Select `Downside`, `Base Case` or `Upside` in `01_Assumptions!B3`.
3. Edit the blue input cells, then review `02_Cash_Flow`, `04_Sensitivity` and `05_Dashboard`.
4. Check `07_QA` after changing inputs. The 13 internal checks test consistency; supplier and site assumptions need separate validation.

Yellow inputs identify items that need a quote, time study or owner confirmation.

## Files and documentation

| File | Contents |
|---|---|
| [Excel workbook](Cobot_ROI_Model_v0.2.xlsx) | Assumptions, cash flows, scenarios, sensitivity, dashboard and checks |
| [Executive summary](Cobot_ROI_Executive_Summary.md) | Investment case and recommended next steps |
| [Model guide](docs/model-guide.md) | Calculation method, assumptions, technical screening and limitations |
| [Assumptions](data/assumptions.csv) | Scenario inputs, units and rationale |
| [Sources](data/sources.csv) | Source register and validation notes |
| [Figures](assets/) | Dashboard, scenario comparison and sensitivity matrix |

The case is hypothetical. Equipment and integration costs are scenario assumptions, and the outputs do not represent measured savings from an installed cell. Public source references are dated August 2026.

Robin Ling | [LinkedIn](https://www.linkedin.com/in/robin-ling-07bb94304/)
