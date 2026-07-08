# IFRS 17 Insurance Liability Modelling

## Objective

This project implements a simplified IFRS 17 insurance contract measurement framework using Python. The objective is to demonstrate the calculation of key IFRS 17 components, including the Present Value of Future Cash Flows (PVFCF), Risk Adjustment (RA), Contractual Service Margin (CSM), and Liability for Remaining Coverage (LRC).

The project illustrates how actuarial modelling techniques can be applied to simulate insurance contract measurement under IFRS 17 while providing clear, reproducible calculations and visualisations.

---

# IFRS 17 Background

IFRS 17 establishes a globally consistent framework for measuring insurance contract liabilities. Rather than recognising profit immediately when premiums are received, insurers calculate fulfilment cash flows together with a Contractual Service Margin (CSM), representing unearned profit that is recognised gradually as insurance services are provided throughout the coverage period.

This project demonstrates a simplified implementation of these principles using a simulated insurance portfolio.

---

# Portfolio Overview

The simulated portfolio contains **1,000 insurance contracts**.

| Portfolio Metric | Value |
|------------------|-------:|
| Policies Analysed | 1,000 |
| Average Annual Premium | 1,204.83 |
| Average Expected Claims | 845.21 |
| Average PVFCF | 901.99 |
| Average Risk Adjustment | 45.10 |
| Average Contractual Service Margin | 257.75 |
| Average Liability for Remaining Coverage | 1,204.83 |

---

# Data Quality

The dataset was reviewed prior to modelling.

- No missing values were identified.
- No duplicate policy records were detected.
- Portfolio variables were validated before liability calculations.
- Simulated premium and claims data were internally consistent.

---

# Methodology

## Present Value of Future Cash Flows (PVFCF)

Expected future insurance cash flows were projected over the contractual coverage period and discounted using contract-specific discount rates.

The present value of future cash flows was calculated as:

**PVFCF = Σ CFₜ / (1 + r)ᵗ**

where future expected cash flows are discounted to their present value using the applicable discount rate.

The distribution of PVFCF demonstrates how contract duration and discounting influence insurance liabilities.

---

## Risk Adjustment

A simplified Risk Adjustment equal to **5% of discounted fulfilment cash flows** was applied throughout the portfolio.

The Risk Adjustment represents compensation for bearing uncertainty associated with future non-financial insurance risk and forms part of the total insurance liability under IFRS 17.

---

## Contractual Service Margin (CSM)

The Contractual Service Margin was calculated as:

**CSM = Premium − PVFCF − Risk Adjustment**

The CSM represents unearned profit that cannot be recognised immediately under IFRS 17.

Positive CSM values indicate profitable insurance contracts at initial recognition, while negative values would represent onerous contracts requiring immediate loss recognition.

The simulated portfolio exhibits predominantly positive CSM values, indicating that the portfolio is profitable at inception.

---

## Liability for Remaining Coverage (LRC)

The Liability for Remaining Coverage was calculated as:

**LRC = PVFCF + Risk Adjustment + CSM**

This represents the insurer's total obligation before insurance services have been provided.

---

# Results

The IFRS 17 measurement framework produced the following observations:

- Average discounted fulfilment cash flows represented approximately **£901.99** per policy.
- The average Risk Adjustment increased liabilities by **£45.10** per policy.
- The average Contractual Service Margin of **£257.75** indicates that the simulated portfolio is expected to generate future profits.
- The resulting average Liability for Remaining Coverage equals the average premium of **£1,204.83**, demonstrating internal consistency within the measurement framework.

The generated visualisations illustrate the distribution of premiums, discounted liabilities, Contractual Service Margins, and Liability for Remaining Coverage across the simulated portfolio.

---

# Validation

Several validation procedures were performed to verify the calculations.

The following reconciliation was confirmed:

**Premium ≈ LRC**

Statistical comparison showed only negligible numerical differences attributable to floating-point precision (approximately 10⁻¹³), confirming that the simplified IFRS 17 measurement framework is internally consistent.

---

# CSM Roll-forward Analysis

A simplified five-year Contractual Service Margin roll-forward was constructed to demonstrate profit emergence over the contractual coverage period.

The roll-forward illustrates one of the fundamental principles of IFRS 17:

- Profit is not recognised immediately when premiums are received.
- Unearned profit (CSM) is released progressively as insurance services are delivered.

The exported roll-forward table provides a simplified illustration of CSM release across future reporting periods.

---

# Business Interpretation

The model demonstrates several important IFRS 17 concepts:

- Discounting materially affects insurance liability measurement.
- Risk Adjustment increases liabilities to reflect uncertainty in future cash flows.
- Positive Contractual Service Margins indicate a profitable portfolio at initial recognition.
- Liability reconciliation confirms the internal consistency of the measurement framework.
- CSM roll-forward demonstrates the gradual emergence of insurance profit over time.

These principles closely reflect the core measurement concepts applied by insurers reporting under IFRS 17.

---

# Conclusion

This project demonstrates the practical implementation of a simplified IFRS 17 liability measurement framework using Python.

The model successfully calculates discounted fulfilment cash flows, Risk Adjustments, Contractual Service Margins, and Liabilities for Remaining Coverage while illustrating how profit emerges through the systematic release of CSM.

The project combines actuarial modelling techniques with financial reporting concepts and provides a reproducible framework for understanding IFRS 17 insurance contract measurement.

---

# Future Enhancements

Potential extensions include:

- Full General Measurement Model (GMM) implementation
- Stochastic economic scenario modelling
- Cost-of-Capital Risk Adjustment methodology
- Reinsurance contract measurement
- Solvency II liability comparison
- Multi-period cash flow projections
- Economic scenario generators
- Experience analysis using real insurance portfolios

