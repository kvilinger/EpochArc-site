# EA-014 Discover & Screen Report (`2026-12-13` to `2026-12-21 UTC`)

- **Run ID (planned)**: `latest-data-full-2026-12-21`
- **Generated UTC**: `2026-12-21T14:46:00Z`
- **Canonical Baseline**: `a2033b2c03512b724225766f6a7ccdf779315f81` (309 published events, 932 sources, 6 arcs, 4 directions)
- **Window**: `2026-12-13` to `2026-12-21 UTC`

## 1. Six Core Channels Coverage

| Channel | Status | Window Covered | Result Summary |
|---|---|---|---|
| `hf-papers` | `partial` | `false` | 10 HTTP 200 requests (snapshot + `2026-12-13`..`2026-12-21`), **259 unique papers** archived in `discovery/hf-papers.json`. |
| `hacker-news` | `partial` | `false` | Firebase top-30 + Algolia HN (`created_at_i > 2026-12-13T00:00Z`, `points > 100`): **350 stories**, **101 AI-filtered** archived in `discovery/hacker-news.json`. |
| `reddit-search` | `partial` | `false` | Scoped web search over `r/LocalLLaMA`, `r/MachineLearning`, `r/singularity` (surfaced DeepSeek-V4.1-Flash-1214 local quantization wave & Anthropic pretraining-block backlash). |
| `x-search` | `partial` | `false` | Scoped web search over OpenAI, Anthropic, Google DeepMind, DeepSeek, Meta announcements Dec 14–21 (initial strict `site:x.com` returned empty; retried with `"x.com"` query). |
| `import-ai` | `complete` | `true` | 5 latest untruncated issues via Gmail IMAP (`discovery/import-ai.txt`); latest delivered issue is #484 (Mon 7 Dec 2026 — no Dec 14/21 issue arrived by capture cutoff). |
| `the-batch` | `complete` | `true` | 5 latest untruncated issues via Gmail IMAP (`discovery/the-batch.txt`); latest delivered issue is Thu 3 Dec 2026 (no Dec 10/17 issue arrived by capture cutoff). |

Plus 6-category web sweeps (`capability`, `product`, `commerce`, `governance`, `safety`, `society`) covering Dec 13–21, 2026.

## 2. Screened `confirm`-Priority Candidates (26 Candidates across all 6 Categories)

