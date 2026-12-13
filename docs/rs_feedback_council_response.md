# Council of Agents Response — Stake Relief Society Presidency Feedback

**Date:** December 12, 2026  
**Source Feedback:** President Marci Taylor & Crossroads Stake Relief Society Presidency  
**Target Codebase:** [stake_leadership_presentationV4.html](file:///Users/nickallen/code/Emergency%20plan/stake_leadership_presentationV4.html)  
**Council Panel:** UX Designer & Info Architect · Lead Process Engineer · RS Presidency Compassion & Tone Reviewer · Trainer & Instructional Designer

---

## Executive Summary

President Taylor and her presidency validated the core design decision (**Emergency Mode** is *"clear, well organized, and informative"*) and surfaced **six high-leverage fixes** that will make the guide genuinely usable for everyday families and Ward/Stake leaders alike:

1. **Fix a real CSS print bug** causing the 1-sheet Member Fridge Card to overflow onto 3–5 pages (`@media (max-width: 860px)` was leaking into US Letter print!).
2. **Pare the Member experience down to 2 flat, calm views** — **Emergency Mode** (remove *"Only"* so families rehearse it in peacetime) and **Emergency Prep** (collapsible `<details>` sections; zero tabs-within-tabs; hide technical overviews, duplicate numbers, and leader appendices from Members).
3. **Add Flooding as Hazard #8 (`2H`)** across Member Emergency Mode, Fridge Cards (EN/ES), Tab 2B, Tab 5, Disruption Matrix, and Ward/Stake Pool 5 (*Water Filters / Sump & Pumps*).
4. **Correct 11th Ward to Single Adult (ages 35–45)** and standardize **"Single / Solo"** language across the plan while preserving all internal `localStorage` keys (`ysa` / `ysa11`).
5. **Replace coded/anxious labels with plain English** (*Member Fridge Card*, *Ward Command Sheet*, *Stake Command Sheet*, *Disruption Appendix*, *Recovery Guide*; strip all `"2:00 AM"` references; keep short binder/radio codes only as subtle leader tags).
6. **Verify all 21 embedded phone numbers** (25-minute checklist) and return a focused **10-minute "You Said → We Changed" review packet** to the Stake RS Presidency so they can easily review the sections they hadn't reached yet (Roles, Special Needs, Comms, and Rollout) without fatigue.

---

## 1. Point-by-Point Feedback Mapping & Council Recommendations

| Stake RS Presidency Feedback | Root Cause / Insight | Council Recommendation | Priority |
| :--- | :--- | :--- | :---: |
| **1. Fridge Card splits across multiple pages instead of 1 sheet** | `@media (max-width: 860px)` (lines `893`, `2046`) omits `screen and`. US Letter printable width (`~739px`) triggers mobile single-column stacking, `rem` units bypass `9.2pt` print scale, and `break-inside: avoid` on `.sheet-box` forces page jumps. | Scope mobile breakpoints to `@media screen and (max-width: 860px)` / `540px`; lock 2-col `.grid-2`/`.fill-grid` & 3-col `.gyr-strip` in `@media print`; override `rem` with `pt` sizing (`8–8.2pt` base, `@page { margin: 0.3in 0.35in; }`); verify **exact 2-page** PDF output for both EN & ES Fridge Cards. | **P0** |
| **2. Too overwhelming for members — pare down to Emergency Mode + Emergency Prep** | Members currently see 3 top tabs (`Start`, `Member`, `Appendix`) + 3 sub-tabs (`2A/2B/2C`) + leader governance, 3-level triggers, and the 11-Disruption matrix. | Give Members **only 2 flat destinations**: **Emergency Mode** and **Emergency Prep** (hide Tabs 1 & 5, `Forms Index`, and `Full Archive` print via `data-leader-only="true"`). Relocate **5 Local Gathering Sites** + a collapsed **After the Storm: Recovery** drawer into Emergency Prep so zero household safety info is lost. | **P0** |
| **3. Remove "Only" from "Tap for Emergency Only"** | *"Emergency Only"* creates "do-not-touch fire-alarm" conditioning; families freeze under adrenaline if they've never practiced the screen in calm weather. | Rename to **Emergency Mode** *(Practice Anytime & Use in a Crisis)* with a calm 1-line rehearsal prompt and a collapsed *"My Household Contacts & Print Fridge Card"* drawer right inside Emergency Mode. | **P0** |
| **4. Repetition: Decision Tree vs. Emergency Mode & duplicate phone numbers** | Emergency lifelines appear in 3 places (Emergency Mode, Tab 1, Fridge Card Back), and Tab 1's *"Do I Act Right Now?"* tree competes with Emergency Mode. | Keep tap-to-call lifelines in **Emergency Mode** (single on-screen home) + on the printed **Fridge Card Back** (offline backup). Keep the 15-Second Decision Tree & Overview in **Leader View** only. | **P0** |
| **5. Too many buttons & tabs-within-tabs (especially Desktop)** | Desktop stacks 4–5 rows of visually identical bordered button boxes (5 utility buttons + role bar + primary tabs + identical sub-tabs + Tab 5's 3 filter bars). | Eliminate Member `2A/2B/2C` sub-tabs completely. Trim Member utility bar to **3 items** (`Print Kit`, `A+ Text`, `Help ▾`). Style primary tabs as a clean **underline bar** and Leader sub-tabs as a soft-tinted **segmented pill bar**. | **P0 / P1** |
| **6. Long scrolling walls — use collapsible dropdown sections** | `panel-start`, `member-pane-2a/2b`, and `ward-pane-3b` stack 5–7 tall cards vertically with no progressive disclosure. | Convert **Emergency Prep** (and later Leader prep tabs) into `<details class="section-accordion">` sections with completion badges + an `Expand All / Collapse All` link. **Never collapse Emergency Mode life-safety steps.** Add a `beforeprint`/`afterprint` JS hook so closed accordions still print cleanly. | **P0 (Member) / P1 (Leader)** |
| **7. Simplify titles/labels & remove `"2:00 AM"` references** | Alphanumeric form codes (`M-1`, `W-0`, `S-A`) cause volunteer "bureaucracy paralysis," and `"2:00 AM"` triggers dread rather than calm readiness (`D&C 38:30`). | Use **100% plain English** for Members (*Member Fridge Card*, *Emergency Mode*, *Emergency Prep*, *Offline Emergency Sheet*). For Leaders, lead with plain-English titles (*Ward Command Sheet*, *Extra-Care Household List*, *Ward Status Report to Stake*, *Stake Command Sheet*, *Disruption Appendix*, *Recovery Guide*) and keep short codes (`W-0`–`W-5`, `S-A`/`S-B`) only as muted binder/radio tags. Strip all 5 `"2:00 AM"` occurrences. | **P0 (Member) / P1 (Leader)** |
| **8. Flooding is missing** | Saratoga Springs faces Jordan River / Utah Lake crossing floods, Lake Mountain snowmelt & post-wildfire debris flows, and basement/sump-pump failures during power outages. | Add **Flooding / Flash Flood** as Hazard #8 (`2H`): 8th tile in Emergency Mode (making a symmetric 4×2 / 2×4 grid), 5th trigger on Fridge Card (EN/ES), `Flood` column in Disruption Matrix (10/11 disruptions), `2H` 4-Horizon playbook, dynamic JS hazard count, and align **Pool 5** across `W-2`/`W-5`/Register to **Water Filters / Sump & Pumps** (zero `localStorage` breakage). | **P0** |
| **9. 11th Ward is Single Adult (ages 35–45), not YSA (18–35); use "Single / Solo"** | Calling established 35–45 single adults "YSA" (and citing college semesters / UVU-BYU) misidentifies the unit and feels exclusionary to solo adults, divorced parents, and widows across all wards. | Replace `YSA`/`SA` labels with **Single / Solo** across copy, cohorts, and `SN-5`; label the unit **11th Ward (Single Adult)** in Ward/Stake tables; replace semester cadence (`Aug/Jan/May`) with standard quarterly/semi-annual rhythm. **Cleanly rename internal slugs & `localStorage` keys too** (`ysa` → `single`, `ysa11` → `sa11`) and update `resolveW5WardSlug()` to match `"11th Ward (Single Adult)"`. | **P0** |
| **10. Emergency phone numbers not yet checked** | 15 local/regional + 6 utility/national numbers have not been live-verified yet. | Run a **25-minute verification sweep** (Stake Prep Rep + HC Track 4), confirm `tel:` href parity across all tabs & Spanish M-1, and stamp `"Directory Verified: [Month YYYY]"` in the footer. | **P0** |

---

## 2. Target Information Architecture (Member vs. Leader)

```mermaid
flowchart TD
    Top["Top Bar: [ Emergency Mode ] | [ Emergency Prep / Leader Plan ]   •   Print Kit  |  A+ Text  |  Help ▾"]
    Role["Role Switcher: Member (Default)  /  Ward Leader  /  Stake Leader"]
    Top --> Role

    Role -->|"Member View: 2 Flat Destinations (Zero Sub-Tabs)"| M1["1. Emergency Mode (Practice Anytime)"]
    Role -->|"Member View: 2 Flat Destinations (Zero Sub-Tabs)"| M2["2. Emergency Prep (Collapsible Sections)"]

    M1 --> M1a["Tap-to-Call Emergency Lifelines (Always Open)"]
    M1 --> M1b["What Is Happening Right Now? (8 Tiles incl. Flooding)"]
    M1 --> M1c["1-Tap Send Status (Green / Yellow / Red)"]
    M1 --> M1d["First 60 Min Safety + Collapsible Household Contacts & Print Card"]

    M2 --> M2a["Top Action Bar: Print 1-Sheet Fridge Card (Std / 15pt / ES / Flyer)"]
    M2 --> M2b["▸ 30-Day Quick Wins & $20 Starter (Open by Default)"]
    M2 --> M2c["▸ Water & Food Calculator + 72-Hr Kit Checklist"]
    M2 --> M2d["▸ My Home Contacts & Shutoffs (Syncs to Fridge Card)"]
    M2 --> M2e["▸ Prepare for Our 8 Local Hazards (incl. Flooding) & 5 Local Sites"]
    M2 --> M2f["▸ Steady Growth, Extra-Care Invitation & After-the-Storm Recovery"]

    Role -->|"Ward / Stake Leader View"| L1["1. Overview & Triggers (Leaders Only)"]
    Role -->|"Ward / Stake Leader View"| L2["2. Emergency Prep (Member Preview)"]
    Role -->|"Ward / Stake Leader View"| L3["3. Ward Ministering & Binders"]
    Role -->|"Ward / Stake Leader View"| L4["4. Stake Command & Rollout (Stake Role)"]
    Role -->|"Ward / Stake Leader View"| L5["5. Disruption Appendix & Recovery Guide"]
```

### Accordion Default-State Policy ("Scan-First, Never Hide Life Safety")
- **Always Open (No Accordion):** Emergency Mode lifelines, 8 hazard tiles, Green/Yellow/Red check-in, and the top Print Fridge Card bar in Emergency Prep.
- **Open by Default (`<details open>`):** First 60 Minutes & "Do Not Try Alone" rules (Emergency Mode); 30-Day Quick Wins (Emergency Prep); Ward Command Sheet & Live Status Update (Ward); Stake Command Sheet & Live Status Board (Stake).
- **Collapsed by Default (`<details>`):** Calculators, long checklists (showing live completion counts like `4 of 10 complete` in the summary line), 8-Hazard prep table, 5 Local Gathering Sites, Household Recovery drawer, and Leader prep/calendar/binder reference sections.
- **Print-Safe Hook:** `beforeprint` / `printProfile()` temporarily opens every `<details>` inside the active print target and `afterprint` restores the user's state, preventing blank printouts in Safari/Chrome/Firefox.

---

## 3. Plain-English Naming Standard

| Current V4 Label | Proposed Plain-English Title | Leader Binder / Radio Tag |
| :--- | :--- | :--- |
| `Tap for Emergency Only` | **Emergency Mode** *(Practice & Crisis)* | — |
| `Member Self-Reliance` (`2A/2B/2C`) | **Emergency Prep** | — |
| `Form M-1` / `2:00 AM Offline Emergency Sheet` | **Member Fridge Card** / **Offline Emergency Sheet** | *(none for Members)* |
| `SN-8 Bilingual Flyer` | **Bilingual / Large-Print Door Flyer** | `SN-8` *(Leader ref only)* |
| `Form W-0 / W-0B` | **Ward Command Sheet** | `W-0` |
| `Form W-1` | **Extra-Care Household List** *(Paper-Only, Private)* | `W-1` |
| `Form W-2/3` | **Ward Equipment & Helper Pools** *(Voluntary)* | `W-2/3` |
| `Form W-4/6` | **Ministering Check-In Board** | `W-4/6` |
| `Form W-5` | **Ward Status Report to Stake** *(Zero Names)* | `W-5` |
| `Sheets S-A / S-B` | **Stake Command Sheet** & **High Council / Stake RS Guide** | `S-A` / `S-B` |
| `11-Disruption Appendix` | **Disruption Appendix** *(Leaders Only)* | — |
| `4-Horizon Recovery Guide` | **Recovery Guide** *(First Hour → Weeks → Months)* | — |
| `SA 11th (YSA)` / `Young & Single` | **Single / Solo** *(and **11th Ward (Single Adult)** in unit tables)* | `11th (SA)` |

---

## 4. Technical Guardrails & Zero-Breakage Notes

1. **Clean Slug & Key Rename (`ysa` → `single`, `ysa11` → `sa11`):** Since preserving legacy `localStorage` keys isn't needed before rollout, cleanly rename all internal cohort/unit slugs (`data-cohort="single"`, `v4_live_sa11_*`, `v4_reg_sa11_*`) and update `resolveW5WardSlug()` so there are zero `"ysa"` leftovers anywhere in the codebase.
2. **Pool 5 Schema Alignment:** Keep the 8-pool `p1`–`p8` structure; update Pool 5 display labels consistently to **Water Filters / Sump & Pumps** across `W-2`, `W-5`, and Tab 4 Register.
3. **Member Default Tab Routing:** Update initial load and `selectRole('member')` so Members always land on **Emergency Prep** (Tab 2) and can never be stranded on hidden Tabs 1 or 5.
4. **Dynamic Hazard Count:** Update Tab 5's filter banner JS from hardcoded `"of 7 local hazards"` to dynamic `document.querySelectorAll('details.hazard-detail').length` (now 8).
5. **5th-Sunday Teaching Script Update:** Update the 45-minute Ward teaching flow to include a **3-minute peacetime phone drill inside Emergency Mode** (tapping Earthquake, Wildfire, or Flooding), **Single / Solo (11th Ward)** peer show-and-tell, and handing out the fixed **1-sheet Member Fridge Card**.

---

## 5. Fast 25-Minute Phone Verification Checklist (Before Stake Presidency Review)

Assign **Stake Prep Rep + HC Track 4** (~12 min each; dial during business hours to verify IVR greeting, hang up—never call `911`/`988`):
- **Medical (5):** Intermountain Saratoga ER `(801) 763-3500` · Westlake ER `(385) 338-2600` · Primary Children's Miller `(385) 531-1200` · Holy Cross Mtn Point `(385) 345-3000` · AF Hospital `(801) 855-4600` / `3300`.
- **City / County (6):** Saratoga Fire North `(801) 766-6505` · Police Dispatch `(801) 798-5600` & Admin `(801) 766-6503` · Public Works 24/7 `(801) 404-2468` · City EOC `(801) 766-9793` Ext. 219 · Utah County Health `(801) 851-7000` & EOC `(801) 851-4000`.
- **Local Hubs & Church (4):** Riverview Elem `(385) 579-7355` · Saratoga View `(385) 430-1020` · Bishops' Storehouse / Home Storage `(801) 436-8205` · DI `(801) 436-8210` · Red Cross UT `(801) 373-8580`.
- **Utilities / National (6 — verify online):** Enbridge `1-800-767-1689`, RMP `1-877-508-5088`, Poison Control `1-800-222-1222`, Utah DV Link `1-800-897-5465`, Church Abuse Help Line `1-800-453-3860`, Red Cross `1-800-733-2767`.
- **Stamp:** Add `"Directory Verified: [Month YYYY]"` to Tab 4 Directory & Fridge Card footer.

---

## 6. Recommended Execution Sequence & Follow-Up With Stake RS Presidency

### Phase A — P0 Implementation (Before Returning to Stake RS Presidency / Stake Presidency)
1. **Fix 1-Sheet Fridge Card Print CSS** (`@media screen and (max-width: 860px)` + `pt` print overrides for EN & ES; verify exact 2-page PDF).
2. **Pare Member View to 2 Flat Views** (`Emergency Mode` without *"Only"* + `Emergency Prep` with `<details>` accordions + `beforeprint` hook; relocate 5 Local Sites & Household Recovery drawer; hide Tabs 1 & 5 & `Forms Index` for Members).
3. **Add Flooding (`2H`)** across Emergency Mode (8th tile), Fridge Cards (EN/ES), Tab 2B, Tab 5, Disruption Matrix, and Pool 5 (*Water Filters / Sump & Pumps*).
4. **Fix 11th Ward (`Single Adult`) & `"Single / Solo"` Standardization** + `resolveW5WardSlug()` regex update.
5. **Apply Plain-English Member Titles & Strip `"2:00 AM"` Copy**.
6. **Complete 25-Minute Phone Verification Sweep**.

### Phase B — P1 Polish (Before Broad Ward Rollout)
1. Desktop visual hierarchy refresh (underline primary tabs, `Help ▾` popover, soft-tinted segmented Leader sub-pills).
2. Leader binder plain-English title pass (keeping subtle corner codes `W-0`–`W-5` / `S-A`–`S-B` for HAM/FRS radio clarity) + Leader page accordions (`Expand All / Collapse All`).
3. Update 45-min 5th-Sunday script & re-record/trim walkthrough video if desired after V5 settles.

### Returning to President Taylor's Presidency (Preventing Review Fatigue)
Notice that several leadership questions (*Assignments/Roles*, *Special Needs W-1*, *Ward vs. Stake Comms*, *Rollout*) were left blank—a classic sign of review fatigue from V4's visual density. When sharing the updated version back with President Taylor:
1. Open with a 5-bullet **"You Said → We Changed"** summary validating every catch they made.
2. Provide a **10-minute, 4-question guided Leadership Review** with direct jumps to just the 4 unreviewed areas (RS/EQ Roles, Extra-Care `SN-1`–`SN-8` privacy, Ward→Stake Comms & Phone Numbers, and Rollout Pace)—plus offer a quick 15-minute live walkthrough together.
