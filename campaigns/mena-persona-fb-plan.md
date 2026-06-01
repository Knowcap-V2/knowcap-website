# Knowcap — MENA Persona Marketing Plan + Facebook Ads (in-house)

**Owner:** Hassan · **Drafted:** 2026-06-01 · **Status:** Draft for review
**Scope:** In-house MENA-first paid acquisition on Meta (Facebook + Instagram), wired to the persona-matched landing pages already live on knowcap.ai, optimizing for **free signup** (`app.knowcap.ai/register`).

> This plan **extends**, does not replace, the existing docs:
> - [`meta-paid-sprint.md`](./meta-paid-sprint.md) — the StratDev *agency* engagement (Freddie/Mike, $2K/mo mgmt, global/generic). This doc is the **in-house, MENA-first, persona-to-landing** counterpart. Run whichever is funded; they can coexist (agency = global discovery, in-house = MENA).
> - [`../strategy/target-segments.md`](../strategy/target-segments.md) — the segment ICP map (kept; sharpened for MENA + FB below).
> - `knowcap Main/docs/POSITIONING.md` — source of truth for buyer, anti-buyer, and the shipped-vs-aspirational matrix. **This plan obeys it.**

---

## 0. Decisions locked (this session)

| Decision | Value |
|---|---|
| Lead persona | **MENA SMB owners who deliver client projects** (agencies / Odoo-ERP implementers / consultancies) — NOT generic "SMB owner" |
| Geography | **MENA: Egypt + Gulf** (EG, SA, AE, KW, QA), Arabic-first creative |
| Conversion goal | **Free signup** → `app.knowcap.ai/register` (Meta event: `CompleteRegistration`) |
| Channel | Meta (FB + IG). In-house, not agency. |
| Landing | Reuse the live themed A/B/C/D pages (persona → matching copy variant) |

---

## 1. The strategic guardrail (read first)

POSITIONING.md names an explicit **anti-buyer**: *founders / PMs / SMB owners who just want "better meeting summaries"* — low LTV ($15–40/seat), high churn, the segment most eroded by "AI gets better." A naïve "MENA SMB owner" Facebook target lands squarely on this anti-buyer.