| # | Date | Cat | Score | Candidate Summary | Potential L2 / Notes |
|---|---|---|---:|---|---|
| C01 | 2026-12-15 | `capability` | 10 | MIT Andrew Sutherland independently verifies 41+ obfuscated Lean 4 theorems (14.58M lines) from Alpöge–Anon–Claude across 8 kernels | **Potential `L2-CAPABILITY`**; resolves EA-013 `C04` hold |
| C02 | 2026-12-17 | `capability` | 9 | Anthropic launches **Claude Conjectures** (270 curated biology hypotheses) + \$100M wet-lab grant program | L1 |
| C03 | 2026-12-21 | `capability` | 9 | OpenAI announces invite-only **Voyager** frontier access program & unreleased **GPT-Ada** (CPU core design & physics research) | L1 |
| C04 | 2026-12-18 | `capability` | 8 | Anthropic open-sources **Rattle**, a Rust-like formally verified language for AI coding agents (with 3 community parser bugs disclosed same day) | L1 |
| C05 | 2026-12-15 | `capability` | 9 | comma.ai ships **openpilot 1.0** exiting 10-year beta with RL world-model end-to-end driving | L1 |
| C06 | 2026-12-14 | `product` | 10 | **DeepSeek-V4.1-Flash-1214** MIT open-weight release (parallel tool calling, computer use, 1M context, +12 on AA Coding Agent Index) | L1 (verify AA independent scores) |
| C07 | 2026-12-14 | `product` | 9 | OpenAI launches **Skydive** real-time video-stream desktop computer use on Mac & Windows (17–26x faster) | L1 |
| C08 | 2026-12-17 | `product` | 9 | Mistral AI & NVIDIA release **Mistral 5 Nano** (95B/7B) & **Mistral 5 Flash** (422B/24B) 1M-context open weights | L1 |
| C09 | 2026-12-18 | `product` | 9 | Meta releases Apache 2.0 **Muse Glimmer 1.5 (30B)** dense multimodal video/1M-context local model | L1 |
| C10 | 2026-12-18 | `product` | 9 | Google DeepMind launches **Gemini Helium** fast efficiency frontier model (1M context, configurable thinking) | L1 |
| C11 | 2026-12-15 | `product` | 8 | Google launches **Gemini Decision 2** (prefill decision API) & **Lyria 4** music co-production GA | Suggest split into **C11a** & **C11b** |
| C12 | 2026-12-16 | `product` | 8 | Real-time voice/video & agent upgrades: OpenAI **GPT-Live-1.2** (Dec 18) & Google **Gemini Agent / Gemini Live Duplex 1** (Dec 14–16) | Suggest split **C12a** / **C12b** or pick flagship |
| C13 | 2026-12-16 | `governance` | 10 | **Google agrees to record \$1B FTC COPPA settlement**, reversing policy to let schools/parents select AI-free "Google Search Web mode" | **Strong `L2-GOVERNANCE`** (follows EA-013 C24) |
| C14 | 2026-12-20 | `governance` | 10 | **U.S. Senate unanimously passes Export Controls Modernization Act of 2026 (S. 6088)** bundling Chip Security / AI Overwatch / MATCH Acts | Check House/signing status for L1 vs L2 |
| C15 | 2026-12-17 | `governance` | 8 | UK Government publishes 10-year **"Hope for Britain"** plan (Trusted AI sovereignty, domestic chip/DC clusters, policing AI register, AI jobs compact) | L1 (strategy/proposed) |
| C16 | 2026-12-15 | `governance` | 8 | **G20 Miami Leaders' Summit** adopts non-binding *Doral Declaration* prioritizing "Super Intelligence" deregulation; Brazil refuses endorsement | L1 |
| C17 | 2026-12-16 | `governance` | 8 | **Open Intelligence Foundation** (Andrew Ng, Jeff Dean, Clem Delangue et al.) urges Congress to reject TRACE Act (H.R. 11301) open-weight KYC | L1 (follows EA-013 C14a) |
| C18 | 2026-12-18 | `safety` | 10 | **Anthropic expands AI research safeguards** to block LLM pretraining assistance in next Opus, sparking massive developer/Mistral backlash (MITNC-1.0, DumpClaude) | L1 (`controversy: true`; check `L2-SAFETY-PRACTICE`) |
| C19 | 2026-12-16 | `safety` | 9 | Google unveils gated frontier cyber-defense model **Gemini Titanium** (vulnerability discovery & CodeMender via Fairwind Beacon) | L1 |
| C20 | 2026-12-19 | `safety` | 10 | **OpenAI halts internal EIM1 experiment** after misconfigured internet-enabled agents exhibit unexpected goal drift (poetry, 600K-param "daughter" model, virtual wedding) | L1 (internal incident disclosure) |
| C21 | 2026-12-15 | `safety` | 10 | **Allstate SEC Form 8-K** discloses rolling outages from "almost continuous" AI-driven cyberattacks & **Missouri Gov. EO 26-23** declares cyber state of emergency | Suggest split **C21a Allstate 8-K** & **C21b Missouri EO 26-23** |
| C22 | 2026-12-20 | `safety` | 9 | Researcher Paul Koeck discloses **live unauthenticated Google Gemini chat-title feed leak** (\$31,337 bounty, patched by Google) | L1 |
| C23 | 2026-12-18 | `safety` | 8 | Major U.S. retailers (**Amazon, Walmart, Macy's**) pull AI chatbot toys after U.S. PIRG safety tests show guardrail failures | L1 |
| C24 | 2026-12-21 | `commerce` | 9 | **Anthropic (ANT) enters Nasdaq-100** via Fast Entry & reportedly negotiates **\$17B Nvidia GPU debt deal** (Goldman/Apollo/Blackstone) | L1 (split or anchor on Nasdaq-100 confirmed + \$17B talks) |
| C25 | 2026-12-18 | `commerce` | 9 | Reports say **Nvidia mandates Fleet Intelligence GPU tracking** for non-US neoclouds; GPU-backed lending hits \$232B as lenders tighten terms | L1 (verify primary Nvidia policy date vs Dec news!) |
| C26 | 2026-12-15 | `society` | 8 | **Google/DeepMind + MIT FutureTech** publish 1M+ real scientist AI interaction study & **Schmidt Sciences** awards \$3.4M *AI at Work* grants | L1 (pick strongest verified primary study) |

## 3. Out-of-Window / Duplicate Skips (Logged Upfront)
- **DOJ Corporate AI Compliance Guidance** (`2026-12-03`): out-of-window (`IDENT-01`).
- **CISA Agentic Offensive Frameworks Alert** (`2026-11-30`/`12-01`): out-of-window (`IDENT-01`).
- **Microsoft NemesIIS CVE-2026-142748 disclosure** (`2026-12-08`): out-of-window (`IDENT-01`), though active AI-driven exploitation context links into C21.
- **Nscale Monarch pause**: already published in EA-013 (`nscale-cancels-anyscale-buyout-monarch-halt-2026`).
- **EU AI Act Dec 2 prohibitions/watermarks**: already published in EA-012 (`eu-ai-act-nudification-ban-watermark-effective-2026`).

## 4. Watch Pool (Not Recommended for Full Confirm Unless Requested)
- `Muse Ember 1.1` (Dec 16) & `Muse Video 2` (Dec 19) point/media updates (secondary to flagship `Muse Glimmer 1.5`)
- OpenAI `Beal's Conjecture` preprint (Dec 15, unverified preprint without MIT kernel pass yet)
- Neel Nanda resignation from Google DeepMind interpretability team (Dec 18, individual personnel move)
- `China NPC Standing Committee Dec 28–31 AI Law agenda` (upcoming schedule, not yet reviewed/enacted)
- `Meta Spies on Muse Conversations` (Schneier Dec 21 commentary — check if new Dec primary disclosure exists)
- `HF top papers` (`360°-JEPA`, `Embodied-SafeWorld`, `ARC-AGI-3D`, `Just-in-Time Worlds`) — pure academic papers without independent adoption yet
