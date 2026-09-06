# The Gringo AI 🔧

**Blue-collar AI. Built in the trenches, shipped to production.**

I spent over a decade keeping production lines alive — wrenches, paper
logs, 2am breakdowns, software that was clearly built by people who never
set foot on a plant floor. Now I build the tools I wish I'd had, with an
AI team working alongside one stubborn maintenance guy.

Everything below is live, in production, run by one founder.

---

## The products

### 🔧 [ChatterFix](https://chatterfix.com) — the CMMS technicians actually want to use
Voice-first work orders (speak it, it's logged), preventive maintenance
that schedules itself, asset history in a technician's pocket, dashboards
managers trust because the data comes from the floor — not from memory.

### 🎙️ [MakerVox](https://makervox.com) — AI content for founders running multiple products
Tell it about your products once. It writes platform-tuned posts in your
voice, paints the image, renders a 30-second cinematic reel on a GPU in
~90 seconds, and publishes with one click — or on a schedule. MakerVox
runs the social presence for every product on this page.

### 🔮 [Aethera](https://aethera.live) — your daily reading
Daily tarot and astrology readings with cinematic AI-crafted visuals and
narrated personal video readings. The quietest product in the stable and
the stickiest.

### 🏭 LineSmart — training for the production floor
Line-side training built for manufacturing — skills matrices and learning
paths for the people who actually run the machines. In production with
real crews.

---

## How this gets built

One founder + an AI team (Claude, GPT, Gemini, Grok) shipping like a
company: FastAPI · Next.js · Firebase/Firestore · GCP · Cloud Run GPU
workers · and a healthy distrust of anything that hasn't been verified
in production.

## Why most of this is private

These are commercial products with real users, so the product repos stay
closed. Two things are open instead:

- **[agent-guardrails](https://github.com/TheGringo-ai/agent-guardrails)** — MIT.
  A `PreToolUse` hook that blocks an AI coding agent's dangerous tool calls
  *before* they run, instead of hoping it remembers the rule. Includes the rules
  format, shadow mode, and the postmortem from getting it wrong the first time.
- **The contribution graph below** — the daily record. This is what building and
  operating four production products, alone, actually looks like.

**Home base:** [thegringo.ai](https://thegringo.ai)
