# **Capstone Project: From Pipeline to Settlement — A Cross-Asset Futures Lab**

## **🎯 The Mission**

Build a clean, reproducible analysis notebook using the `financial_quant` package (`MASSIVEReader`) that connects **data pipeline management** with **futures market mechanics** across three benchmark contracts:

1. **Equity Index:** E-mini S\&P 500 (`ESZ6`, December 2026\)  
2. **Short-Term Interest Rates:** 3-Month SOFR (`SR3U6`, September 2026\)  
3. **Fixed Income:** 10-Year Treasury Note (`ZNZ6`,December 2026\)

:::{admonition} 📚 Learning Objectives
:class: tip

By the end of this challenge, you will be able to:

 * **Initialize `financial_quant` (`fq`) and `MASSIVEReader`:** cleanly while leveraging local caching, 50,000-row pagination/resumption, isolated frequency caches, and `clear_cache()` guardrails.
 * **Compute daily and cumulative Mark-to-Market (MtM):** margin flows for `ESZ6` and distinguish futures return relative to notional exposure vs. posted margin and cash index return.
 * **Model the 91-day SOFR reference quarter:** clock, plot volume against realized progress, reconcile futures P&L with cash interest to verify hedging rate lock-in, and explain variance decay.
 * **Calculate daily and cumulative MtM:** flows for `ZNZ6` and analyze physical delivery vs. cash settlement, including the deliverable basket, Conversion Factor, and Cheapest-to-Deliver (CTD) optionality.
 * **Synthesize contract specifications and economic mechanics:** across `ES`, `SR3`, and `ZN` 
---


## **Part 1: Data Pipeline & Cache Discipline**

### **Steps**

1. **Environment & Vault Setup:** Run the remote setup script from GitHub to load `financial_quant` (`fq`) and instantiate `massive_data = fq.MASSIVEReader()` without pasting API keys directly into code.  
2. **Multi-Frequency Isolation:** Fetch intraday minute bars for `ESZ6` using `timespan='minute'` with both `multiplier=1` and `multiplier=5` over a multi-month range, re-running as needed to observe resumption past the 50,000-row per-request limit.  
3. **Cache Hygiene:** Run `massive_data.clear_cache('ESZ6')` to inspect the cached files for `ESZ6`, practice safe cancellation

---
>#### Setup & API Key Callout

> * **What the Setup Snippet Does**: `urllib.request.urlopen(updater_url).read().decode('utf-8')` downloads `fq_updater.py` from GitHub as plain text, and `exec(...)` executes that code in your current notebook session so `import_financial_quant()`is defined and f`inancial_quant` dependencies stay aligned across environments. Only run remote `exec(...)` code from sources you trust.

> * **Saving Your API Key Safely:** Never paste your 32-character MASSIVE API key directly into code cells. Follow the prompt when initializing `fq.MASSIVEReader()`—using Colab's Secrets (🔑) sidebar on Google Colab or the secure prompt locally—so your key is vaulted safely rather than exposed in notebook code.

> * **Architectural Parallel `(FredReader)`** Keep your coding and calculations focused on `MASSIVEReader` for this capstone, but note that `FredReader` shares the same `fq` initialization, local caching, vaulted key handling, and `clear_cache()` design pattern.
---
>#### Hints

>*  **API Keys & Caching:** Run the `fq_updater.py` setup cell once per session before instantiating `MASSIVEReader()`, and follow the vault/secrets prompt when setting up your API key.

>* **agination Past 50,000 Rows:** If a pull pauses or finishes in chunks, simply re-run the exact same `get_futures_data(...)` call. `MASSIVEReader` uses its local cache to pick up where it left off rather than starting from scratch.

> * **Safe Cache Inspection:** When `massive_data.clear_cache('ESZ6')` opens its interactive prompt, cancelling (e.g., entering 0 or declining deletion) lets you inspect the matching files without accidentally deleting data needed later in the project.

---

---
## **Part 2: Mark-to-Market, Margin, and. Notional Return (`ESZ6`)**

### **Steps**
1. **Daily & Cumulative MtM:** Fetch daily (`timespan='day'`) data for `ESZ6` from `2026-09-16` to `2026-12-01`. Compute daily changes in `settlement_price`, multiply by the `$50` contract multiplier to get daily margin flows, and sum to find cumulative dollar P\&L.  
2. **Return Decomposition:** Compare cumulative margin gain against the initial contract notional value (`settlement_price * 50`) and against posting initial margin.  
3. **Analytical Question:** Explain why a margin-funded futures position earns a different return profile than buying the cash S\&P 500 index outright—specifically addressing cash interest on uninvested funds versus the risk premium tied to price movements.
---
>### **Hints**

