# **Capstone Project: From Pipeline to Settlement — A Cross-Asset Futures Lab**

## **🎯 The Mission**

Build a clean, reproducible analysis notebook using the `financial_quant` package (`MASSIVEReader`) that connects **data pipeline management** with **futures market mechanics** across three benchmark contracts:

1. **Equity Index:** E-mini S&P 500 (`ESZ6`, December 2026)  
2. **Short-Term Interest Rates:** 3-Month SOFR (`SR3U6`, September 2026)  
3. **Fixed Income:** 10-Year Treasury Note (`ZNZ6`,December 2026)

The starting and ending dates are November 1 and Deceember 15 2026.

:::{admonition} 📚 Learning Objectives
:class: tip

By the end of this challenge, you will be able to:

 * **Initialize `financial_quant` (`fq`) and `MASSIVEReader`** cleanly while leveraging local caching, 50,000-row pagination/resumption, isolated frequency caches, and `clear_cache()` guardrails.
 * **Compute daily and cumulative Mark-to-Market (MtM)** margin flows for `ESZ6` and distinguish futures return relative to notional exposure vs. posted margin and cash index return.
 * **Model the 91-day SOFR reference quarter** clock, plot volume against realized progress, reconcile futures P&L with cash interest to verify hedging rate lock-in, and explain variance decay.
 * **Calculate daily and cumulative MtM** flows for `ZNZ6` and analyze physical delivery vs. cash settlement, including the deliverable basket, Conversion Factor, and Cheapest-to-Deliver (CTD) optionality.
 * **Synthesize contract specifications and economic mechanics** across `ES`, `SR3`, and `ZN` 
---

### **🛠️ The Starting Point**

To complete this challenge, you will use the modules and helper functions introduced in this Chapter.


### **Steps**

#### **1. Imports and Instantiations**
- Import `financial_quant` as `fq`
- Instantiate your data readers:
  - `massive_data` using `fq.MASSIVEReader(calls_per_minute=5)`
---
:::{note} Setup & API Key Callout

**What the Setup Snippet Does**: `urllib.request.urlopen(updater_url).read().decode('utf-8')` downloads `fq_updater.py` from GitHub as plain text, and `exec(...)` executes that code in your current notebook session so `import_financial_quant()` is defined and `financial_quant` dependencies stay aligned across environments. Only run remote `exec(...)` code from sources you trust.

* **Saving Your API Key Safely:** Never paste your 32-character MASSIVE API key directly into code cells. Follow the prompt when initializing `fq.MASSIVEReader()`—using Colab's Secrets (🔑) sidebar on Google Colab or the secure prompt locally—so your key is vaulted safely rather than exposed in notebook code.

* **Architectural Parallel `(FredReader)`**: Keep your coding and calculations focused on `MASSIVEReader` for this capstone, but note that `FredReader` shares the same `fq` initialization, local caching, vaulted key handling, and `clear_cache()` design pattern.
:::

---
#### **2.  Mark-to-Market, Margin, and. Notional Return (`ESZ6`)**

- Daily & Cumulative MtM  
- Return Decomposition
- Explain why a margin-funded futures position earns a different return profile than buying the cash S&P 500 index outright.
---

---
#### **3. SOFR Fixing Clock, Variance Decay & Hedging Math (SR3U6)**
- Realized Fraction & Activity
- Margin & Effective Rate Reconciliation  
- Explain how splitting the `SOFR Index` ratio drives variance decay.

---

---
#### **4. Physical Delivery & Embedded Options (`ZNM6`)**


- MtM Ledger (daily margin changes and total cumulative margin P&L)  
- Contrast cash settlement (`ESZ6`, `SR3U6`) with physical delivery (`ZNZ6`). Focus on *deliverable basket*, *Conversion Factor* (6% yield standard), *Cheapest-to-Deliver (CTD)* quality option.
---

---
#### **5. Cross-Contract Synthesis & Deliverable: Create a summary table comparing ES, SR3, and ZN**

- Underlying asset and settlement type
- Contract multiplier and tick size/value
- Primary risk or pricing driver
- Prepare a concise 1-page research memo synthesizing your findings.
---

:::{dropdown} 🔑 Here Is A Solution (Click to Expand)

```{include} Chapter_One.md

:::
