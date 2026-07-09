# Mind-Reading Keyboard — Product Brief

**Working name:** Mind-Reading Keyboard (product is currently a web app; the name describes the ambition, not the v1 form factor)
**Date:** 2026-07-09
**Status:** Decided via founder interview — three forks resolved: form factor, hero interaction, personalization model.

---

## 1. The three locked decisions

These came out of the interview and everything below follows from them:

1. **Form factor:** Mobile-first web app / PWA now; iOS custom keyboard deferred to v2. The keyboard-extension path (60–80 MB memory ceiling, "Allow Full Access" trust barrier, cramped suggestion strip, App Review risk) would consume the entire MVP budget before the core interaction was ever validated.
2. **Hero interaction:** **Stuck-moment assist.** On-demand, cursor-positioned help — not continuous ghost text, not a whole-prompt rewriter. The user pauses mid-sentence, summons help, and gets ranked candidate words, phrasings, and 2–3 "directions this sentence could go."
3. **Personalization:** **Style-profile memory.** A compact, human-readable profile (vocabulary, tone, recurring topics, accepted/rejected suggestions) injected into each LLM call. No raw text retention, no fine-tuning. User can view, edit, and delete the profile.

---

## 2. Problem

People who write prompts for AI tools (and, more broadly, anyone composing careful text on a phone) hit a specific wall: they know *approximately* what they want to say but can't surface the precise word, phrasing, or direction. Existing tools fail them in characteristic ways:

- **iPhone keyboard suggestions** predict the statistically likely next word, not the *intended* one. They optimize for frequency, so they produce generic words that "lead nowhere" — the founder's words. Typing the first letters of a half-remembered word and hoping it appears in a 3-slot strip almost never works.
- **Chat-based "improve my prompt" workflows** require finishing a draft first, context-switching to a meta-conversation, and losing flow. They fix the artifact, not the writer's block.
- **Grammarly/WriteMate-style assistants** correct and rephrase what's already written; they don't help you discover what you haven't written yet.

The canonical failure moment: *"…list your findings in order from the most ________"* — the writer stalls, wanting a context-aware menu of candidate words and candidate directions, and no tool on a phone offers one.

The cost of this gap is concrete for the prompt-writing use case: a vague prompt produces a misaligned AI response, wasting a round trip and tokens. Better articulation up front is directly measurable in fewer retries.

## 3. Target user

**Primary (MVP):** People who regularly compose non-trivial prompts for AI assistants on mobile — the founder is the prototype user. They care about precision, notice when a word is *almost* right, and currently suffer through the copy-out-to-ChatGPT-and-back dance.

**Secondary (later):** Anyone doing deliberate mobile writing — messages that matter, posts, emails — where the stuck-moment problem is identical even if the destination isn't an AI.

Deliberately **not** targeting: casual texters (autocorrect is enough), long-form desktop writers (different form factor, saturated market).

## 4. Value proposition

> When you stall mid-sentence, get context-aware candidates for the exact word, the phrasing, and where the sentence could go — in one tap, without leaving your draft.

The differentiation is *altitude*: keyboards suggest at the word level from local statistics; chatbots operate at the document level after the fact. This product works at the **intention level, mid-flow** — it reads the whole draft plus your style profile and answers "what am I trying to say next?" rather than "what word usually follows this one?"

## 5. Non-goals (v1)

- Not a system-wide keyboard. (v2 candidate, only after the interaction is proven.)
- Not continuous ghost-text prediction. (Latency-critical, expensive, and risks steering thought instead of serving it. Revisit post-MVP.)
- Not a prompt template library or "prompt marketplace."
- Not fine-tuning per user. Style-profile memory delivers most of the felt personalization at a fraction of the cost and risk.
- Not multi-language at launch. English only.

## 6. Skeptic's corner — the honest risks

Stated plainly so we test them instead of discovering them:

1. **The copy/paste tax.** A web composer means the user drafts here, then pastes into ChatGPT/Claude/etc. If that friction outweighs the stuck-moment value, retention dies. Mitigations: one-tap "copy & open [destination]" deep links, PWA share-target so text can be *sent into* the app, and treating time-to-copy as a core metric. This is the biggest existential risk.
2. **"Why not just ask the chatbot?"** The answer must be *flow*: sub-2-second, in-place, cursor-aware help vs. a context switch. If we can't hit the latency budget, the product has no reason to exist.
3. **Suggestion quality is the whole product.** If the "directions" are as generic as the keyboard suggestions we're replacing, we've built a slower version of the thing we criticized. Prompt engineering of the suggestion call is the core IP; it needs an eval set from day one.
4. **Unit economics.** Every summon is an LLM call. At scale, a free tier with unlimited summons bleeds money. MVP: metered free tier, bring-your-own pace, cheap model (small/fast tier, e.g. Haiku-class) for word candidates, and only escalate to a larger model for direction generation if evals demand it.
5. **The "silently evolves" fantasy vs. reality.** The braindump imagined per-user model training. Real per-user fine-tuning on keystroke data is slow, expensive, and a privacy landmine. Style-profile memory is the honest version — and because it's human-readable, it's also a trust feature ("here is everything we know about your writing; edit or delete it").

