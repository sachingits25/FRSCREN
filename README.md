# FRSCREN — Forensic Red-Flag Screener for Indian Companies

> **One line:** A tool that scans the financial statements of Indian listed companies and flags accounting warning signs (possible earnings manipulation, aggressive revenue recognition, weak cash conversion), then checks those flags by reading the actual annual reports.

This README is two things:
1. **A step-by-step build guide** (Parts 1–7). Follow it in order.
2. **A recruiter and interview guide** (Part 8). This is how you talk about the project.

Tick the boxes `[ ]` → `[x]` as you go. Your commit history on GitHub will then show the work happening over weeks, which is proof it's yours.

---

## Table of contents
- [Part 0 — Why this project (read once)](#part-0--why-this-project-read-once)
- [Part 1 — Choose your sector and companies](#part-1--choose-your-sector-and-companies)
- [Part 2 — Collect the data](#part-2--collect-the-data)
- [Part 3 — Build the scores in Excel first](#part-3--build-the-scores-in-excel-first)
- [Part 4 — Move it into Python](#part-4--move-it-into-python)
- [Part 5 — Test it on real failures (backtest)](#part-5--test-it-on-real-failures-backtest)
- [Part 6 — Check the top flags by hand (case studies)](#part-6--check-the-top-flags-by-hand-case-studies)
- [Part 7 — Package and publish](#part-7--package-and-publish)
- [Part 8 — How to talk about this to recruiters](#part-8--how-to-talk-about-this-to-recruiters)
- [Appendix — Formulas, glossary, checklist](#appendix)

---

## Part 0 — Why this project (read once)

Anyone can ask AI to build a stock tracker or a dashboard, so recruiters no longer care much about the app itself. They care about:

| What they look for | How FRSCREN shows it |
|---|---|
| Can you read financial statements? | The whole project is built on balance sheet, P&L and cash flow analysis |
| Do you have judgment? | You choose the sector and thresholds, and adjust a US model for Indian accounting |
| Can you check your own work? | You backtest on real failures and verify flags by reading annual reports |
| Can you communicate? | You write case studies and a clear README |
| Do you know your limits? | You state what the model *can't* do |

**Your edge:** you're a B.Com + CA student who can code. Most coders can't read an auditor's report, and most accounting students can't automate anything. This project uses both.

**Important framing, from day one:** FRSCREN **does not detect fraud**. It **flags companies whose numbers deserve a closer look**. Always say it this way, in interviews and anything you publish (see the legal note in Part 7).

---

## Part 1 — Choose your sector and companies
**Time: 1–2 days**

### 1.1 Pick ONE sector (not "all stocks")
Choose a **non-financial** sector. Good options:
- FMCG / food and beverages
- Pharma
- Auto components
- Textiles
- Mid-cap IT services
- Real estate / construction (lots of red flags, interesting to study)

> ⚠️ **Do NOT pick banks or NBFCs.** The Beneish M-Score (your main model) does not work for financial companies. They have no "cost of goods sold", and their "receivables" are loans, so the ratios become meaningless. *(This corrects my earlier suggestion of NBFCs; that was a mistake.)*

### 1.2 Have a reason for your choice
Write 3–4 sentences in a file called `DECISIONS.md` answering: **why this sector?** For example:
- "My family is in the textile trade, so I understand how credit sales and receivables work in this industry."
- "Pharma has heavy R&D capitalisation and export receivables, which are classic areas for aggressive accounting."

Recruiters will ask about this, and your personal reason is the best answer.

### 1.3 Pick 30–50 companies
- Use Screener.in → *Screens* → filter by industry, or the NSE sector indices.
- Mix large caps and small caps. Most red flags show up in small caps.
- Save the list as `companies.xlsx` with columns: `Name | NSE Symbol | BSE Code | Market Cap | Why included`.

**Checklist**
- [ ] Sector chosen (non-financial)
- [ ] `DECISIONS.md` created with "why this sector"
- [ ] `companies.xlsx` with 30–50 companies

---

## Part 2 — Collect the data
**Time: 3–5 days**

### 2.1 Where to get each piece of data

| Data | Best free source | Notes |
|---|---|---|
| P&L, Balance Sheet, Cash Flow (10 yrs) | **Screener.in** → company page → *Export to Excel* (free login) | Most reliable free source for Indian companies |
| Annual reports (PDF) | BSE / NSE company pages, or the company's investor relations page | Needed for auditor details, related parties, contingent liabilities |
| Promoter pledging | Shareholding pattern on BSE / NSE (quarterly) | Look at "shares pledged or encumbered" |
| Auditor changes / resignations | Exchange announcements on BSE / NSE, plus the annual report | Search announcements for "auditor" |
| Share prices | `yfinance` (your existing app), symbol format `TCS.NS` | Fine for prices |

> ⚠️ **Don't rely on yfinance for fundamentals.** For Indian stocks it usually has only ~4 years, with gaps and odd line items. Use Screener exports instead, and **mention this in your README**. Saying it shows you checked your data.

### 2.2 Which line items you need (per company, per year, at least 5 years)
From the financial statements:
- Revenue (sales)
- Cost of goods sold (materials consumed + purchases ± change in inventory)
- Selling, general and administrative expenses (SG&A; in Indian P&Ls usually "other expenses" + employee cost; write down what you chose in `DECISIONS.md`)
- Depreciation
- Net profit (from continuing operations)
- Cash flow from operations (CFO)
- Trade receivables
- Current assets
- Net PPE (property, plant and equipment, called "net block" on Screener)
- Investments (securities)
- Total assets
- Current liabilities
- Long-term borrowings

From the annual reports and exchange filings (manual, for the shortlisted companies):
- Auditor name, and any change of auditor
- Auditor's opinion: clean / qualified / emphasis of matter
- Related-party transactions (total value)
- Contingent liabilities
- Promoter pledge %

### 2.3 Organise the files
```
FRSCREN/
├── README.md              ← this file
├── DECISIONS.md           ← every judgment call you make, with reasons
├── companies.xlsx         ← your company list
├── data/
│   ├── raw/               ← Screener exports, untouched
│   └── clean/             ← your cleaned, standardised data
├── excel/
│   └── mscore_manual.xlsx ← Part 3: hand-built model
├── src/                   ← Part 4: Python code
├── backtest/              ← Part 5: results on failed companies
└── case_studies/          ← Part 6: your written analysis
```

**Rule:** never edit files in `data/raw/`. Always clean into `data/clean/`. That way you can always redo your steps.

**Checklist**
- [ ] Folder structure created
- [ ] Screener exports downloaded for all companies into `data/raw/`
- [ ] Line-item mapping (e.g. what counts as SG&A) written in `DECISIONS.md`

---

## Part 3 — Build the scores in Excel first
**Time: 3–4 days. Don't skip this.**

Why Excel first?
1. You'll **really understand** every ratio. Interviewers will ask, and this is where people who just used AI get caught out.
2. Your Excel numbers become the **answer key** for checking your Python code later.

### 3.1 Beneish M-Score (main model)
Developed by Prof. Messod Beneish (1999) to spot companies likely to be manipulating earnings. It uses 8 ratios, each comparing **this year (t)** with **last year (t-1)**:

| Ratio | Formula | What a high value suggests |
|---|---|---|
| **DSRI** Days Sales in Receivables Index | (Receivables_t / Sales_t) ÷ (Receivables_t-1 / Sales_t-1) | Receivables growing faster than sales → revenue may be booked too early |
| **GMI** Gross Margin Index | Gross margin_t-1 ÷ Gross margin_t, where GM = (Sales − COGS) / Sales | Margins getting worse → pressure to manipulate |
| **AQI** Asset Quality Index | [1 − (CA + Net PPE + Securities) / TA]_t ÷ [same]_t-1 | More "soft" assets → costs may be capitalised instead of expensed |
| **SGI** Sales Growth Index | Sales_t ÷ Sales_t-1 | Fast growth creates pressure to keep it going |
| **DEPI** Depreciation Index | Dep rate_t-1 ÷ Dep rate_t, where Dep rate = Dep / (Dep + Net PPE) | Slower depreciation → profits may be inflated |
| **SGAI** SG&A Index | (SG&A_t / Sales_t) ÷ (SG&A_t-1 / Sales_t-1) | Falling efficiency |
| **LVGI** Leverage Index | [(CL + LT Debt) / TA]_t ÷ [same]_t-1 | More debt → pressure from loan conditions (covenants) |
| **TATA** Total Accruals to Total Assets | (Net profit − CFO) / TA, for year t | **Profit not backed by cash.** Usually the most important one |

**The formula:**
```
M = −4.84 + 0.920·DSRI + 0.528·GMI + 0.404·AQI + 0.892·SGI
        + 0.115·DEPI − 0.172·SGAI + 4.679·TATA − 0.327·LVGI
```
**Reading it:** M > **−1.78** → likely manipulator (Beneish's original cut-off). Some practitioners use −2.22 to be more cautious. **Pick one, and write why in `DECISIONS.md`.**

### 3.2 Add Indian red-flag checks (this is your CA edge)
The M-Score only uses numbers. Add these checks from Indian filings, each scored 0 (fine) or 1 (red flag):

| # | Check | Red flag if… (choose your own threshold and justify it) |
|---|---|---|
| 1 | **Cash conversion** | 3-year total CFO < 3-year total net profit × 0.7 |
| 2 | **Receivable days trend** | Debtor days up 3 years in a row |
| 3 | **Auditor change** | Auditor resigned or changed mid-term in the last 3 years |
| 4 | **Audit opinion** | Qualified opinion or emphasis of matter |
| 5 | **Related-party transactions** | RPT > 10% of revenue |
| 6 | **Contingent liabilities** | > 25% of net worth |
| 7 | **Promoter pledging** | > 20% of promoter holding pledged |
| 8 | **Other income dependence** | Other income > 25% of PBT |
| 9 | **Capital work-in-progress** | CWIP high and not falling for 3+ years |

**Final output per company:** M-Score + Red-flag count (0–9) → combined **Risk tier: Low / Watch / High**. You decide the tier rules and write them in `DECISIONS.md`.

### 3.3 Do it for 3 companies by hand
- Build `excel/mscore_manual.xlsx`: one sheet per company, with every ratio visible as a formula, not pasted values.
- Pick 3 companies: 1 you expect to be clean, 1 you suspect, 1 random.

**Checklist**
- [ ] M-Score calculated by hand for 3 companies
- [ ] Red-flag checks done for the same 3
- [ ] Thresholds and tier rules written in `DECISIONS.md`
- [ ] **You can explain every ratio without notes** (test yourself!)

---

## Part 4 — Move it into Python
**Time: 4–5 days**

Now automate what you already understand. Use AI to help with code, that's normal. But you should be able to explain every line.

### 4.1 Libraries
```
pip install pandas openpyxl matplotlib
```

### 4.2 Steps
1. **Load** — a script `src/load_data.py` that reads every Screener export in `data/raw/` and builds one clean table: `company | year | revenue | cogs | ...` → saved to `data/clean/financials.csv`.
2. **Calculate** — `src/mscore.py` with one function per ratio. Example shape:
   ```python
   def dsri(rec_t, sales_t, rec_prev, sales_prev):
       """Days Sales in Receivables Index: are receivables growing faster than sales?"""
       return (rec_t / sales_t) / (rec_prev / sales_prev)

   def m_score(dsri, gmi, aqi, sgi, depi, sgai, tata, lvgi):
       return (-4.84 + 0.920*dsri + 0.528*gmi + 0.404*aqi + 0.892*sgi
               + 0.115*depi - 0.172*sgai + 4.679*tata - 0.327*lvgi)
   ```
3. **Red flags** — `src/red_flags.py` reads the manual data (auditor, RPT, pledges) from an Excel sheet you fill in by hand.
4. **Combine** — `src/screen.py` outputs `results.xlsx`: company, year, M-Score, each ratio, red-flag count, risk tier.
5. **Check your work** — your Python results for the 3 Part 3 companies **must match your Excel numbers**. If they don't, find out why and note it in `DECISIONS.md`. ("Found a bug: I was using total debt instead of long-term debt for LVGI.") Notes like this are great interview material.
6. **Connect to your app** — add a "Risk Screener" page or tab to your yfinance app showing the results table plus a chart of M-Score over time for each company.

### 4.3 Handle messy data (and write it down)
- Missing years → skip that year, don't guess numbers.
- Division by zero (e.g. zero receivables) → mark as "N/A", don't crash.
- Mergers or demergers → numbers jump; note them.

**Checklist**
- [ ] `financials.csv` built for all companies
- [ ] Python M-Score matches Excel for 3 test companies
- [ ] `results.xlsx` generated
- [ ] Screener page added to the app
- [ ] Data problems noted in `DECISIONS.md`

---

## Part 5 — Test it on real failures (backtest)
**Time: 3–4 days. This is what makes the project convincing.**

**Question:** *If this screener had existed back then, would it have flagged known problem companies **before** their problems became public?*

### 5.1 Pick 4–6 known Indian cases
Choose **non-financial** companies with widely reported accounting problems, auditor resignations or collapses. Cases to research (check the facts and dates yourself from news and exchange filings before using them):
- Satyam Computer Services (2009, India's best-known accounting fraud; old data, but a classic)
- Ricoh India
- Manpasand Beverages
- Kwality Ltd
- Cox & Kings

For each, find **the year the problem became public** (call it Year 0).

### 5.2 Run the screener on Years −3, −2, −1
- Get their old financials (Screener sometimes has delisted companies; otherwise use old annual reports from BSE).
- Calculate the M-Score and red flags for the 3 years **before** Year 0.

### 5.3 Also test "clean" companies
Run 4–6 well-regarded companies through it too. If it flags everything, it's useless. This is called checking for **false positives**.

### 5.4 Record results honestly
`backtest/results.md`:

| Company | Year 0 | M-Score Y−2 | M-Score Y−1 | Red flags Y−1 | Flagged in time? |
|---|---|---|---|---|---|
| Example Ltd | 2019 | −1.45 | −1.20 | 5 | ✅ Yes |
| ... | | | | | ❌ No, because… |

**Misses are fine, as long as you explain them.** "The M-Score missed Company X because the fraud was cash being moved out to promoters, which doesn't show up in accrual ratios. My red-flag check for related-party transactions did catch it." That sentence alone shows more understanding than most candidates have.

**Checklist**
- [ ] 4–6 failure cases tested
- [ ] 4–6 clean companies tested
- [ ] `backtest/results.md` written, with misses explained

---

## Part 6 — Check the top flags by hand (case studies)
**Time: 4–5 days. This is the part that is most clearly your own work.**

### 6.1 Choose 2–3 companies
Pick the companies in your sector with the **highest risk tier** from Part 4.

### 6.2 Read their annual reports and check each flag
For each red flag, find the evidence in the annual report:
- **Auditor's report**: any qualification, emphasis of matter or key audit matter about revenue or receivables?
- **Notes to accounts**: receivables ageing (how much is > 6 months old?), related-party note, contingent liabilities note
- **Cash flow statement**: why is CFO weak? Working capital? Which line?
- **Management discussion and analysis (MD&A)**: does management explain the issue?

**Always note page numbers.**

### 6.3 Write each case study (1–2 pages) in `case_studies/`
Template:
```
# Case Study: [Company] — [one-line finding]

## 1. What the screener flagged
M-Score: __ (threshold −1.78). Red flags: __ of 9. Main drivers: __.

## 2. What the annual report shows
- Finding 1 (AR FY24, p. __): ...
- Finding 2 (AR FY24, p. __): ...

## 3. Is there an innocent explanation?
(e.g. the company is growing fast into new markets, so higher receivables
may be normal. Always look at the other side.)

## 4. My conclusion
Real concern / Partly explained / False alarm — and why.

## 5. What I'd watch next
Next quarter's receivable days, auditor's report next year, etc.
```

> 💡 Section 3 ("Is there an innocent explanation?") is what separates analysis from just accusing companies. Recruiters at audit and advisory firms really value this kind of balanced judgment.

**Checklist**
- [ ] 2–3 case studies written with page references
- [ ] Each has an "innocent explanation" section

---

## Part 7 — Package and publish
**Time: 2–3 days**

### 7.1 GitHub
- Make a public repo called `FRSCREN`.
- Its README (a separate, shorter one for visitors) should cover: what it does → screenshot → method → backtest results → case study links → **limitations** → how to run it.
- **Commit as you go, from Part 1 onward**, not all at once at the end. A history spread over weeks is proof you did the work.

### 7.2 Limitations section (always include this)
- The M-Score was built on US companies before Ind AS existed
- Doesn't work for banks or NBFCs
- Data from free sources may have errors
- Flags **risk**, doesn't prove wrongdoing
- Small sample size in the backtest

### 7.3 LinkedIn post (one, well written)
Structure: hook → what you built → one surprising finding → what you learned → link.
> *"I tested whether a 25-year-old forensic accounting model could have spotted Indian corporate failures before they happened. It caught 4 of 6, and the 2 it missed taught me more…"*

### 7.4 ⚖️ Legal / tone caution
When publishing about **real, currently listed companies**:
- Say "**shows red flags that warrant closer scrutiny**", never "is committing fraud" or "is cooking the books".
- Stick to facts from public filings, with page references.
- For past, already-proven cases (in your backtest), you can describe what's publicly on record.
- If unsure, describe current companies anonymously in public posts ("a mid-cap pharma company") and keep the names in your private notes to discuss in interviews.

**Checklist**
- [ ] GitHub repo public with clean README and screenshots
- [ ] Limitations section written
- [ ] LinkedIn post published
- [ ] Wording checked for legal tone

---

## Part 8 — How to talk about this to recruiters

### 8.1 The 30-second pitch (memorise the structure, not the words)
> "I built FRSCREN, a forensic accounting screener for Indian [sector] companies. It combines the Beneish M-Score, which I adapted for Indian accounting, with nine red-flag checks I designed from my CA studies, like auditor resignations, related-party transactions and promoter pledging. I backtested it on known Indian accounting failures, and it flagged [X of Y] of them in the years before they became public. Then I read the annual reports of the top-flagged companies in my sector to check whether the flags were real."

### 8.2 The 2-minute version (STAR format)
- **Situation:** "Most stock screeners look at growth and valuation, not at the quality of the earnings themselves. As a CA student I wanted to see whether accounting red flags could be spotted early."
- **Task:** "Build a screener for [sector] that flags earnings-quality risk, and test whether it actually works."
- **Action:** "I built the M-Score by hand in Excel first so I understood every ratio, then automated it in Python across [N] companies. I added Indian-specific checks and backtested on [cases]. Then I verified the top flags by reading the annual reports."
- **Result:** "It caught [X of Y] failures early. My case study on [company] found [finding]. It also missed [case], because [reason], which taught me that accrual-based models can't catch [type of fraud]."

### 8.3 Resume bullets (fill in your numbers)
```
FRSCREN — Forensic Red-Flag Screener for Indian Equities | Python, pandas, Excel     [Month Year]
• Built a forensic accounting screener covering [N] NSE-listed [sector] companies over
  [Y] years, combining the Beneish M-Score with 9 India-specific red flags
  (auditor changes, related-party transactions, promoter pledging).
• Backtested on [K] known Indian accounting failures; flagged [X] of [K] at least
  one year before they became public, while flagging only [Z]% of a clean control group.
• Wrote [3] case studies by verifying flags against annual reports (auditor's report,
  notes to accounts, cash flow), finding [one-line key finding].
```

### 8.4 Questions you WILL be asked, and how to answer

| Question | What a good answer covers |
|---|---|
| "Walk me through the M-Score." | Name the 8 ratios and explain TATA and DSRI in detail, since they matter most |
| "Why did you pick this sector?" | Your personal reason from `DECISIONS.md` |
| "Why not banks?" | No COGS, receivables are loans, so the ratios don't make sense |
| "What did it miss and why?" | Your best answer. Explain a miss honestly from the backtest |
| "How did you know your code was right?" | You built it in Excel first and matched the outputs; mention a bug you found |
| "Is a flagged company a fraud?" | **No.** It's a signal for further review. Mention the "innocent explanation" section |
| "What would you improve?" | Larger sample, more years, a model trained on Indian data, an automatic alert when an auditor resigns |
| "Did you use AI?" | Be honest: "Yes, for parts of the code. The model design, thresholds, backtest and case studies were my own, and I can calculate any score by hand." |
| "Calculate DSRI for this company." | Practise on a sample company until you can do it in 2 minutes |

### 8.5 Which part to highlight for which role

| Role | Lead with |
|---|---|
| Audit / Big 4 / forensic | Case studies, auditor-opinion checks, "innocent explanation" judgment |
| Equity research / investment banking | Earnings quality, the backtest, how flags would affect valuation |
| Data / business analytics | The pipeline, data cleaning problems, automation, the dashboard |
| Fintech | Data sourcing, scaling, automatic alerts |

### 8.6 In cold emails
Add **one sentence** with a specific finding, not a description of the tool:
> "I recently built a forensic screener for Indian pharma companies. It flagged rising receivable days at [company] two years before its auditor resigned. I'd love to bring this kind of analysis to your team this summer."

---

## Appendix

### A. Glossary
| Term | Meaning |
|---|---|
| Accruals | Profit recorded that hasn't been received in cash yet |
| CFO | Cash flow from operations |
| Emphasis of matter | Auditor highlights something important without qualifying the opinion |
| Qualified opinion | Auditor says the accounts are fair *except for* a specific issue |
| Key audit matter (KAM) | Areas the auditor considered most significant, listed in the audit report |
| Pledging | Promoters using their shares as collateral for loans (risky if the share price falls) |
| False positive | A clean company wrongly flagged |
| Backtest | Testing a model on past data to see if it would have worked |

### B. Further reading
- Messod Beneish, *"The Detection of Earnings Manipulation"* (Financial Analysts Journal, 1999)
- Howard Schilit, *Financial Shenanigans*, a very readable book on accounting red flags
- ICAI Standards on Auditing: SA 700 (audit opinion), SA 701 (KAMs), SA 705 (modified opinions)

### C. Master checklist
- [ ] **Part 1** Sector + companies + `DECISIONS.md`
- [ ] **Part 2** Data collected and organised
- [ ] **Part 3** Excel model for 3 companies, can explain every ratio
- [ ] **Part 4** Python version matches Excel, results in the app
- [ ] **Part 5** Backtest on failures and clean companies, misses explained
- [ ] **Part 6** 2–3 case studies with page references
- [ ] **Part 7** GitHub + LinkedIn published, legal tone checked
- [ ] **Part 8** Pitch practised out loud, resume bullets filled in, can calculate DSRI by hand

**Suggested timeline: ~3–4 weeks at 2–3 hours a day.**
