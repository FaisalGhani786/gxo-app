# Client site playbook: the gxoeditz build, reusable

Two parts:
1. **The prompt.** Fill in the `[BRACKETS]` and paste it into a new Claude Code session that has a fresh, empty GitHub repo attached.
2. **The animation catalogue.** Every motion effect on the gxo site, with the exact timings and easing, so you can ask for any of them by name.

---

## Part 1: The prompt

```
Build a complete website for [CLIENT NAME], a [WHAT THEY DO, e.g. "short-form video editor"].
Brand assets attached: [LOGO / AVATAR], [BANNER]. Pull the palette and style from them.
Work only in the repo [GITHUB REPO]. Don't touch any other project.

WHAT THE SITE DOES
- Public site where clients can watch demos of [THEIR WORK], buy [COURSES / PRODUCTS],
  book paid 1-1 sessions, email [CLIENT] and message them on WhatsApp.
- Offer: [LIST PRODUCTS]. Suggest current UK market prices if I haven't set them.
  Seed 3 courses + 3 session lengths, one "most popular" in each, with bundles
  (a higher tier includes the lower ones).
- [OPTIONAL] Team applications: applicants must confirm they use [REQUIRED TOOLS].
  Approved members / paying tiers get a private [DISCORD / COMMUNITY] invite.
- Client accounts: dashboard, my courses with lesson progress, my bookings
  (cancel), my orders, profile.
- Admin area: overview stats, clients (detail page), bookings (confirm / complete /
  cancel), orders (mark paid / refund), packages & lessons editor, applications
  (approve / reject), showcase manager (paste YouTube Shorts / TikTok / Instagram links),
  site settings (email, WhatsApp, Discord invite, availability hours, socials).

STACK (no other third-party services)
- Next.js (latest, App Router, TypeScript). Read node_modules/next/dist/docs before
  writing code, because the APIs differ from older versions.
- Supabase for the database AND all auth (email + password, magic link, password reset).
  Row Level Security on every table. Anything privileged (create order, book a slot,
  fulfil an order, reveal the Discord invite) goes through SECURITY DEFINER functions.
  Schema lives in supabase/migrations/.
- Hosting on Vercel. GitHub is the source of truth: pushes deploy automatically,
  and a GitHub Action applies new migrations to Supabase when they reach main.
- Payments: Stripe Checkout through plain REST + a verified webhook, but OPTIONAL.
  Without Stripe keys, orders stay "pending" and the admin marks them paid.
- Booking emails via mailto: links and chat via wa.me links. No email provider.
- Animation: the `motion` library (motion/react). Respect prefers-reduced-motion everywhere.
- CI: lint + typecheck + build on every push.

LOOK & FEEL
- Modern, simple, mostly monochrome (white / near-black), one accent colour [ACCENT],
  big bold display type (Outfit), clean body (Geist), mono labels (Geist Mono).
- Motion graphics that feel like [THEIR CRAFT], e.g. for an editor: timelines,
  playheads, REC dots, timecode, clips snapping in.
- Landing page sections: hero, scrolling skills marquee, showcase of their latest
  [SHORTS / WORK], how it works, pricing (Courses / 1-1 toggle), team / community,
  FAQ, final call to action. Mobile first.

LANDING INTRO
- A one-per-visit cinematic intro on the home page (~4.4s) themed on [THEIR CRAFT]:
  countdown leader 3-2-1 → rapid "action cut" words [WORDS] with speed lines and
  screen shake → an editing timeline with clips springing in and a playhead sweep →
  a logo slam with a white flash → the screen is cut open by a red razor line and
  the two halves split away to reveal the site.
- Click, the Skip button or Esc skips it. It plays only once per browser session,
  never for reduced-motion users, and never flashes on repeat visits (hide it with an
  inline script before first paint).
- The hero entrance animation replays after the intro finishes.

DELIVERY
- Commit and push to [BRANCH]. Tell me exactly what I need to click in Supabase,
  Vercel and GitHub (env vars, auth redirect URLs, making myself admin, secrets).
- Flag anything you had to invent (refund policy, prices, copy) so I can check it.
```

