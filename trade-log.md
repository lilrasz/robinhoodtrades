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

**Outcome:** Order placed 2026-07-06. Fill status pending confirmation.
