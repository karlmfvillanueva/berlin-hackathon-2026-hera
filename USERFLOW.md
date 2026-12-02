# USERFLOW.md

_Generated 2026-04-26. Walks the user from the landing page (`/`) to the moment Argus's USP lands — the agent's opinions made visible, defended, and rendered as video._

## The USP in one sentence

> Most "AI video" tools jump from prompt to pixel. **Argus has opinions** — about the hook, the guest, the angle, the pacing — and shows the host every choice it made and why, alongside the finished film. The video is the proof. The reasoning is the product.

The product flow is a slow reveal of that promise. Each screen ratchets the user closer to seeing the agent *commit*, *defend*, and *deliver*.

---

## Stage 0 — `/` Landing page

The marketing funnel; the user is still deciding whether to trust this.

**Section 1 · Hero** (`frontend/src/components/landing/Hero.tsx`)
- Headline: *"Listings that move, opinions included."* — the rotating-word riff (`opinions / taste / an angle, included`) hammers the USP from the first second.
- Sub-copy: *"Drop an Airbnb URL. Our agent watches the photos, reads the reviews, finds your guest, and directs a 30-second short film about your place — with a stance on what to show first."*
- Right column: a smartphone mockup auto-plays `argus-hero.mp4` so the user *sees* a finished 9:16 short before they read another line.
- Primary CTA: `UrlField` lets the user paste a URL right from the hero. Submit → `/app?url=<encoded>` (the deep-link is consumed by `AgentApp.tsx`'s `useEffect` on mount via `searchParams.get("url")`).

**Section 2 · Opinions** (`frontend/src/components/landing/Opinions.tsx`)
- Eyebrow: *"The agent has opinions."*
- Three cards rendered from a real `AgentDecision` (`frontend/src/data/hero-decision.json`):
  - **The hook** — what the agent picked as the opening line, with its angle as the rationale.
  - **The guest** — the persona the agent classified, with `why_it_wins`.
  - **The pacing** — the timeline shape, defended in 1-2 sentences.
- This is the first preview of the rationale rail the user will see live in their own run.

**Section 3 · Watch** — full demo film, not just a hero loop.
**Section 4 · Pipeline** — the 5-pass diagram (Scrape · Read · See · Decide · Render).
**Section 5 · CTA** — second URL field, identical deep-link contract.

**Hand-off:** any URL submission → `/app?url=...` → auth gate.

---

## Stage 1 — Auth gate

`frontend/src/router.tsx` wraps `/app` and `/dashboard*` in `<ProtectedRoute>`.
- No Supabase session → redirect to `/login`.
- After sign-in (`/login` or `/signup`), the deep-link param survives the round-trip and the agent flow auto-starts.
- Dev environments with `REQUIRE_AUTH=false` short-circuit the gate (`backend/src/auth.py:current_user`).

The user is now a known identity. From here onward, anything they generate is persisted to their library.

---

## Stage 2 — `/app` idle screen

The single-screen agent app (`frontend/src/pages/AgentApp.tsx`) holds an `AppState` state machine:

```
idle → preparing → storyboard → starting → generating → done
                                                       ↘ error
```

**What the user sees on `idle`:**
- H1: *"Turn an Airbnb listing into a 15-second video."*
- Sub: *"Pick a demo listing. The agent picks the hook, the angle, and the pacing."* (or *"Paste a link…"* for team members in custom-URL mode)
- Below: either `<DemoListingPicker>` (3 fixture cards: Kreuzberg loft + 2 numbered properties) or `<UrlInput>` (free text + outpaint toggle, team-only).
- A `DemoModeToggle` pill flips between the two — but only renders for users on the `team_members` allowlist (`backend/src/main.py:_is_team_member`). Everyone else is pinned to demo cards so the demo can't break on a missing/blocked Airbnb URL.

**The user does:** picks a card or pastes a URL → clicks Render.

**What happens:** `handleGenerate(url)` optimistically flips state to `preparing` and fires `POST /api/listing` (`frontend/src/api/client.ts:postListing`).

---

## Stage 3 — `preparing` (Phase 1 in flight, ~10–20s)

This is the first place the *opinions* promise has to feel real.

`PreparingScreen` (`AgentApp.tsx:542`) shows a vertical checklist that ticks through 5 honest stages every 3.5s:
1. Reading the listing…
2. Watching the photos…
3. Parsing the reviews…
4. Finding your guest…
5. Drafting the storyboard…

Behind the scenes, `backend/src/agent/orchestrator.py:run_storyboard_plan` is running:
- ICP classifier + Location enrichment + Reviews evaluation in parallel (`ThreadPoolExecutor(max_workers=3)`)
- Then `derive_visual_system` + the suggestion layer (`_suggest_phase1_extras`)

The pacing is decoupled from the actual backend (no progress events) but the labels match what is genuinely happening, so the trust contract holds.

---

## Stage 4 — `storyboard` · **First USP moment**

This is the screen where the USP stops being a promise and becomes a thing the user can see, touch, and override.

`frontend/src/components/Storyboard.tsx` renders:

**Header**
- Eyebrow: *"Storyboard plan · ready"*
- H2: *"Approve, or steer it."*
- Sub: *"… The agent committed to a direction below. Change anything you want, then render — takes ~3 minutes."*

The word **committed** is doing the work. The agent didn't ask the user to write a prompt — it made a call.

**Four committed decisions, each with the agent's pick already selected:**

| Section | What the agent committed to | What the user can do |
|---|---|---|
| **Output language** | `de` / `en` / `es` (heuristic detection from listing copy) | Click to override; pre-selected pill is labeled `suggested` |
| **Tone preset** | `luxury` · `family` · `urban` · `cozy` (mapped from the classified persona) | Tap a different card; each card carries the agent's one-line rationale |
| **Emphasis** | Top 8 chips scored from amenities + landmarks + review themes, each tagged with its source | Click to cycle: ↑ feature · ↓ downplay · neutral |
| **Opening hook** | "Auto" + up to 3 candidate hooks (amenity / location / review-quote), each with a 1-sentence defense | Pick a card; "Auto" hands the call back to the Strategic Opinion Agent at render time |

**Override accounting** — top of the page shows `<n> changes from defaults` + a `Reset to agent defaults` button. Every override is visible. The user is collaborating, not commanding.

**Sticky footer CTA:** `Render with these choices · ~3 min`.

> **Why this is the USP moment:** the user has just seen the agent take 4 different stances with rationale they can read. They haven't even seen the video yet. The product has already done something every other AI-video tool refuses to do — *show its work before the render*.

**The user does:** accepts as-is, or steers, then clicks Render.

**What happens:** `handleRender()` flips to `starting`, fires `POST /api/generate` with `{ listing, phase1, overrides }`. Phase 2 begins.

---

## Stage 5 — `starting` / `generating` (Phase 2, ~60–90s)

Same UI for both states. Backend runs photo analysis → 3 prompt candidates + judge → submits to Hera.

`AgentApp.tsx:449` renders:
- H2: *"Generating your video."*
- Sub: *"Our agent is making editorial calls. Hang tight — usually 60–90 seconds."*
- A 4-step horizontal `<StepIndicator>`: **Analyze · Draft · Render · Finalize**.
  - Mapping is timer-based, not progress-event-based: Analyze ~1s, Draft ~5s, Render through ~75s, Finalize last few seconds.
- The frontend polls `GET /api/videos/{video_id}` every 5 seconds (`POLL_INTERVAL_MS = 5000`), backed off after 3 minutes (`POLL_TIMEOUT_MS`).

A failure here flips state to `error` with the message Hera returned. A success transitions straight to `done` and writes `videos.video_url` server-side via `POST /api/videos/{id}/finalize` so reloads keep the result.

---

## Stage 6 — `done` · **Second USP moment**

`AgentApp.tsx:469` renders a two-column layout:

**Left column — the video**
- `<VideoPlayer fileUrl=... caption=decision.hook>` — the 9:16 MP4 plays inline, with the agent's chosen hook as the caption. **The user sees the headline they read on the storyboard screen as actual on-screen copy in the rendered film.** The promise lands.
- Action row: Download · Regenerate · Share (copies `file_url` to clipboard).
- `<PublishCard>` — one-click YouTube Shorts upload via `<PublishButton>`. If YouTube isn't connected, `<ConnectYouTubeBadge>` swaps in.

**Right column — `<RationaleRail decision={decision} />`** (`frontend/src/components/RationaleRail.tsx`)

This is the proof rail. Five cards stacked top to bottom:

1. **Vibes** — chips parsed from `decision.vibes` (`minimalist · industrial · greenery · rooftop`).
2. **Hook · Pacing · Angle · Background** — four cards, each one sentence, each defending one editorial axis.
3. **Beliefs Applied** — pill list of the seed-belief rule keys that fired (`hook_with_hero_shot`, `cta_at_end`, `social_proof_before_cta`, `couples_framing_first`, …) plus the user's overrides tagged inline. The agent is naming its priors.
4. **Editorial Judge** (collapsed `<details>`) — the winning brief's aggregate score, the judge's 1–3 sentence rationale, and per-brief weakness notes for the two losers. The user can see *why this draft beat the other two*.
5. **Agent Insights** (collapsed) — ICP persona + fit score, visual system music + transitions, the chosen review quote, the photo-strategy one-liner.
6. **Full Rationale** (collapsed) — the raw Hera prompt that was rendered. No black box.

> **Why this is the USP moment:** every other tool would stop at "here's your video." Argus stops at "here's your video, and here are 12 decisions we made to produce it, ranked, scored, defended, and labelled with which of our editorial rules fired." The user can read every choice the system made, agree or disagree, and regenerate. The reasoning *is* the product.

**Auto-redirect:** as soon as `done` lands, the route navigates to `/dashboard/v/{internalVideoId}?just_made=1` so the same video is in the user's library on reload.

---

## Where the USP actually lands

The flow is built so the user encounters the USP three times, each time with sharper proof:

| Screen | Form of proof |
|---|---|
| `/` Hero + Opinions | "Trust us — we have opinions." Three cards from a previous run. |
| `/app` Storyboard | "Here are 4 opinions about *your* listing, before any render. Override or accept." |
| `/app` Done | "Here is the rendered film *and* the full rationale rail — every decision, every belief, every score." |

A user who only watches the demo on the landing page hasn't experienced the USP — they've experienced the marketing of the USP. The USP is delivered on the **storyboard screen** (the agent commits) and **completed on the done screen** (the agent ships, and shows its work). Everything else in the codebase exists to make those two screens believable.
