# Trade Log

Decisions from ai-trading-agent-sop Phase 1 runs. One entry per run, logged regardless of outcome.

---

## 2026-07-06

**Decision:** APPROVED — order placed

**Ticker:** ADSK (Autodesk, Inc.) — NASDAQ common stock

**Signal (Path B — insider cluster):**
| Insider | Role | Trade Date | Shares | Price | Value |
|---|---|---|---|---|---|
| Andrew Anagnost | President & CEO | 2026-06-16 | +2,460 | $202.66 | +$498,544 |
| Janesh Moorjani | EVP & CFO | 2026-06-15 | +2,500 | $197.67 | +$494,175 |
| John T. Cahill | Director | 2026-06-23 | +2,000 | $189.20 | +$378,400 |

CEO + CFO + Director cluster within an 8-day window — ideal role diversity per SOP. No prior pattern of these three trading together (not habitual co-traders).

**Hard rules:**
| Rule | Result |
|---|---|
| Price >= $5 | PASS ($207.45) |
| Market cap >= $2B | PASS ($43.8B) |
| Not up >15% since buy | PASS (+9.6% max vs. lowest buy) |
| No earnings within 2 trading days | PASS (next report 2026-08-27) |
| EDGAR verified (code P, not 10b5-1, not grant) | PASS — verified all 3 Form 4 filings directly on sec.gov |
| NYSE/Nasdaq-listed common stock | PASS |

**Candidates screened and dropped:** LILA, EVTC, AII (market cap < $2B); RYAN, CXT, VVV, NCLH, DPC (already up >15% since buy). FISV, HLNE, FUN, IBP, GEHC passed hard rules but had weaker role diversity or staler signals than ADSK.

**Order:**
- Account: ••••0849 (Agentic, cash)
- Side: Buy, Market, $22.00 notional, regular hours, GFD
- Order ID: 6a4ba67a-363b-44b0-81cc-11fd48887a1e
- Quantity: ~0.10718 shares @ ~$205.25 (state: queued at time of logging)
- Sizing: ~29.3% of $75 account (within 35% cap), ~70.7% cash remaining (above 5% floor)

**Outcome:** FILLED 2026-07-06 13:30 UTC — 0.107495 shares @ $204.66 avg, $22.00 total, $0 fees.

---

## 2026-07-07

**Decision:** APPROVED — order placed

**Ticker:** KMX (CarMax, Inc.) — NYSE common stock

**Pre-run note:** Settled cash re-checked at $33.00 (pending_deposits $0). Existing ADSK position had grown to 0.205039 shares (~$42, ~55% of the $76.27 account) — already over the 35% single-position cap from prior fills, so this run's candidate had to be a new ticker, not an add to ADSK.

**Signal (Path B — insider cluster):**
| Insider | Role | Trade Date | Shares | Price | Value |
|---|---|---|---|---|---|
| Keith Barr | President & CEO | 2026-06-22 | +9,400 | $53.005 | +$498,247 |
| Peter J. Bensen | Director | 2026-06-22 | +2,500 | $52.20 | +$130,500 |
| Mark F. O'Neil | Director | 2026-06-24 | +4,800 | $52.36 | +$251,328 |
| Marcella Shinder | Director | 2026-06-25 | +574 | $52.01 | +$29,854 |
| Sona Chawla | Director | 2026-06-25 | +2,000 | $53.39 | +$106,780 |

CEO + 4 Directors within a 4-day window, ~$1.02M aggregate. First joint cluster for this group — not habitual co-traders.

**Hard rules:**
| Rule | Result |
|---|---|
| Price >= $5 | PASS ($50.19) |
| Market cap >= $2B | PASS ($7.12B) |
| Not up >15% since buy | PASS (actually down ~3-6% from buy prices) |
| No earnings within 2 trading days | PASS (next report 2026-09-29) |
| EDGAR verified (code P, not 10b5-1, not grant) | PASS — verified all 5 Form 4 filings directly on sec.gov |
| NYSE/Nasdaq-listed common stock | PASS |

**Candidates screened and dropped:** FUN (market cap fell just under $2B, $1.996B); TSM, PAM (insider-buy price wildly inconsistent with current quote — dropped as unverifiable, likely listing/unit mismatch). YPF passed hard rules (CEO + VP, fresh same-day cluster) but had weaker role diversity (2 insiders) than KMX (5 insiders). FISV, HLNE, IBP passed hard rules but were staler and/or thinner diversity than KMX.

**Order:**
- Account: ••••0849 (Agentic, cash)
- Side: Buy, Market, $22.00 notional, regular hours, GFD
- Order ID: 6a4cfa34-8687-4b7d-ad5b-93c4fafb36d6
- Quantity: ~0.43815 shares @ ~$50.21 (state: queued at time of logging)
- Sizing: ~28.9% of $76.27 account (within 35% cap)

**Outcome:** Order placed 2026-07-07. Fill status pending confirmation.