**Tips when you reuse it**
- Swap the intro's theme for the client's craft. A photographer could get a shutter / aperture iris, focus pull and flash. A music producer could get a waveform, BPM counter and drop. A barber could get a clipper sweep and before/after wipe.
- Keep the stack paragraph as it is. It's what makes "all auth in Supabase, no other tools" work.
- Change the prices and the WhatsApp number in Admin → Settings, not in the code.

---

## Part 2: Every animation on the gxo site

**Library:** `motion/react`, wrapped in `<MotionConfig reducedMotion="user">`. Anyone with "reduce motion" switched on gets fades only.

**House easing:** `cubic-bezier(0.2, 0.8, 0.2, 1)`. It's a fast-out, soft-landing curve, and almost every entrance uses it, which is why the site feels consistent.

### A. Landing intro (`components/Intro.tsx`): 4.4 seconds, once per visit

| Time | Phase | What happens | Technique |
|---|---|---|---|
| 0s | Letterbox | Black cinema bars slide in from the top and bottom | `y: -100% → 0`, 0.4s easeOut |
| 0s, whole intro | Viewfinder HUD | Blinking red **● REC**, "4K · 60FPS · SHUTTER 1/120", a live **timecode** counting frames, four corner brackets | Opacity loop 1→0.2→1 every 0.8s; timecode via `requestAnimationFrame` (not React state, so it stays smooth) |
| 0–1.0s | **Countdown leader** 3·2·1 | Old film-leader circle: a ring, a crosshair and a conic-gradient **radar sweep** spinning once per number | Sweep `rotate: 360` in 0.33s linear, looping; each number **punches in** (scale 1.6→1, 0.16s) and shrinks out; the whole leader zooms out (scale 1.4 + fade) on exit |
| 1.0–2.15s | **Action cuts** | The words CUT / ZOOM / SHAKE / SFX / DROP slam in every 0.23s, alternating black and white backgrounds (strobe) | Each cut: **zoom punch** scale 1.35→1, plus **camera shake** with x keyframes `[0,-18,14,-8,5,0]` and y `[0,10,-12,6,-3,0]` over 0.22s |
| | | Behind every word, **speed lines** burst out from the centre | 28 SVG radial lines, scale 0.4→1.5 and fade out over 0.3s |
| | | **RGB split / chromatic aberration** on the words | CSS `text-shadow: 6px 0 red, -6px 0 cyan`, heavy italic, tight letter-spacing |
| 2.15–2.95s | **Editing timeline** | Six clips fly in alternately from left and right and **snap** into a track; an audio waveform draws across; a red **playhead** sweeps the whole timeline | Clips: spring (stiffness 520, damping 26), staggered 0.05s; waveform `scaleX 0→1`; playhead `left 0→100%` in 0.65s with ease `[0.6,0,0.3,1]`; caption "✂ RAZOR · RIPPLE DELETE · RENDER" fades up |
| 2.95–3.75s | **Logo slam** | "gxoeditz!" crashes in from huge and blurred, a **white flash frame** fires and the camera shakes | Logo: scale 2.6→1, blur 18px→0, 0.22s, ease `[0.2,0.9,0.2,1]`; flash: white overlay opacity 0.9→0; shake keyframes; tagline **letter-spacing collapses** 0.6em→0.25em as it fades in |
| 3.75–4.4s | **Razor split reveal** | A glowing red line slices across the middle of the screen, then the top and bottom halves slide apart to reveal the site | Slit: `scaleX 0→1` from the left with a red glow; panels `y: ±100%`, 0.6s, ease `[0.7,0,0.2,1]` (slow start, fast finish, like a door) |
| After | Hand-off | The hero's own entrance **replays** so the visitor sees it | The intro fires a `gxo:intro-done` event and the hero re-mounts with a new `key` |

**Plumbing that makes it feel professional**
- It covers the very first paint because it sits first in `<body>` in the root layout and only mounts on `/`.
- An inline script runs before paint and sets `html[data-intro="skip"]` for repeat visits and reduced-motion users, so it never flashes.
- Page scroll is locked while it plays. Click, the Skip button or Esc skips straight to the split reveal.

