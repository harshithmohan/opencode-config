# Model Evidence Cache
> Updated: 2026-12-18. Maintained by /model-refresh. Manual edits allowed.

## Availability Snapshot (as-of 2026-12-18)

Source: `opencode models` + `opencode api GET /api/model` (re-derived every refresh; never trusted from cache). Only `opencode-go/...` and free zen (`opencode/...`) are in scope (policy #3). Format: `provider/model: variants={…} in=[modalities]`. No price-discount modifiers remain on the quota page as of 2026-12-18; list prices below are from the Go model metadata/console table.

**Go pool (paid):**
- `opencode-go/beam-contributor`: variants={low,medium,high,xhigh,max} in=[text] — unlimited free limited-time/regions; trains on prompts
- `opencode-go/claude-haiku-5-5`: variants={none,low,medium,high,xhigh,max} in=[text+image+pdf]
- `opencode-go/deepseek-v4.1-flash-fast`: variants={low,high,max} in=[text+image] — **NEW 2026-12-15**; same canonical `deepseek/deepseek-v4.1-flash-1214` as base, faster serving; $0.30/$1.20, Go allowance 20, **absent from Estimated Requests table**, zdr=true, 2× weekday peak multiplier
- `opencode-go/deepseek-v4.1-flash`: variants={low,high,max} in=[text+image] — **CHANGED** to **1214** snapshot (canonical `deepseek/deepseek-v4.1-flash-1214`, released 2026-12-14); $0.15/$0.60, 43,330 req/5h, allowance 100, zdr=true, 2× weekday peak multiplier
- `opencode-go/deepseek-v4-pro`: variants={high,max} in=[text] — $0.66/$1.98, allowance 15, 2× weekday peak multiplier
- `opencode-go/gemini-4-argon`: variants={low,medium,high} in=[text+image+video+audio+pdf]
- `opencode-go/glm-5.3-flash`: variants={low,high,max} in=[text+image+video]
- `opencode-go/glm-5.3`: variants={low,high,max} in=[text]
- `opencode-go/glm-5.4`: variants={low,high,max} in=[text+image+pdf]
- `opencode-go/gpt-5.6-luna`: variants={none,low,medium,high,xhigh,max} in=[text+image+pdf]
- `opencode-go/gpt-6-luna`: variants={none,low,medium,high,xhigh,max} in=[text+image+pdf]
- `opencode-go/grok-4.7`: variants={low,medium,high,xhigh} in=[text+image]
- `opencode-go/hy4-flash`: variants={none,high} in=[text+image]
- `opencode-go/hy4`: variants={none,high} in=[text+image] — canonical `tencent/hy4`, added 2026-11-04
- `opencode-go/iceman-contributor-free`: variants={} in=[text] — unlimited free limited-time/regions; trains on prompts
- `opencode-go/kimi-k3.1-pro`: variants={low,high,max} in=[text+image+video]
- `opencode-go/kimi-k3`: variants={max} in=[text+image+video]
- `opencode-go/longcat-2.5`: variants={} in=[text+image] — China-hosted, needs Global region
- `opencode-go/mimo-v2.6-flash`: variants={} in=[text+image+audio+video]
- `opencode-go/mimo-v2.6-pro`: variants={} in=[text+image+audio+video]
- `opencode-go/minimax-m3.1-flash`: variants={low,medium,high,xhigh,max} in=[text+image+video]
- `opencode-go/minimax-m3`: variants={none,thinking} in=[text+image+video]
- `opencode-go/minimax-m4`: variants={low,medium,high,xhigh,max} in=[text+image+video]
- `opencode-go/muse-ember-1.1`: variants={minimal,low,medium,high,xhigh,max} in=[text+image+video+pdf] — **NEW 2026-12-16**; canonical `meta/muse-ember-1.1`; `max` exposed; $0.07/$0.35, 41,200 req/5h, allowance 60, no training, 30-day retention, zdr=false, Meta Geographic Use Policy regions; no audio input
- `opencode-go/qwen3.7-plus`: variants={none,high,max} in=[text+image+video]
- `opencode-go/qwen3.8-flash`: variants={none,low,medium,xhigh} in=[text+image+video]
- `opencode-go/qwen3.8-max`: variants={none,low,medium,xhigh} in=[text+image+video]
- `opencode-go/qwen4-max`: variants={none,low,high,xhigh} in=[text+image+video] — **CHANGED** gained video input (was text+image); serves Anthropic-style `/messages`
- `opencode-go/step-5`: variants={low,medium,high,xhigh,max} in=[text+image+video] — **CHANGED** gained variants (was `{}`); no preview label; 1,704 req/5h `limitedTime`, allowance 60, $1.00/$2.70
- `opencode-go/subq-savant-1.4-free`: variants={low,high,max} in=[text+image+pdf] — unlimited free for a limited time

**Zen free pool:**
- `opencode/deepseek-v4.1-flash-free`: variants={low,high,max} in=[text+image]
- `opencode/mimo-v2.6-flash-free`: variants={} in=[text+image+audio+video]
- `opencode/muse-ember-1.1-free`: variants={minimal,low,medium,high,xhigh,max} in=[text+image+video+pdf] — **NEW** free twin of Go Ember
- `opencode/subq-savant-1.4-free`: variants={low,high,max} in=[text+image+pdf] — **NEW** free twin of Go SubQ
- `opencode/flint-v1.1-free`: variants={} in=[text] — **NEW** (successor to flint-40b-free)
- `opencode/nemotron-3.5-super-vl-free`: variants={none,minimal,low,medium,high,xhigh} in=[text+image]
- `opencode/nemotron-3.5-lightning-free`: variants={} in=[text]
- `opencode/big-pickle`: variants={} in=[text]
- `opencode/hy4-flash-free`: variants={none,high} in=[text+image]
- `opencode/iceman-free`: variants={} in=[text]

**Diff vs 2026-12-06:** **NEW** `muse-ember-1.1`, `deepseek-v4.1-flash-fast`, zen `muse-ember-1.1-free`, zen `flint-v1.1-free`, zen `subq-savant-1.4-free`. **CHANGED** `deepseek-v4.1-flash` now labelled **1214** (released 2026-12-14; base price and 100 allowance unchanged); `step-5` gained variants {low,medium,high,xhigh,max}; `qwen4-max` gained video input. **REMOVED** `muse-spark-1.3-contributor`, `muse-spark-1.2-contributor`, `hy3`, `hy4-preview`, zen `seaglass-alpha-free`, `tidepool-alpha-free`, `tinsel-alpha-free`, `flint-40b-free`. The stale embedded console JS still contains Muse Spark 1.2/1.3 and Hy3 rows, but live `opencode models` + API agree they are gone, so they are pruned here per source-of-truth. No discount modifiers remain.

## Quota Snapshot (as-of 2026-12-18; source: https://opencode.ai/v2/docs/console/go/ — re-fetched every refresh)

The `/v2/docs/console/go/` docs URL now redirects to `/docs/console/go/` and no longer prints the numeric table in page HTML. The authoritative Estimated Requests table is embedded in the `/console/go` client script (`requests`/`allowance` records, fetched 2026-12-18); the inference model endpoint `https://opencode.ai/inference/go/v1/models` provides live monthly allowances/prices. **Estimated Requests, Go plan (req/5h) + Go monthly allowance + list price in/out per 1M tokens.** The req/5h column is the burn-rate authority; allowance is plan-shape context.

| Model | req/5h | Go allowance | $ in/out | Notes |
|---|---:|---:|---|---|
| Hy4-Flash | 60,700 | 100 | 0.07 / 0.281 | |
| DeepSeek V4.1 Flash 1214 | 43,330 | 100 | 0.15 / 0.60 | weekday 2× peak multiplier 01:00–04:00 & 06:00–10:00 UTC |
| Muse Ember 1.1 | 41,200 | 60 | 0.07 / 0.35 | fresh; Meta geo-limited |
| MiMo-V2.6-Flash | 30,100 | 60 | 0.14 / 0.28 | |
| LongCat 2.5 | 11,400 | 60 | 0.30 / 1.20 | global region |
| GLM-5.3-Flash | 6,320 | 60 | 0.15 / 0.50 | hot-lane floor reference (6,320) |
| Qwen3.8 Flash | 5,400 | 30 | 0.15 / 0.47 | |
| Qwen3.7 Plus | 4,300 | 60 | 0.40 / 1.60 | |
| GPT 6 Luna | 4,230 | 15 | 0.10 / 0.50 | |
| MiniMax M3.1 Flash | 3,880 | 20 | 0.15 / 0.60 | |
| Claude Haiku 5.5 | 3,850 | 15 | 0.10 / 0.50 | |
| MiMo-V2.6-Pro | 3,250 | 15 | 0.435 / 0.87 | |
| MiniMax M3 | 3,200 | 60 | 0.30 / 1.20 | |
| Hy4 | 2,710 | 60 | 0.834 / 2.501 | |
| GLM-5.3 | 2,640 | 200 | 1.40 / 4.40 | |
| GPT-5.6 Luna | 2,050 | 15 | 0.20 / 1.20 | |
| Step 5 | 1,704 | 60 | 1.00 / 2.70 | fresh; limitedTime; cleared 800 floor |
| DeepSeek V4 Pro | 1,050 | 15 | 0.66 / 1.98 | weekday 2× peak multiplier 01:00–04:00 & 06:00–10:00 UTC |
| MiniMax M4 | 790 | 15 | 0.80 / 3.10 | fresh; sub-floor; policy #10 barred |
| Kimi K3.1 Pro | 588 | 60 | 2.00 / 10.00 | sub-floor |
| Qwen4 Max | 460 | 15 | 1.50 / 4.50 | fresh; sub-floor |
| Gemini 4 Argon | 220 | 15 | 4.00 / 20.00 | sub-floor; prior 50% discount expired |
| GLM-5.4 | 198 | 15 | 1.40 / 4.40 | fresh; sub-floor |
| Grok 4.7 | 169 | 15 | 2.00 / 6.00 | sub-floor |
| Qwen3.8 Max | 160 | 15 | 2.00 / 6.00 | sub-floor |
| Kimi K3 | 110 | 15 | 3.00 / 15.00 | sub-floor |
| Beam Contributor | unlimited | unlimited | free | fresh; limited time/regions; trains on prompts |
| Iceman Contributor Free | unlimited | unlimited | free | limitedTime |
| SubQ Savant 1.4 Free | unlimited | unlimited | free | fresh; limitedTime |

**Unlisted / stale quota rows:**
- `opencode-go/deepseek-v4.1-flash-fast`: **not present in the Estimated Requests table.** Its Go allowance is 20 and list price is $0.30/$1.20 (2× base); no published req/5h figure, so burn cannot be inferred from the base 43,330 row. Carried in explorer primary only by explicit user decision; watch item.
- Table-only rows not in the live catalog: `GLM-5.2` (880 req/5h, allowance 60), `MiMo-V2.5` (30,100, allowance 60), `MiMo-V2.5-Pro` (3,250, allowance 15). Not considered; live catalog is authoritative.

**Diff vs 2026-12-06:** **Muse Spark 1.3 Contributor (45,300) removed → Muse Ember 1.1 (41,200) new** at $0.07/$0.35, allowance 60, fresh + Meta region flags. **DeepSeek V4.1 Flash 43,300 → 43,330**, renamed **1214**, base price/allowance unchanged; **DeepSeek V4.1 Flash Fast** new at $0.30/$1.20, allowance 20, **no req/5h row**. **Step 5 426 → 1,704** (4×, now clears the 800 floor; `limitedTime`; allowance 15 → 60; variants expanded). **Gemini 4 Argon 142 → 220** (still sub-floor), **Kimi K3 98 → 110**, **Qwen3.8 Max 162 → 160**, **Qwen4 Max 463 → 460**, **DeepSeek V4 Pro 1,040 → 1,050**, **MiMo-V2.6-Pro 3,260 → 3,250**, **MiniMax M3 3,210 → 3,200**, **Qwen3.7 Plus 4,310 → 4,300** (allowance 60), **GLM-5.3 2,640** (allowance now 200), **Qwen3.8 Flash 5,400** (allowance 30). Table-only additions/changes: **GLM-5.2 880** row appears (not in catalog); **MiMo-V2.5 30,100** / **MiMo-V2.5-Pro 3,250** remain table-only. Other flat: Hy4-Flash 60,700, MiMo-Flash 30,100, LongCat 11,400, GLM-5.3-Flash 6,320, GPT-6 4,230, MiniMax M3.1 Flash 3,880, Haiku 3,850, Hy4 2,710, GPT-5.6 2,050, MiniMax M4 790, Kimi K3.1 Pro 588, GLM-5.4 198, Grok 169, Kimi K3 110, Beam/Iceman/SubQ unlimited. **No discount modifiers remain**; weekday peak factor 2× applies to DeepSeek V4.1 Flash (both base and fast per metadata; V4 Pro) during 01:00–04:00 and 06:00–10:00 UTC.

**Policy #4 consequences:** sub-800 req/5h models (MiniMax M4 790, Kimi K3.1 Pro 588, Qwen4 Max 460, Gemini 220, GLM-5.4 198, Grok 169, Qwen3.8 Max 160, Kimi K3 110) are unusable anywhere including hot-lane fallbacks. Step 5 at 1,704 now clears the floor but is not selected because Ember offers AA 41 at ~24× more headroom and with no misroute concern. DeepSeek V4.1 Flash Fast has no published req/5h row, so its burn is unverified; carried in explorer primary only by explicit user decision, not assumed safe for hot lanes.

## Stable Quota Facts (90-day TTL; last re-verified 2026-12-06; Muse Ember/DeepSeek notes refreshed 2026-12-18)

- **Muse Ember 1.1 (Meta):** endpoint metadata says **no data training**, 30-day retention, `zdr=false`, availability limited to regions permitted by Meta's Geographic Use Policy; no workspace opt-in is noted for this non-contributor SKU. Training-on-prompts remains acceptable on any lane per user decision (Sep 24 2026), so no lane restriction applies even if a future Meta Contributor SKU trains.
- **DeepSeek:** ZDR agreement is renewed monthly; current agreement valid **through 2026-12-31** (renew before lapse). Prompts not used for training; 0-day retention footnote applies to V4.1 Flash (base and fast) / V4 Pro; `zdr=true` on both Flash SKUs. Peak multiplier 2× on weekdays 01:00–04:00 and 06:00–10:00 UTC for Flash and V4 Pro.
- **OpenAI (GPT-6/5.6 Luna):** abuse-monitoring logs generated for all API usage, retained up to 30 days; not used for training.
- **Anthropic (Claude Haiku 5.5):** requests retained 30 days per Anthropic data policies.
- **MiMo (Xiaomi):** not used for training, 0-day retention.
- **ZDR/training flags from the model endpoint:** zdr=true for DeepSeek (base/fast), GLM family, Hy4/Hy4-Flash, Kimi, MiMo, MiniMax, Qwen, Step 5, LongCat; zdr=false for Gemini, GPT Lunas, Claude Haiku, Grok, Muse Ember 1.1, SubQ Savant; Muse Ember is no-training despite zdr=false. Beam/Iceman train on prompts (30-day retention); SubQ is not ZDR/no-training with possible misuse review; Iceman is not ZDR.
- **Beam Contributor / Iceman Contributor Free:** free for a limited time; long region-exclusion list (BY, CN/HK/MO, CU, IR, KP, RU, SY, VE, etc.); Beam/Iceman train on prompts; 30-day retention.
- **LongCat-2.5:** China-hosted; requires the Global region in the client.
- **Endpoints:** Go is served through `/zen/go/...` with `/v1/chat/completions`, `/v1/responses`, `/v1/messages` paths; Responses/Anthropic paths are where most tool-schema wiring defects appear.
- **Quota shape:** one combined 5h/week/month pool shared across all models; per-model req/5h figures are burn rates against that shared cap, not separate budgets.
- **Limit framing:** limits are expressed as monthly dollar amounts per model (Go plan), with 5h = 20% of that monthly limit and week = 50%; token prices are flat between Go and Go Plus, and **Go Plus** carries varying multiples of allowance at the same prices (not the subscribed plan). Every response reports its own charge as `opencode.allowance`. Extra Usage can spill to Console balance.

## Per-Model Research

### opencode-go/muse-ember-1.1
- as-of: 2026-12-18
- benchmarks: AA Intelligence **41 at max** (40.8 unrounded); TB4.1 **54.0%** (AA; BenchmarkAlmanac xhigh/Muse Code 47.3%); TB-Science 27.1%; **215 tok/s**; ~95.9k output tokens and ~7.4 min/task, ≈$0.077/task; Design Arena Code **1436/1437** preliminary (top eligible), Website 1362, Agentic 1246; weakness: AA-Omniscience accuracy 25.0% / hallucination 24.2% and verbosity. Sources: https://artificialanalysis.ai/models/muse-ember-1-1 , https://www.benchmarkalmanac.com/models/muse-ember-1-1/ , https://www.designarena.ai/leaderboard (fetched 2026-12-18).
- community: new model released 2026-12-16; no mature OpenCode field reports yet. Launch coverage/community notes praise visual and coding output (consistent with preliminary Design Arena scores at the top of the eligible field) but flag verbosity and knowledge/hallucination errors; design/coding quality is the reason it leads oracle/designer/council.
- go-route: no OpenCode Go-route defect found in this cycle. OpenCode's route is direct (not a third-party Responses wrapper), while wrapper implementations elsewhere reported early problems (`oh-my-pi` #22339 merged / #22423 open, CommandCode #1216, `opencode-cmd-provider` #376, `magpie` #9967) — re-check those / any new OpenCode reports next refresh. Meta geographic availability applies. Not flagged in this cycle, but brand-new route maturity remains a watch item.
- notes: replaces dead Muse Spark 1.3 Contributor in oracle primary, designer primary, council gamma and observer dormant primary; distinct Meta family, full multimodal (text+image+video+pdf; no audio).

### opencode-go/deepseek-v4.1-flash-fast
- as-of: 2026-12-18
- benchmarks: same canonical model as `opencode-go/deepseek-v4.1-flash` (**1214**; canonical id `deepseek/deepseek-v4.1-flash-1214`); because it is the same model faster for a higher price, it has no separate benchmark row and none is expected. Shared 1214 evidence: AA Intelligence **41** (BenchLeader v5.0.1 mirror 40.6), BenchLeader launch round-up **Terminal-Bench 57.0%** (version unstated; vendor TB4.1 61.1% not independent), LiveBench 2.0 **70.2%** / coding **67.3%**, Vals 61.5, Design Arena Code **1384**, AA-Briefcase 1635; very verbose (~208k output tokens/index task) (sources: https://www.benchleader.com/models/deepseek-v4-1-flash-1214 , https://www.benchmarkalmanac.com/models/deepseek-v4-1-flash-1214/ , fetched 2026-12-18). No separate speed benchmark row yet; release 2026-12-15.
- community: new fast serving SKU released 2026-12-15; no separate hands-on OpenCode reports this cycle. Treat as the same 1214 quality profile with faster serving and 2× list price ($0.30/$1.20) / Go allowance 20; no separate benchmark gap is claimed.
- go-route: **FLAGGED** — **#71644 OPEN** (opened 2026-12-16): HTTP 400 "Failed to parse the request body as JSON" on the Go route at a body-size boundary around 48 KiB/16 KiB. Also inherits the base 1214 model's high-severity **#50206** DSML/XML tool-call leak risk (see base entry). Not in Estimated Requests table → burn unverified; peak weekday 2× multiplier applies. Explorer primary only by explicit user decision; base `deepseek-v4.1-flash` is the burn-published revert.

### opencode-go/deepseek-v4.1-flash
- as-of: 2026-12-18
- availability: **1214 snapshot** (canonical `deepseek/deepseek-v4.1-flash-1214`, released 2026-12-14), variants {low,high,max}, text+image, **43,330 req/5h**, $0.15/$0.60, allowance 100, zdr=true, peak 2× weekdays 01:00–04:00 & 06:00–10:00 UTC.
- benchmarks: AA Intelligence **41** (BenchLeader v5.0.1 mirror **40.6**); BenchLeader launch round-up **Terminal-Bench 57.0%** (version unstated; vendor TB4.1 61.1% not independent); LiveBench 2.0 **70.2%** / coding **67.3%**; Vals **61.5**; Design Arena Code **1384**, Website 1313; AA-Briefcase 1635; agents & tools ~77; extremely verbose (~208k output tokens/index task). Prior 1017 snapshot was AA 32/TB4.1 32.3. Sources: https://www.benchleader.com/models/deepseek-v4-1-flash-1214 , https://www.benchmarkalmanac.com/models/deepseek-v4-1-flash-1214/ , https://artificialanalysis.ai/ (fetched 2026-12-18).
- community: launch reception is strong for long-horizon agentic coding, computer use and project building; recurring complaints are verbosity/overthinking and the scale of output tokens per task (intrinsic profile, not a route defect). No separate new OpenCode-specific field report beyond route threads below.
- go-route: **FLAGGED high.** **#50206 OPEN** (updated 2026-12-17; 1214 build still emits malformed DSML/XML tool calls as plain text inside reasoning with finish=stop on Chat Completions/LiteLLM; recovery PR #70793 open). **#60530 OPEN** (Anthropic `/messages` ignores `output_config.effort`); **#63131 OPEN** (DSH setup omits reasoningEfforts); **#50761 OPEN** (route-dependent ctx ceilings); **#55378 OPEN**; **#54861 OPEN**; **#72019 OPEN**; **#57344 OPEN**. Earlier misroute reports **#67394/#68314 closed** after 1017; continued monitoring needed. #57033 truncation closed 2026-10-20; #51201 closed dup. Peak weekday 2× multiplier increases effective burn during business-hour windows. Used in orchestrator primary, fixer primary, designer fallback; 1214 build AA gain justifies keeping with supervision and Haiku/Ember rescues.

### opencode-go/step-5
- as-of: 2026-12-18
- benchmarks: AA Intelligence **40**; TB4.1 **44.4%**; FrontierCode 25.1%; AA-Briefcase 1479; AutomationBench 65.5%; TB-Science 22.9%; CAI 35.8 (Preview, Claude Code/prior snapshot); 1,704 req/5h, allowance 60, $1.00/$2.70 (sources: https://www.benchmarkalmanac.com/models/step-5/ , https://modelbrief.app/step-5/articles/step-5-benchmarks/ , https://openrouter.ai/stepfun/step-5 , fetched 2026-12-18). Re-researched because variants expanded from `{}` to {low,medium,high,xhigh,max} and req/5h rose 4× from 426 to 1,704 (now clears the 800 floor, `limitedTime`).
- community: no new substantive hands-on reports; early OpenRouter/community notes focus on benchmark claims and price.
- go-route: **FLAGGED via misroute history** — **#67525 OPEN** (Hy4 flash/step-5 misroute: UI showed Hy4 flash Free while console logged step-5 429s and burned quota); **#67394 closed**. No new direct step-5 tool-schema defect found, but it is not selected: Ember's AA 41 at 41,200 req/5h gives ~24× headroom plus stronger code/design evidence, and Ember has no misroute history.

### opencode-go/qwen4-max
- as-of: 2026-12-18
- availability: variants {none,low,high,xhigh}, in=[text+image+video] — gained video input; 460 req/5h, $1.50/$4.50, allowance 15; still **sub-floor / premium-burn**, not a chain candidate.
- benchmarks: AA II **43 (xhigh)**; TB4.1 47.5, TB4.0 48.5; 93 tok/s; Design Arena Code **1426**; LiveBench 2.0 Coding 69.8; no CAI row (reused 2026-12-06 findings; no independent refresh this cycle).
- community: none.
- go-route: no reports; serves Anthropic-style `/messages`. **460 req/5h — sub-floor / premium-burn**; capability change (video) does not change the policy #4 exclusion.

### opencode-go/claude-haiku-5-5
- as-of: 2026-12-06 (route re-checked 2026-12-18)
- benchmarks: AA II **37 (max) / 35 (xhigh)** [(36.5 v5.0.1)]; TB4.1 **33.3%**, TB4.0 32.8 (max); SWE-bench Pro V2 87.2; 254 tok/s; Design Arena Code 1337. No LCB/CAI update.
- community: HN launch 2026-10-07 (`https://news.ycombinator.com/item?id=49996437`) — "designed for small edits"; delegating deep work "falls apart"; fast workhorse/subagent profile (intrinsic).
- go-route: route re-checked 2026-12-18: **#62555 OPEN** (effort switch rewrites the prompt cache — cost, not correctness). **#63148** 403 "Endpoint is unavailable" Nov 10–11 only, closed not-planned, no recurrence after 2026-11-11. Oracle fallback and council alpha; family-diverse from Meta/Ember and DeepSeek.

### opencode-go/gpt-6-luna
- as-of: 2026-12-06 (route re-checked 2026-12-18)
- benchmarks: AA II **28 (max)** [(27.9 v5.0.1)]; TB4.1 **12.6%**; TB4.0 12.6%; CAI 25.9 (Codex harness); 149 tok/s; Design Arena Code 1310. text+image+pdf, 4,230 req/5h.
- community: supervised-worker profile with unsupervised-drift failures (intrinsic); silent-fallback reports.
- go-route: route re-checked 2026-12-18: **FLAGGED low-medium** — **#61614 OPEN** (hosted `web_search` silently dropped); #57046 region restriction closed by design 2026-10-20. Not in chains (orchestrator fallback replaced with Hy4).

### opencode-go/gpt-5.6-luna
- as-of: 2026-12-06
- benchmarks: AA II **24 (max)** [(23.8 v5.0.1)]; TB4.1 **11.6%**; SWE-bench Verified 93.0 (Vals); 97 tok/s; Design Arena Code 1271. text+image+pdf, 2,050 req/5h.
- community: same luna-family presentation strengths; no new reports.
- go-route: standing geo gating (#47439, #45220, #41518); nothing since 2026-10-25. Removed from designer fallback and council synthesis.

### opencode-go/hy4
- as-of: 2026-12-06 (route re-checked 2026-12-18)
- benchmarks: AA II **35** [(34.6 v5.0.1)]; TB4.1 **37.9%**, TB4.0 37.4%; 96 tok/s; Design Arena Code **1311**; no CAI row. text+image, 2,710 req/5h, $0.834/$2.501, canonical `tencent/hy4`, top rung `high`.
- community: no OpenCode field reports of substance; #67171 favorable FR feedback.
- go-route: **clean** — added 2026-11-04 (#61709), no defect reports through 2026-12-18. Orchestrator fallback and council synthesis; clean-route Tencent family distinct from Meta/Anthropic/Xiaomi seats and DeepSeek orchestrator primary.

### opencode-go/glm-5.3
- as-of: 2026-12-06
- benchmarks: AA II **32 (max)** [(31.6 v5.0.1)]; TB4.1 **40.9%**, TB4.0 41.9; SWE-bench 95.4 / Pro V2 95.6; LiveCodeBench 80.5; AA Coding Agent **40.1** (OpenCode harness); 83 tok/s; Design Arena Code 1337. text-only, 2,640 req/5h, $1.40/$4.40, allowance 200.
- community: no new substantive reports.
- go-route: mostly clean — #57844 (CJK corruption umbrella) closed 2026-11-12; #61555 (ACP compact empty) closed.

### opencode-go/glm-5.3-flash
- as-of: 2026-12-06 (route re-checked 2026-12-18)
- benchmarks: AA II **28 (max)** [(27.7 v5.0.1)]; TB4.1 **32.8%**, TB4.0 32.8; SWE-bench 92.0; LiveCodeBench 80.5; AA Coding Agent **38.9** (Claude Code harness); 111 tok/s (OpenRouter median, not AA); Design Arena Code 1321. text+image+video, 6,320 req/5h, $0.15/$0.50.
- community: no new reports.
- go-route: route re-checked 2026-12-18: old reports **#62411** (Polish text corrupted with CJK/Cyrillic, closed as dup of #57844 after the fix), **#62900** (degenerate repetition at very large context, closed), and **#50146** (long streams cut, closed 2026-10-21) are closed; no known open defect. Explorer fallback at `high`, a family-diverse measured rescue above the hot-lane floor (explorer is not hot but 6,320 is ample).

### opencode-go/glm-5.4
- as-of: 2026-12-06
- benchmarks: AA II **42 (max)**; TB4.1 **46.5%**; 101 tok/s; no CAI/Design Arena row; FrontierCode 28%. Sources conflict on TB (one aggregator shows TB4.0 11.4 — treat TB4.1 46.5 as the AA figure, TB4.0 unverified). text+image+pdf, 198 req/5h, $1.40/$4.40.
- community: added 2026-12-03; no bug reports.
- go-route: clean/too new — no OpenCode route reports. **198 req/5h → sub-floor / premium-burn banned.**

### opencode-go/hy4-flash
- as-of: 2026-12-06
- benchmarks: AA II **24.0**; TB4.1 **11.8%**; no AA speed row; Design Arena Web 1272; 60,700 req/5h, $0.07/$0.281.
- community: none.
- go-route: **FLAGGED — #67525 OPEN**: UI shows "Hy4 flash Free" while the console logs step-5 429s and burns Go quota. Not a chain candidate (AA 24, weak TB).

### opencode-go/mimo-v2.6-flash
- as-of: 2026-12-06 (route re-checked 2026-12-18)
- benchmarks: AA II **27** [(26.8 v5.0.1)]; TB4.1 **23.7%**, TB4.0 22.7; 36 tok/s; no Design Arena row. text+image+audio+video, 30,100 req/5h, $0.14/$0.28.
- community: documented nested-conditional tool calls and cyclic grep-retry loops (intrinsic).
- go-route: route re-checked 2026-12-18: **#60868 OPEN** — effort `xhigh` → 400 invalid JSON / "Param Incorrect"; #63064 closed coming_soon; #60916 closed. No variant is set on its chain positions, so the xhigh defect cannot trigger: observer fallback uses plain string `opencode-go/mimo-v2.6-flash` (the model map is `{}`).

### opencode-go/mimo-v2.6-pro
- as-of: 2026-12-06
- benchmarks: AA II **30** [(29.9 v5.0.1)]; TB4.1 **35.4%**, TB4.0 34.9; 56 tok/s; Design Arena Code 1370. Omnimodal, 3,250 req/5h, no effort knob (variants `{}`).
- community: overthinking, 39–49 s time-to-first-answer (intrinsic); acceptable in deliberative seats.
- go-route: clean apart from the shared **#60868** effort defect; council beta uses plain-string model (no variant) so no knob defect. Family distinct from Anthropic alpha and Meta gamma.

### opencode-go/minimax-m4
- as-of: 2026-12-06
- benchmarks: AA II **47 (max)**; TB4.1 **56.1%** (56.6 vendor); 149 tok/s; Design Arena Code 1415; extremely verbose (~149k output tokens/task, $1.74/task).
- community: none specific.
- go-route: **#67971 OPEN PR** (no effort variants wired; M4/M3.1 always-think); #54801 OPEN. **Policy #10 ban stands; 790 req/5h is also sub-floor.**

### opencode-go/longcat-2.5
- as-of: 2026-12-06
- benchmarks: AA unranked; vendor TB 38.5, LCB 95.1; benchgap model-based TB4.1 estimate 33.0 (not a measurement); 11,400 req/5h, $0.30/$1.20, text+image.
- community: no reports.
- go-route: no reports; China-hosted, Global region required, 0-day retention.

### opencode-go/gemini-4-argon
- as-of: 2026-12-06
- benchmarks: AA II 52.56 on the old scale (pre-rebase); TB4.0 57.1; 80.75 tok/s.
- community: HN 2026-09-30 + 2026-10-13; no new coding-specific finding.
- go-route: Oct 2026 429 outage cleared; **220 req/5h and full $4/$20 since the 50% discount expired 2026-11-30 → banned by policy #4 (sub-floor).**

### opencode-go/kimi-k3.1-pro
- as-of: 2026-12-06
- benchmarks: AA II 55.09 on the old scale; TB4.0 67.2; 57.5 tok/s; $2/$10.
- community: HN 2026-10-23; no new reports.
- go-route: no reports; **588 req/5h → sub-floor / premium-burn banned.**

### opencode-go/subq-savant-1.4-free
- as-of: 2026-12-06
- benchmarks: unmeasured (vendor LCB 89.7); text+image+pdf.
- community: no reports.
- go-route: **#68376 closed 2026-12-04 as fixed** (validation errors gone). Free "for a limited time"; unlimited.

### opencode-go/beam-contributor, opencode-go/iceman-contributor-free
- as-of: 2026-12-06
- benchmarks: no independent benchmarks; text-only (beam) / text (iceman).
- community/go-route: no reports; unlimited free for a limited time, limited regions, train on prompts. Not chain candidates (no benchmark evidence).

### Carried, stale, out of every chain (re-research before any promotion)
- `opencode-go/deepseek-v4-pro` (as-of 2026-12-06, route only): **FLAGGED** — #57397 OPEN (`oa-compat` turns `tool_search`/`web_search` into nameless functions); DSV3#1244 OPEN since 2026-04-24 (tool calls as text); 1,050 req/5h, $0.66/$1.98, 15 allowance, peak 2× weekdays, zdr=true; needs Global region.
- `opencode-go/qwen3.8-flash` (2026-10-11): AA 40 old scale, 5,400 req/5h, 30 allowance, image+video; route flags #45987 max-truncation, qwen-code#8003 long-ctx XML tool-call leak, #100854 hermes 404 — all stale, unconfirmed.
- `opencode-go/qwen3.7-plus` (2026-10-11): 4,300 req/5h, 60 allowance, no independent benchmark of note.
- `opencode-go/qwen3.8-max` (2026-10-11): AA 43 old scale, 160 req/5h → premium-burn banned.
- `opencode-go/kimi-k3` (2026-10-11): AA 44 old scale, 110 req/5h → premium-burn banned.
- `opencode-go/grok-4.7` (2026-10-11): AA 46 old scale, 169 req/5h → permanently excluded (premium-burn, user-rejected).
- `opencode-go/minimax-m3.1-flash` / `-m3` (2026-10-11): policy #10 barred.
- `opencode-go/glm-5.2` (table-only, 880 req/5h, allowance 60) and `mimo-v2.5` (30,100) / `mimo-v2.5-pro` (3,250): stale quota-table rows absent from live catalog — do not consider until live catalog lists them.
- zen free ids (`deepseek-v4.1-flash-free`, `mimo-v2.6-flash-free`, `muse-ember-1.1-free`, `subq-savant-1.4-free`, `nemotron-3.5-*`, `flint-v1.1-free`, `big-pickle`, `hy4-flash-free`, `iceman-free`): no per-model research beyond availability; the paid `opencode-go` twins are preferred per policy #2.

## Doc Snapshots
- README Pantheon: fetched 2026-10-11 — **not re-fetched 2026-12-18** (inside the 90-day window, no role guidance in dispute). Role anchors unchanged: orchestrator delegation, oracle read-only judgment, designer aesthetics, fixer last-builder, librarian docs+pixels, explorer fast scout, council chorus. The `opencode-custom` profile has no librarian/handyman lane.
- council.md: fetched 2026-10-25 — **not re-fetched 2026-12-18** (inside the 90-day window). Doctrine in force: councillors run permission-enforced read-only read/glob/grep; "seat quality outranks seat count"; finding-level overlap 52–62% same-model vs 37–46% cross-model; no intra-council critique (ADR-002); seat `model` accepts a string or ordered chain with a separate `variant`; synthesis lives under `presets.<name>.council.model`, and the `opencode-custom` council uses seat plain-string models with synthesis `opencode-go/hy4 (high)`.

## Benchmark scale note
AA rebased the Intelligence Index to **v5.0.2 on 2026-10-27**. All figures above are v5.0.2 unless marked "(old scale)" or given in brackets as the v5.0.1 mirror. Do not compare across the rebase: the same model can move 10+ points (e.g. GLM-5.3 45 → 32, Haiku 41.25 → 37). AA publishes no model-level Coding Agent Index — the index is per harness+model pair, and Design Arena Code/Website figures are preliminary/platform-dependent. Same-canonical aliases (e.g. `deepseek-v4.1-flash-fast` = `deepseek-v4.1-flash` 1214) share the canonical model's benchmark evidence; a distinct serving SKU does not imply a separate benchmark row.