> * **Daily Changes & Missing First Row:** Calling `.diff()` on `df_dec_2026['settlement_price']` creates a `NaN` in the first row because there is no prior day in the slice. Pandas `.sum()` ignores `NaN` values by default.  
> * **Notional vs. Margin:** Check the first settlement price in your window  when comparing dollar gain to initial contract size. Keep margin interest separate from price-change margin P\&L as noted in the notebook.  
>* **Cash vs. Futures Intuition:** Think about where your cash sits in each trade.
---
---
## Part 3: SOFR Fixing Clock, Variance Decay & Hedging Math (SR3U6)
### Steps
1. **Realized Fraction & Activity:** Fetch daily data for `SR3U6` from `2026-09-16` to `2026-12-01`. Compute the fraction of the 91-day reference quarter realized from `2026-09-16` onward, and plot daily `volume` against `realized_percent` using `fq.one_y_axis(...)`.  
2. **Margin & Effective Rate Reconciliation:** Compute daily and cumulative margin changes (`multiplier = $2,500`) across the window. Using the `SOFR Index` ratio identity across $[T\_1, T\_2]$, convert the final settlement price into the implied rate (`100 - settlement_price`), compute 91-day interest on `$1,000,000` (`rate * (91 / 360)`), add futures margin P&L, and annualize back (`* (360 / 91)`).  
3. **Analytical Question:** Explain how splitting the `SOFR Index` ratio at date $t$ into a realized (`fact`) component and a remaining (`stochastic`) component drives **variance decay** and changes trader incentives over time.

---
>### **Hints**
> * **Date Math & `np.where`:** Convert `reference_start` with `pd.to_datetime('2026-09-16')` so `(df_sofr_sep_2026.index - reference_start).days` gives integer days before applying `np.where(df_sofr_sep_2026.index < reference_start, 0, days_elapsed 91)`.  
> * **Percentages vs. Decimals:** A rate like `3.6375%` equals `0.036375` in dollar interest calculations (`$1,000,000 * 0.036375 * (91 / 360) = $9,194.79`). Adding `$81.25` in futures margin gain gives `$9,276.04`, which annualizes to `3.67%` (`(9276.04 / 1000000) * (360 / 91)`), matching the March 10 implied rate (`100 - 96.3300 = 3.67%`).  
> * **Connecting Math to Volume:** As $t \to T\_2$, the future ratio approaches `1`, meaning less of the final settlement rate remains uncertain. Link that shrinking uncertainty to why information traders have less room for surprise gains and hedgers have less remaining quarter risk to manage.
---
---
## **Part 4: Physical Delivery & Embedded Options (`ZNM6`)**

### **Steps**

1. **MtM Ledger:** Fetch daily data for `ZNZ6` from `2026-09-10` to `2026-12-01`. Compute daily settlement changes, daily margin changes (`multiplier = $1,000`), and total cumulative margin P&L.  
2. **Analytical Question:** Contrast cash settlement (`ESZ6`, `SR3U6`) with physical delivery (`ZNZ6`). Explain how the **deliverable basket**, **Conversion Factor** (6% yield standard), **Cheapest-to-Deliver (CTD)** quality option, and delivery timing option affect the short seller's choices and the long buyer's expected return relative to holding a cash 10-year Treasury note.
---
>### **Hints**
> * **Check the Multiplier:** `ZNZ6` uses a `$1,000` contract multiplier (`$15.625` per `1/64` point tick), not `$50` or `$2,500.  
> * **Avoid Oversimplifying:** Rather than claiming futures always lose more than a cash Treasury bond, explain *why* the outcome is nuanced: the short can deliver eligible notes with 6.5 to 10 years remaining maturity (from the first day of the delivery month) and chooses both *which* bond (CTD, adjusted via Conversion Factors) and *when* within the delivery month to deliver.
---
---
## Part 5: Cross-Contract Synthesis & Deliverable##
### Steps

**Create a summary table comparing ES, SR3, and ZN across:**

* **Underlying asset and settlement type**
* **Contract multiplier and tick size/value**
* **Primary risk or pricing driver** (equity price/margin, compounded SOFR & variance decay, or CTD/delivery optionality)

Prepare a concise 1-page research memo synthesizing your findings.
---