### B. Hero (`components/Hero.tsx`)

| Effect | Details |
|---|---|
| **Per-letter title reveal** | Each letter of the name rises 60%, un-blurs 12px→0 and fades in, staggered 0.05s per letter, 0.8s each |
| **Scroll-linked title shrink** | Title scales 1→0.92 over the first 25% of the page scroll |
| **Floating app tiles** | 7 rounded icon tiles (scissors, play, wave, layers, type, film, sparkle) like the brand banner. **Entrance:** spin-in from double their tilt, scale 0.6→1, staggered. **Idle:** each bobs 12px and tilts 4° on its own 6–9s loop, so they never move together. **Parallax:** each moves up at its own depth (60–180px) as you scroll. On mobile they're smaller and fainter |
| **Staggered copy** | Eyebrow (0s) → title (0.15s) → paragraph (0.6s) → buttons (0.75s), each a 16px rise and fade |
| **Mini editing timeline** | Glides up at 0.9s. Labelled clips (HOOK / WATCH THIS / WAIT… / FOLLOW ✦) **grow in from the left** (`scaleX 0→1`, origin left), staggered. Video clips follow, a striped audio track sits underneath, and a red **playhead loops** across every 7s. Header shows ● REC, SEQ_01 · 1080×1920 · 30fps and a timecode |

### C. Scroll and section effects

| Effect | Where | Details |
|---|---|---|
| **Blur-up reveal** | Every section (`Reveal.tsx`) | Fades in, rises 28px and un-blurs 6px→0 the first time it scrolls into view (once only, triggers 60px early), 0.7s house ease, optional stagger delay |
| **Infinite marquee** | Skills strip | Two copies of the word list scroll `x 0→-50%` over 30s linear, looping forever, with ✦ separators |
| **Showcase cards** | Shorts grid | Rise in 50px, staggered 0.08s across each row of 4. **Hover:** the thumbnail zooms 1.02→1.07 and the play button grows 1.1×. Click swaps the thumbnail for the embedded video. Empty placeholders show a **pulsing** play icon (scale 1→1.15→1, offset per card) |
| **Pricing toggle** | Courses / 1-1 switch | The black pill **slides** between options using a shared `layoutId` (spring, bounce 0.2). The card grid cross-fades (old set lifts out, new set rises in) and each card staggers 0.08s |
| **Card lift** | Pricing cards | Hover: rises 6px and gains a soft shadow |
| **FAQ accordion** | FAQ | Answers expand height 0→auto with a fade, 0.35s; the + icon rotates into a ×  |

### D. Micro-interactions (pure CSS)

| Effect | Details |
|---|---|
| Button lift | Hover: up 2px plus a shadow; press: back down |
| Nav underline | Underline grows from left to right on hover (`::after` right 100%→0) |
| Frosted sticky header | `backdrop-filter: blur(14px) saturate(1.6)`; gains a border line once you scroll |
| Form focus | Inputs animate their border and focus ring |
| Booking picker | Day and time chips animate border and fill on hover and select |

### E. Design tokens behind it

- **Colours:** white `#fff`, ink `#0a0a0a`, muted `#6e6e6e`, line `#e7e7e7`, REC red `#ff3b30` (the only accent: playheads, REC dots, razor), WhatsApp green on the WA button.
- **Type:** Outfit (display, weight 800–900, tight tracking), Geist (body), Geist Mono (uppercase labels and HUD text).
- **Shape:** 22px card radius, pill buttons, soft layered shadow.

### Names to use when you ask for these elsewhere
countdown leader · radar sweep · zoom punch · camera shake · strobe cut · speed lines · RGB split / chromatic aberration · spring snap · playhead sweep · logo slam · flash frame · letter-spacing collapse · razor / slit reveal · split-panel wipe · letterbox bars · viewfinder HUD · live timecode · per-letter blur reveal · scroll-linked scale · parallax layers · idle float / bob · staggered entrance · blur-up scroll reveal · infinite marquee · shared-layout pill slide · cross-fade tab switch · hover zoom · card lift · height accordion · underline grow · frosted glass header