---

## 7. User journey (MVP happy path)

1. **Arrive.** User opens the PWA (home-screen icon). No signup required for first use; anonymous session with local storage. A single editor screen — no dashboard, no chrome.
2. **Draft.** User types their prompt in a full-screen editor. No suggestions appear uninvited. A subtle "assist" affordance (floating button near the cursor / above the keyboard) is always reachable.
3. **Stall.** Mid-sentence — `…in order from the most` — the user taps **Assist** (or, if enabled in settings, a ~2.5 s typing pause pulses the button; it never auto-opens).
4. **Summon.** In under ~1.5–2 s, a bottom sheet slides up over the keyboard area with three stacked sections:
   - **Words** — 6–10 ranked candidate words/short phrases for the cursor position (`relevant`, `promising`, `commercially viable`, `directly comparable`, …), each a one-tap insert.
   - **Phrasings** — 2–3 completions of the current sentence.
   - **Directions** — 2–3 one-line "where this could go next" cards (e.g., *"…then compare their pricing models"*, *"…and identify the gap none of them address"*), each expandable into an inserted sentence.
5. **Steer (optional).** A one-line input at the top of the sheet: the user types 2–3 guiding words ("something like impactful but stronger") and candidates re-rank. This is the braindump's "write a few guiding words" wish, made explicit.
6. **Accept/reject.** Tap inserts at the cursor and dismisses the sheet; swipe-down dismisses. Both signals feed the style profile (accepted vocabulary, rejected genericisms).
7. **Ship.** A **Copy** action copies the finished prompt; optional deep-link buttons open the user's AI app of choice. Draft auto-saves locally.
8. **Return.** Next session, suggestions are visibly more "them" — the profile has learned they prefer `precise` over `good`, that they write about product research, that they reject hedging words. Settings exposes the profile as editable text.

**Journey KPIs:** time from summon → insert (<10 s), acceptance rate of at least one suggestion per summon (>40% target), weekly return rate, time-to-copy per draft.

## 8. Architecture sketch

```
┌────────────────────────── Client (PWA) ──────────────────────────┐
│  Editor (contenteditable/textarea + cursor tracking)             │
│  Assist sheet UI (words / phrasings / directions / steer input)  │
│  Local draft store (IndexedDB) — drafts never required server-side│
│  Signal collector (accept/reject/steer events)                   │
└───────────────┬──────────────────────────────────────────────────┘
                │ HTTPS: {draft text, cursor offset, steer hint,
                │         style profile}  — per summon, not per key
┌───────────────▼──────────── Backend (thin) ──────────────────────┐
│  /assist endpoint                                                │
│   1. Build prompt: system template + style profile + draft with  │
│      cursor marker + steer hint                                  │
│   2. Single structured LLM call (JSON: words[], phrasings[],     │
│      directions[]) — small/fast model tier, streaming            │
│   3. Return; log NOTHING of the draft body (metadata only)       │
│  /profile endpoint (CRUD on style profile)                       │
│  Profile updater: batch job / on-summon incremental update from  │
│   accept/reject signals → rewrites compact profile via LLM       │
│  Auth: anonymous device token → optional account for sync        │
│  Rate limiting + usage metering                                  │
└───────────────┬──────────────────────────────────────────────────┘
                │
        ┌───────▼────────┐        ┌──────────────────────┐
        │  LLM API       │        │  DB: profiles, usage │
        │  (fast tier;   │        │  counters, accounts. │
        │  escalate for  │        │  NO draft text.      │
        │  directions if │        └──────────────────────┘
        │  evals demand) │
        └────────────────┘
```

**Key architectural choices:**
- **One structured call per summon**, not three. Words/phrasings/directions come back as one JSON payload; stream so the Words section renders first (perceived latency win).
- **Drafts are client-resident.** The server sees draft text transiently per request and does not persist it. This is both the privacy story and a cost saver.
- **Style profile is a document, not a model.** A few hundred tokens of structured text, versioned, injected verbatim. Updating it is itself a cheap LLM call over recent accept/reject events — no training pipeline.
- **Latency budget:** summon → first words visible ≤ 1.5 s p50, ≤ 3 s p95. Fast-tier model, small max_tokens, streamed JSON, edge deployment of the thin backend.
- **v2 keyboard path stays open:** the /assist contract (text + cursor + profile → structured suggestions) is exactly what an iOS keyboard extension would call. Nothing in v1 architecture blocks v2.

## 9. Privacy & security risks