**So the persona is sharpened to the profitable slice:** MENA SMB owners **who deliver client projects** — they have the *same pain* as the Odoo beachhead (scope disputes, re-explaining, audit trails) but are FB-reachable and Arabic-native (Knowcap's regional edge). Generic "I want notes" users are **excluded in targeting**, never chased.

**Why MENA + FB at all** (vs the LinkedIn/Odoo beachhead): you can't cold-target "Odoo partner" or "compliance officer" as an interest on Meta. But Meta reaches **Egyptian/Gulf business owners extremely well**, Arabic is a real differentiator, and you're local. MENA is where Meta's strength and Knowcap's edge overlap. The Odoo/regulated beachhead is served by **retargeting + lookalikes** here, and by LinkedIn outbound elsewhere.

---

## 2. Personas (MENA-sharpened, mapped to live landing variants)

Each persona → a pain pulled from POSITIONING.md → a hook → the live landing variant that already carries that copy → its PostHog/Meta variant key.

| # | Persona | Who (MENA) | Core pain (their words) | Hook angle | Landing | Variant |
|---|---|---|---|---|---|---|
| **P1** | **Agency / project-shop owner** *(LEAD)* | Social-media, creative, dev & marketing agencies, 5–30 staff, Cairo/Riyadh/Dubai | "My team re-explains the same project five times. The client says 'you never told me that.'" | Outcome — proof, disputes end | `/b` | `b` |
| **P2** | **Odoo / ERP implementer** | Boutique Odoo & ERP partners, 10–200 staff | "Turning what we agreed in the meeting into Odoo config eats hours, and billing disputes have no paper trail." | The 80-second Odoo demo | `/b` | `b` |
| **P3** | **Ambitious operator / COO** | Ops leads at services firms who want AI that *acts* | "I want AI that actually does the work, not just nice notes." | Show-the-magic (L1/L2/L3) | `/d` | `d` |

P1 is the wedge (broadest on-strategy MENA segment). P2 and P3 are tighter ad sets layered in once P1 shows a signal. **C/role-first (`/c`) and A/control (`/a`) stay as reserve landing pages**, not initial ad targets.

### Anti-buyer — EXCLUDE
Students, job-seekers, "personal productivity," note-taking-app interest clusters, and existing Knowcap users (custom-audience exclusion). If a productivity-only buyer slips through and signs up, that's fine (free tier) — we just don't *pay* to acquire them.

---

## 3. Funnel

```
  Meta ad (Arabic + EN)  ──►  matched landing  ──►  app.knowcap.ai/register  ──►  Meta: CompleteRegistration
   P1/P2 → /b                   (themed, /b or /d)        (Hetzner app, diff domain)        + PostHog conversion
   P3    → /d                          │
                                       └─► no signup ─► retargeting pool ─► lookalike seed
```

The landing already tracks variant `b`/`d` in PostHog, so we can see **which ad → which copy → converts** — a measurement edge most advertisers don't have.

---

## 4. Campaign structure (Meta Ads Manager)

### Campaign 1 — Cold prospecting (MENA)
- **Objective:** Sales / Conversions, optimizing for `CompleteRegistration`.
- **Geo:** EG, SA, AE, KW, QA (split EG vs Gulf into separate ad sets — very different CPMs/CPCs).
- **Ad sets** (one audience each, each → its landing):
  - `P1-agencies-EG` / `P1-agencies-Gulf` → `/b`
  - `P2-odoo-MENA` → `/b`
  - `P3-operators-MENA` → `/d`
- **Targeting:** interest stacks — *business owner, small business, agency owner, Odoo, ERP, project management, Asana/Trello/ClickUp/Monday, entrepreneurship*; layered with broad + Advantage+ audience expansion ON (Meta finds buyers from the creative).
- **Budget:** start **$30–50/day total** across ad sets (CBO), scale on CAC. (The agency plan runs $150–200/day; in-house can start leaner and prove the funnel first.)

### Campaign 2 — Retargeting (start day Pixel is live)
- Audiences: all knowcap.ai visitors (30/90-day), video viewers (25%+), `/b` `/d` viewers who didn't register.
- Cheapest, highest-ROI campaign. Even $10/day.

### Campaign 3 — Lookalikes (your existing asset)
- **Seed:** the **32 recruitment + beta + contact records already in the Knowcap Website Supabase** + any customer/beta email list → upload as a Custom Audience → 1–3% Lookalike (MENA).
- This is a real, owned seed most early advertisers don't have. Build it once Campaign 1 has a few dozen conversions to enrich the seed.

---

## 5. Creative (Arabic-first = the edge)

Lead Arabic, English secondary. Per persona, ship **3–4 hook angles** (the pains are from POSITIONING.md — real, not invented):

| Angle | P1 (agency) | P2 (Odoo) | P3 (operator) |
|---|---|---|---|
| **Problem-led** | "خلصت الاجتماع… ونسيت نص اللي اتقال؟" / "Left the meeting, lost half of what was said?" | "العميل قال غير اللي اتفقنا عليه؟" / "Client says it wasn't in scope?" | "فريقك بيكرر نفس الشغل؟" |
| **Outcome-led** | "كل قرار موثّق بمصدره" / "Every decision, proof-linked." | "من الاجتماع لتعديل Odoo في دقيقة." | "AI ينفّذ، مش بس يلخّص." |
| **Demo-led** | 60-sec demo cut | The 80-second Odoo PR clip | L1/L2/L3 escalation clip |
| **Proof-led** | "وكلاء Odoo بيستخدموا Knowcap" / "Built by an Odoo partner." | audit-trail angle | "أنت توافق قبل أي تنفيذ." |

- **Formats:** 1:1 + 4:5 + 9:16 (Stories/Reels). Static + 6–15s video (repurpose the existing 60-sec demo + the event animated video — see [`../video-content/`](../video-content/)).
- **Five-element framework** (Governance / Agents / Artifacts / Memory / Intelligence) gives the creative-angle backbone, consistent with the StratDev plan.
- **⚠️ Vapor-claim guardrail:** the live `/b` and `/d` pages contain the **80-second Odoo PR demo** and **agent-action** stories that POSITIONING.md marks *not shipped / DO NOT DEMO until ~2026-07-31*. Ads that lead with those claims will set an expectation the product can't meet on a booked demo. **Recommendation:** for paid traffic, lead P2/P3 creative with *shipped* capability (capture → 5-category extraction → human-confirm → MCP) and keep the autonomous-agent story as "roadmap," OR hold P2/P3 spend until the Odoo demo ships. (Hassan owns this call; flagged because paid traffic is the first time real prospects act on these claims.)

---

## 6. Measurement spine (the prerequisite — must build before spend)

Spending before this is live = flying blind. Three pieces:

1. **Meta Pixel on knowcap.ai** — NOT installed yet. Add it to the Next.js landing (alongside the existing PostHog + Clarity providers). Fires `PageView`, `ViewContent` (per variant), `Lead` (on "Book a Demo").
2. **The conversion is on `app.knowcap.ai` (Hetzner) — a different domain.** This is the #1 thing advertisers get wrong. Two options:
   - **Meta Conversions API (server-side)** firing `CompleteRegistration` from the app backend on successful registration — most reliable, survives ad-blockers/iOS. **Recommended.**
   - Or Pixel on the app's `/register` success page + cross-domain setup. Simpler, leakier.
3. **PostHog — already live.** The `b`/`d` variant tracking ties ad → landing copy → signup. Add a UTM convention so Meta ad set ↔ PostHog ↔ Supabase all reconcile.

**⚠️ Account gap:** `~/.claude/secrets/meta_ads.json` holds only **Ariika** ad accounts (egypt/iraq/saudi) + an Ariika app token. **There is no Knowcap ad account or Pixel yet.** Setup step 0 is: create a Knowcap Pixel + ad account (either standalone, or as an asset under the Ariika Business Manager), then add its IDs to a `knowcap` block in the secret. Do NOT reuse the Ariika pixel — it would pollute Ariika's audiences and attribution.

---

## 7. Budget + targets (in-house, lean start)

| Phase | Daily spend | Duration | Goal |
|---|---|---|---|
| **0. Setup** | $0 | ~1 week | Pixel + CAPI + Knowcap ad account + 1 conversion test |
| **1. Validate** | $30–50 | 2–3 weeks | Find the winning persona×creature; CAC < $50/signup (StratDev's benchmark) |
| **2. Scale winner** | $80–150 | ongoing | Pour budget into the best ad set; retargeting always-on |
| **3. Lookalike** | +$20–40 | after ~40 conversions | Seed LAL from signups + Supabase list |

Benchmarks (from the StratDev plan): **CAC target < $50/free signup**, **4%+ conversion on a dedicated LP** vs ~2% on a generic homepage. MENA CPMs run far below US, so $30–50/day buys real volume here.

---

## 8. Sequenced next actions

1. **[build]** Install Meta Pixel on knowcap.ai (Next.js, beside PostHog). *I can do this — it's a landing PR.*
2. **[build]** Wire `CompleteRegistration` via Conversions API on the app's register flow (Hetzner). *Needs app-repo access + a Meta access token.*
3. **[Hassan]** Create the Knowcap Pixel + ad account (standalone or under Ariika BM); add IDs to `meta_ads.json` under a `knowcap` key.
4. **[build]** Upload the Supabase 32-record list as a Custom Audience seed.
5. **[content]** Produce the Arabic + English hook set (§5) — paste-ready for Ads Manager.
6. **[launch]** Campaign 2 (retargeting) first (cheapest), then Campaign 1 (cold) once Pixel has data.

---

## Source notes
- `knowcap Main/docs/POSITIONING.md` — buyer / anti-buyer / shipped-vs-aspirational matrix
- [`meta-paid-sprint.md`](./meta-paid-sprint.md), [`../strategy/target-segments.md`](../strategy/target-segments.md), [`../strategy/gtm-strategy.md`](../strategy/gtm-strategy.md)
- Landing variant infra: `knowcap-landing` `app/middleware.ts` + `app/components/impeccable/` (PostHog variant `b`/`d`)
- Meta accounts: `~/.claude/secrets/meta_ads.json` (currently Ariika-only — Knowcap account TBD)
