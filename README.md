# Geebak (جيبك)

**Geebak** is a bilingual (**Arabic & English**) financial literacy web application and competition pitch deck built for the **Central Bank of Egypt (CBE) FinYology FinTech Competition**. It helps everyday Egyptian savers compare **7 saving and investment channels** side by side after inflation — and match the option that fits their goals, timeline, liquidity needs, and risk comfort.

> **Egyptian Chinese University (ECU)** · Group 1 · Level 4, Data Science · *Analysis of Time Series* · Supervised by **Prof. Mahmoud Eissa**

---

## FinYology Problems Addressed

- **Problem 8 (Beyond Gold & Land):** Many people default to saving in gold or real estate because they lack accessible knowledge of regulated alternatives. Geebak places gold and real estate side by side with bank certificates, Treasury bills, mutual funds, Egyptian equities, and USD savings on the same EGP amount and horizon.
- **Problem 10 (Maximizing Retail ROI & Institutional Education):** Retail investors often look at headline rates without inflation or drawdown context. Geebak evaluates real, inflation-adjusted returns alongside risk and provides financial institutions with a neutral, embeddable pre-investment literacy layer.

---

## What `Geebak.html` Does

- **Instant Arabic ↔ English Toggle:** Header language switch flips the entire UI between Arabic (`dir="rtl"`) and English (`dir="ltr"`), including numbers, EGP labels, SVG charts, quiz questions, badges, micro-lessons, and clipboard summaries. Supports URL hash presets (`#lang=en`, `#lang=ar`) and saves preferences locally.
- **5-Step Guided Journey:**
  1. **Set Your Goal (`حدد هدفك`):** Enter starting EGP amount, 1–10 year horizon, target EGP, and an optional Sharia filter; immediately calculates the annual growth rate required vs. historical inflation.
  2. **Compare (`قارن`):** Interactive SVG growth chart against inflation and target lines, 3 inflation-adjusted KPI cards, a full 7-channel return & risk table, and a contextual inflation lesson.
  3. **Investor Profile Quiz (`شخصيتك`):** 5 plain-language questions assessing goal, horizon, reaction to a 20% drawdown, emergency liquidity need, and experience — classifying users as **Conservative (`متحفظ`)**, **Balanced (`متوازن`)**, or **Growth (`جريء`)**.
  4. **Ranked Match (`الترشيح`):** Ranks eligible options (`0–100%`) using weighted suitability scoring (`40% Risk Fit + 20% Liquidity + 15% Horizon + 15% Real Return + 10% Experience`), highlighting the top match, runner-up, honest trade-offs, and 3 practical next steps.
  5. **1-Minute Lesson (`الدرس`):** Delivers a tailored micro-lesson on the matched asset class plus a full journey recap and copyable summary.
- **Zero-Dependency & Privacy-First:** Single self-contained HTML file running 100% client-side with `localStorage` persistence — no backend tracking and no personal data leaves the user's device.

---

## Channels, Methodology & Data Sources (2015–2024)

### Formulas
- **Nominal Annual Return (CAGR):** `(Final Value / Starting Amount)^(1 / N) - 1`
- **Real Return (Fisher Equation):** `(1 + Nominal CAGR) / (1 + CPI Inflation) - 1`
- **Risk Metrics (10-Year Window, 2015–2024):** Standard deviation of annual returns (**Volatility**) and worst peak-to-trough drop (**Max Drawdown**).

### Data Transparency
Geebak explicitly distinguishes verified market time series (**Actual Data** / solid chart lines) from transparent assumption-based benchmarks (**Estimate** / dashed chart lines):

| Channel | Data Type | Source / Basis |
|---|---|---|
| **Gold (in EGP)** | Actual Data | Yahoo Finance (`GC=F` USD/oz × `EGP=X`) |
| **Bank Certificates / Deposits** | Actual Data | World Bank WDI (`FR.INR.DPST` Egypt deposit interest rate) |
| **Stocks (S&P Egypt Index)** | Actual Data | World Bank WDI (`CM.MKT.INDX.ZG` converted to EGP via `EGP=X`) |
| **US Dollar (Savings)** | Actual Data | Yahoo Finance (`EGP=X`) |
| **Egypt CPI Inflation** | Actual Data | World Bank WDI (`FP.CPI.TOTL.ZG`) |
| **Treasury Bills** | Estimate | Modeled as average deposit rate `+ 1%` |
| **Mutual Funds** | Estimate | Hypothetical `60%` Equities / `40%` Deposits balanced blend |
| **Real Estate** | Estimate | Modeled as annual CPI inflation `+ 3%` |

---

## Repository Structure

```text
.
├── Geebak.html   # Complete bilingual (Arabic/English) single-file web application
├── Geebak.pptx   # 9-slide FinYology presentation with verified market data & UI screenshots
├── vercel.json   # Vercel rewrite routing `/` to `/Geebak.html`
└── README.md     # Project documentation
```

---

## Running Locally & Deployment

### Local
No build tools or dependencies are required:
1. Clone or download this repository.
2. Open `Geebak.html` directly in any modern browser.
3. Use the top-right **English / العربية** toggle at any time (or open `Geebak.html#lang=en` / `Geebak.html#lang=ar`).

### Deployment (Vercel)
`vercel.json` is pre-configured to serve `Geebak.html` at the root route (`/`). Import the repository directly into Vercel for instant static hosting.

---

## Collaborators & Project Team

| Name | GitHub | Role / Track |
|---|---|---|
| **Kareem Alaa** | [@Kimobest](https://github.com/Kimobest) | Repository Owner · ECU Data Science (Group 1) |
| **Mostafa Ashraf** (`Sastafino`) | [@Mostafa-Ashraf-Elshahawy](https://github.com/Mostafa-Ashraf-Elshahawy) | Collaborator · ECU Data Science (Group 1) |
| **Youssef Abdellatef** | [@yousefgm1](https://github.com/yousefgm1) | Collaborator · ECU Data Science (Group 1) |
| **Abdelrahman Amin** | [@AbdelrahmanCoder](https://github.com/AbdalrahmanCoder) | Team Member · ECU Data Science (Group 1) |
| **Adham Nafady Ezzldin** | — | Team Member · ECU Data Science (Group 1) |

- **Academic Supervisor:** Prof. Mahmoud Eissa — *Analysis of Time Series*, Egyptian Chinese University (ECU)

---

## Disclaimer

Geebak is an **educational financial literacy tool**, not investment advice, a product solicitation, or a religious fatwa. Sharia labels reflect an educational team classification only; users should consult a qualified financial advisor or Sharia authority before making investment decisions. Historical returns do not guarantee future performance.