| Risk | Severity | Mitigation |
|---|---|---|
| Drafts contain sensitive content (business ideas, personal matters, credentials pasted into prompts) | High | No server-side draft persistence; metadata-only logging; TLS; document the LLM provider's retention terms and pick zero-retention API options |
| Style profile becomes a behavioral dossier | Medium | Keep it minimal and human-readable; in-app view/edit/delete; hard-delete on request; never use for anything but suggestion calls |
| LLM provider data handling | Medium | Zero-retention/enterprise API tier; name the provider in the privacy policy; no training on user data |
| Anonymous device tokens linkable across sessions | Low-Med | Tokens rotate on request; "clear everything" control wipes local + server profile |
| Prompt-injection via draft text (draft content manipulating the assist call) | Low-Med | Treat draft as data: delimit it, instruct the model to only produce suggestions, validate the JSON schema of responses, never execute/act on draft content |
| XSS / clipboard abuse in a text-centric PWA | Medium | Sanitize all rendered suggestion content; CSP; suggestions are plain text only |
| Future keyboard version inherits "keylogger" perception | High (v2) | Solved reputationally by v1's provable no-retention design; keep that record clean |
| Payment/abuse of metered LLM calls | Medium | Per-device and per-account rate limits; anomaly detection on usage counters |

## 10. Edge cases

- **Cursor mid-word or mid-token** — snap context boundary to word edges; suggest completions of the partial word as a distinct candidate type.
- **Empty or near-empty draft** — assist degrades to "starter directions" mode ("what are you trying to get the AI to do?") instead of returning nonsense.
- **Very long drafts (>model context or >cost budget)** — send a window: full last N sentences + an auto-summary of the rest; never silently truncate the beginning without summarizing.
- **Non-prompt text** (user drafts an email) — must still work; the system template detects intent rather than assuming "this is an AI prompt."
- **Offline / flaky mobile network** — queue nothing; fail fast with a clear retry affordance; drafts are safe locally regardless.
- **Steer hint contradicts draft context** — steer wins; it's the user's explicit intent.
- **Multilingual or code-mixed drafts** — out of scope v1; detect and show a graceful "English only for now" note rather than garbage suggestions.
- **Suggestion == what user already wrote elsewhere in draft** — dedupe against draft text before rendering.
- **Rapid repeat summons** — debounce; cancel in-flight request when a new one supersedes it.
- **iOS PWA quirks** — keyboard viewport jumps, `visualViewport` handling for the bottom sheet, share-target limitations on iOS Safari; test on real devices early since the entire UX lives above the keyboard.
- **User pastes secrets into a draft then summons** — unavoidable in principle; mitigated by no-retention design; consider client-side heuristic warning for obvious key/token patterns before sending.

## 11. Assumptions (explicit, to be tested)

1. The stuck moment is frequent and painful enough that users will *reach for a separate app* to draft in. (Riskiest assumption — the copy/paste tax.)
2. A fast-tier LLM with good prompting produces suggestions meaningfully better than keyboard n-gram predictions at the word level, not just the idea level.
3. Sub-2-second p50 latency is achievable with a streamed structured call on mobile networks.
4. Style-profile injection produces *noticeable* personalization within ~a week of regular use.
5. Prompt-crafters are an addressable early market reachable without paid acquisition (AI-tool communities, the founder's own network).
6. Users will tolerate a metered free tier if each summon feels high-value.
7. The /assist API contract will transfer to an iOS keyboard extension in v2 without redesign.

## 12. MVP scope

**In (build this, nothing else):**
- Mobile-first PWA: single editor screen, local draft autosave, installable.
- Assist summon: manual button + optional pause-pulse; bottom sheet with **Words / Phrasings / Directions**; steer input; one-tap insert at cursor.
- One structured, streamed LLM call per summon; fast-tier model; strict JSON schema.
- Style profile v1: accept/reject/steer signal capture → compact profile → injected into calls; viewable/editable/deletable in settings.
- Copy-out flow: copy button + share sheet; PWA share-target for text coming *in*.
- Anonymous device auth; metered free tier (e.g. 30 summons/day) with rate limiting.
- Metrics: summon latency, acceptance rate, time-to-copy, weekly retention. Plus a ~50-case suggestion-quality eval set (real stuck moments, starting with the founder's own) run against every prompt-template change.

**Out (explicitly deferred):**
- iOS custom keyboard (v2, gated on MVP acceptance-rate evidence).
- Continuous ghost-text prediction.
- Whole-prompt optimizer pass (natural v1.1 — same context pipeline, one more button).
- Accounts/sync, payments, teams, template libraries, multi-language, Android-specific work beyond responsive PWA.

**MVP success gate (decide keyboard investment against these):**
- ≥40% of summons result in an insert.
- ≥30% of week-1 users return in week 2.
- p50 summon latency ≤ 2 s on real mobile networks.
- Founder dogfood verdict: reaches for this instead of the notes app when crafting real prompts.
