
# IFRS 17 Insurance Liability Modelling

A Python implementation of a simplified **IFRS 17 insurance liability measurement framework** demonstrating the actuarial principles behind insurance contract valuation, including Present Value of Future Cash Flows (PVFCF), Risk Adjustment (RA), Contractual Service Margin (CSM), Liability for Remaining Coverage (LRC), and CSM roll-forward analysis.

---

## Key Features

- Implementation of a simplified IFRS 17 liability measurement framework
- Present Value of Future Cash Flows (PVFCF) calculation
- Risk Adjustment estimation
- Contractual Service Margin (CSM) modelling
- Liability for Remaining Coverage (LRC) calculation
- CSM release and Insurance Revenue recognition
- IFRS 17 liability roll-forward analysis
- Professional actuarial reporting and visualisations

---

## Project Overview

IFRS 17 introduces a globally consistent accounting framework for insurance contracts, requiring insurers to measure liabilities using fulfilment cash flows together with a Contractual Service Margin that represents unearned profit.

This project demonstrates a simplified implementation of these concepts using Python and simulated insurance contract data.

The model estimates:

- Present Value of Future Cash Flows (PVFCF)
- Risk Adjustment (RA)
- Contractual Service Margin (CSM)
- Liability for Remaining Coverage (LRC)
- Insurance Revenue Recognition
- CSM Roll-forward Analysis

---

## Business Problem

Insurance companies reporting under IFRS 17 must estimate insurance contract liabilities using discounted fulfilment cash flows while ensuring that profits are recognised over the period in which insurance services are provided.

This project demonstrates how actuarial modelling techniques can be used to calculate insurance liabilities, defer profit recognition through the Contractual Service Margin (CSM), and produce a simplified IFRS 17 reporting framework.

---

## Portfolio Overview

The following portfolio statistics summarise the simulated insurance portfolio used throughout the liability measurement process.

| Metric | Value |
|--------|-------:|
| Policies Analysed | 1,000 |
| Average Annual Premium | 1,204.83 |
| Average Expected Claims | 845.21 |
| Average PVFCF | 901.99 |
| Average Risk Adjustment | 45.10 |
| Average Contractual Service Margin | 257.75 |
| Average Liability for Remaining Coverage | 1,204.83 |

---

## Methodology

The project follows the core IFRS 17 measurement framework.

### 1. Present Value of Future Cash Flows (PVFCF)

Future expected insurance cash flows were projected over the contractual coverage period and discounted using contract-specific discount rates.

### 2. Risk Adjustment

A simplified Risk Adjustment equal to **5% of discounted fulfilment cash flows** was applied to reflect uncertainty in future insurance obligations.

### 3. Contractual Service Margin (CSM)

The Contractual Service Margin was calculated as:

> **CSM = Premium − PVFCF − Risk Adjustment**

Positive CSM values represent unearned profit that will be recognised gradually throughout the coverage period.

### 4. Liability for Remaining Coverage (LRC)

The Liability for Remaining Coverage was calculated as:

> **LRC = PVFCF + Risk Adjustment + CSM**

### 5. CSM Roll-forward

A simplified roll-forward demonstrates the gradual release of Contractual Service Margin into insurance revenue as services are provided.

---

## Key Results

The IFRS 17 framework produced a financially consistent insurance liability measurement for the simulated portfolio.

The analysis demonstrates that:

- Discounting materially reduces the present value of expected future insurance cash flows.
- Risk Adjustment increases liabilities by introducing an explicit allowance for non-financial uncertainty.
- The portfolio exhibits predominantly positive Contractual Service Margins, indicating profitable contracts at initial recognition.
- Liability reconciliation confirms that the Liability for Remaining Coverage is internally consistent with premium calculations.
- The CSM roll-forward illustrates the gradual emergence of insurance profit throughout the coverage period, reflecting one of the core principles of IFRS 17.

---

## Repository Structure

```text
Actuarial-IFRS17-Modelling/

├── data/
├── notebooks/
│   └── ifrs17_analysis.ipynb
├── reports/
│   ├── ifrs17_report.md
│   └── ifrs17_rollforward.csv
├── visualizations/
├── README.md
```

---

## Visualisations

The project includes:

- Premium Distribution
- Present Value of Future Cash Flows Distribution
- Risk Adjustment Distribution
- Contractual Service Margin Distribution
- Insurance Revenue Distribution
- IFRS 17 Roll-forward Chart

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

---

## Skills Demonstrated

- Actuarial Modelling
- IFRS 17 Measurement
- Insurance Liability Valuation
- Discounted Cash Flow Modelling
- Risk Adjustment Estimation
- Contractual Service Margin Analysis
- Financial Reporting
- Data Visualisation
- Python Programming

---

## Repository Highlights

This project demonstrates practical actuarial applications of:

- Insurance liability valuation
- Financial reporting under IFRS 17
- Discounted cash flow modelling
- Risk adjustment estimation
- Contractual Service Margin calculations
- Python-based actuarial automation

---

## Future Enhancements

Potential extensions include:

- Full General Measurement Model (GMM)
- Cost-of-Capital Risk Adjustment
- Stochastic Economic Scenario Modelling
- Reinsurance Contract Measurement
- Solvency II Comparison
- Multi-period Cash Flow Projections
- Experience Analysis using Real Insurance Data

---

## Author

Developed as part of a professional actuarial portfolio demonstrating practical applications of insurance liability modelling, financial reporting, and actuarial data science using Python.

The repository is intended to showcase technical actuarial skills for graduate actuarial and actuarial data science opportunities.