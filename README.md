# Smart BOQ-to-Order: Product Case Study for Birla Pivot

An AI feature that lets construction buyers upload a bill of quantities (BOQ) — a WhatsApp photo, PDF or Excel — and get a priced, ready-to-confirm cart, instead of spending hours calling suppliers.

**Full case study (with all tables):** [View the doc](https://claude.ai/artifact/UA71Wsrrm8eUWfRxxxj628)

| | |
| --- | --- |
| **Domain** | B2B e-commerce for building materials |
| **Methods** | User interviews, personas, journey mapping, competitor analysis, PRD, user stories, Jira, AI prototyping, UAT |
| **Tools** | Jira, Gemini, Google Sheets / Excel |

## Results at a glance

- **3 in-person interviews:** buyers take **45 min to 6 hours** per order, mostly waiting on supplier rates, stock and delivery.
- **4 competitors checked:** none of Birla Pivot, Moglix, Infra.Market or OfBusiness accepts a whole BOQ; all quote product by product.
- **PRD + 10 user stories** across 2 sprints in Jira.
- **AI prototype tested on 3 BOQs (20 lines):** 100% of lines read correctly, 80% correctly flagged, 3 defects logged.

---

## 1. Problem

Contractors, dealers and site engineers turn messy material lists into orders through WhatsApp and phone calls. Wrong grades are often caught only when the lorry is unloaded at the site gate.

## 2. User interviews

Three buyers were interviewed in person (December 2026).

| Name, role | How they order today | Time per order | Biggest pain | Would use BOQ upload? |
| --- | --- | --- | --- | --- |
| Ankit, civil contractor, 4 sites | WhatsApp list or voice note to dealers, then calls to negotiate | 3–5 hours | Delays, same-day price jumps, idle labour | Yes, if it saves ~2 hours |
| Imran, building-material dealer | WhatsApp photo to distributor, then a call; no apps | 45 min – 3 hours | Price changes, wrong grade or size delivered | Yes, if it reads messy handwriting |
| Priya, site engineer | Excel rows sent to 3–4 dealers on WhatsApp, then calls | 4–6 hours over 1–2 days | Late delivery, silent brand or gauge substitutions | Yes, to avoid typing ~50 lines |

**What all three said**

1. **Typing is only part of the time.** Most of the delay is waiting for rates, stock and lorry confirmation.
2. **Wrong grade is the top trust risk** (OPC 53 vs PPC, Fe550D vs Fe500, CPVC vs UPVC).
3. **The same four checks before every order:** brand and grade, landed price (GST + unloading), delivery slot, credit terms.
4. **Why B2B apps lost them:** advance payment instead of credit, rigid prices, no human support.

**Key insight:** a BOQ reader alone only saves typing. The feature wins if the draft cart also shows landed price, stock, delivery slot and credit, so the buyer can confirm without calling anyone.

## 3. Journey map: ordering from a BOQ today

1. **List arrives** as a WhatsApp photo, PDF, Excel or voice note.
2. **Decode and adjust** against site stock and drawing revisions (15–60 min).
3. **Send to 3–4 suppliers** on WhatsApp.
4. **Wait for rates and stock.** *Biggest time loss.*
5. **Negotiate** price, freight, GST and credit by phone.
6. **Confirm delivery slot.**
7. **Receive at site.** Wrong grade found at unloading. *Biggest trust loss.*

## 4. Competitor check (7 Dec 2026)

| Platform | BOQ / list upload | Quotes | Credit |
| --- | --- | --- | --- |
| Birla Pivot | No | "Price available on Request" — one Request Quote per product | Yes, Easy Finance (needs GSTIN) |
| Moglix | No | Bulk Enquiry: one product and quantity per form, reply in 30 min | Partial: EMI; COD only on 5-day delivery |
| Infra.Market | No | Website is a brochure; enquiry form, sales team calls back | Not shown |
| OfBusiness | No | Get Quote per product, reply within 1 working day; spec picker for grade | Yes, Oxyzo working capital |

**Gap:** no building-materials platform turns a whole BOQ into one priced cart. OfBusiness's spec picker is a good pattern to borrow for unclear lines.

| | |
| --- | --- |
| ![Birla Pivot request quote](screenshots/01-birla-pivot-request-quote.png) | ![Birla Pivot credit](screenshots/02-birla-pivot-credit.png) |
| ![Moglix menu](screenshots/03-moglix-menu.png) | ![Moglix bulk enquiry](screenshots/04-moglix-bulk-enquiry.png) |
| ![Infra.Market menu](screenshots/05-infra-market-menu.png) | ![Infra.Market enquire](screenshots/06-infra-market-enquire.png) |
| ![OfBusiness get quote](screenshots/07-ofbusiness-get-quote.png) | ![OfBusiness spec picker](screenshots/08-ofbusiness-spec-picker.png) |

## 5. PRD summary

**Solution:** upload a BOQ photo, PDF or Excel → AI reads each line → matches the exact brand and grade → draft cart with landed price, stock, earliest delivery slot and status per line → buyer reviews flagged lines and confirms.

| Metric | Today | Target |
| --- | --- | --- |
| Time from list to confirmed order | 45 min – 6 hours | Under 30 min |
| Time to turn the list into a cart | 15–60 min | Under 5 min |
| Lines matched to the correct grade | n/a | 95%+, the rest flagged |
| Grade substitutions without a flag | Reported by all 3 | Zero |

**Out of scope (v1):** price negotiation, Hindi/Kannada handwriting, auto-ordering without confirmation.

**AI risks handled:** misread quantities (confirm step + unusual-quantity warning), wrong match (original line shown beside each match), unreadable input (ask for a clearer photo), item not in catalogue (suggest alternatives).

## 6. User stories and Jira

10 stories across 2 sprints — full list with acceptance criteria in [`jira/boq-to-order-stories.csv`](jira/boq-to-order-stories.csv).

- **Sprint 1 (core flow):** upload, read lines, match products, show original line, edit before confirming.
- **Sprint 2 (trust and tracking):** unit conversion, unusual-quantity warning, alternatives for missing items, metrics dashboard, landed price + stock + delivery slot.

![Jira backlog grouped by sprint](screenshots/10-jira-sprints.png)

## 7. AI prototype and UAT

Gemini was used as the BOQ reader with [this prompt](prototype/prompt.md), on 3 BOQs in the formats the interviewees described.

| BOQ | Lines | Read correctly | Correct status |
| --- | --- | --- | --- |
| A: clean Excel | 8 | 8 | 8 |
| B: handwritten photo | 6 | 6 | 2 |
| C: WhatsApp text with 4 traps | 6 | 6 | 6 |
| **Total** | **20** | **20 (100%)** | **16 (80%)** |

<img src="screenshots/11-handwritten-boq.png" alt="Handwritten BOQ" width="300">

**Defects logged**

| ID | What happened | Severity |
| --- | --- | --- |
| D1 | "Steel 12mm" / "Steel 8mm" had no grade but were marked Matched | High |
| D2 | Binding wire had no gauge but was marked Matched | Medium |
| D3 | "2 loads" of sand is not a catalogue unit, yet marked Matched | Medium |

**Finding:** the AI reads every format well but flags missing grades inconsistently (caught in BOQ C, missed in BOQ B). **Fix:** a rule-based check, not only the AI, sends any line without a grade, gauge or standard unit to Needs review.

## 8. Next steps

1. Validate with 5 more buyers, including small contractors without GST registration.
2. Add the rule-based spec check and re-test BOQ B.
3. Design the 4 key screens: upload, reading progress, draft cart, order confirmed.
4. Run the remaining UAT cases once a build supports upload, cart editing and pricing.

---

*Case study by Syed Umar.*
