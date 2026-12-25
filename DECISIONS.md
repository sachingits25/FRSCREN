# FRSCREN — Decision Log

Every judgment call goes here: **what you decided, why, and what else you considered.**
This file is your interview prep. When a recruiter asks "why did you do X?", the answer is here.

**How to write an entry:** date it, keep it short, be honest. "I changed my mind because…" is a good entry, not a bad one.

---

## 1. Sector choice
**Date:** ____
**Sector chosen:** ____

**Why this sector?** (personal reason + analytical reason)
-
-

**Sectors I considered and rejected, and why:**
- Banks / NBFCs: the Beneish M-Score doesn't work (no COGS; receivables are loans).
-

---

## 2. Company selection
**Date:** ____
**Number of companies:** ____
**Selection rule:** (e.g. "all NSE-listed companies in the sector with market cap > ₹500 cr and 7+ years of data")
-

**Companies excluded and why:** (e.g. listed too recently, merger distorted the numbers)
-

---

## 3. Data sources
**Date:** ____

| Data | Source used | Why this source | Known issues |
|---|---|---|---|
| Financial statements | Screener.in export | 10 years, consistent format | |
| Prices | yfinance | Already in my app | Fundamentals unreliable for India, so not used |
| Auditor info | Annual reports / BSE announcements | | Manual collection |
| Promoter pledge | BSE / NSE shareholding pattern | | |

---

## 4. Line-item mapping (Indian P&L → M-Score inputs)
Indian financial statements don't always match the US labels the M-Score expects. Record how you mapped them.

| M-Score input | What I used from the Indian statements | Reason |
|---|---|---|
| Sales | Revenue from operations | |
| COGS | | |
| SG&A | | |
| Depreciation | | |
| Net profit | | |
| CFO | | |
| Receivables | Trade receivables | |
| Current assets | | |
| Net PPE | Net block | |
| Securities | | |
| Total assets | | |
| Current liabilities | | |
| Long-term debt | | |

---

## 5. Thresholds
**M-Score cut-off:** ☐ −1.78 (Beneish original)  ☐ −2.22 (more cautious)
**Why:**
-

**Red-flag thresholds:**

| # | Check | My threshold | Why this number |
|---|---|---|---|
| 1 | Cash conversion (3-yr CFO / 3-yr net profit) | < 0.7 | |
| 2 | Receivable days | up 3 years in a row | |
| 3 | Auditor change | within the last 3 years | |
| 4 | Audit opinion | qualified / emphasis of matter | |
| 5 | Related-party transactions / revenue | > 10% | |
| 6 | Contingent liabilities / net worth | > 25% | |
| 7 | Promoter shares pledged | > 20% | |
| 8 | Other income / PBT | > 25% | |
| 9 | CWIP stuck | high and not falling for 3+ yrs | |

---

## 6. Risk tier rules
| Tier | Rule |
|---|---|
| Low | |
| Watch | |
| High | |

**Why these rules:**
-

---

## 7. Data problems and how I handled them
| Date | Company | Problem | What I did |
|---|---|---|---|
| | | e.g. FY20 merger made revenue jump 3× | Excluded FY20 from the ratio |

---

## 8. Bugs found and fixed
Great interview material: shows you checked your own work.

| Date | Bug | How I found it | Fix |
|---|---|---|---|
| | e.g. LVGI used total debt instead of long-term debt | Python didn't match Excel for Company A | Changed the input column |

---

## 9. Changes of mind
| Date | What I changed | Why |
|---|---|---|
| | | |
