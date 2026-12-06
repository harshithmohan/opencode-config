# Model Evidence Cache
> Updated: 2026-12-06. Maintained by /model-refresh. Manual edits allowed.

## Availability Snapshot (as-of 2026-12-06)

Source: `opencode models` + `opencode api GET /api/model` (re-derived every refresh; never trusted from cache). Only `opencode-go/...` and free zen (`opencode/...`) are in scope (policy #3). Format: `provider/model: variants={…} in=[modalities]`.

**Go pool (paid):**
- `opencode-go/deepseek-v4.1-flash`: variants={low,high,max} in=[text+image] — now explicitly the **1017** snapshot (canonical `deepseek/deepseek-v4.1-flash-1017`, released 2026-10-17)
- `opencode-go/deepseek-v4-pro`: variants={high,max} in=[text]
- `opencode-go/claude-haiku-5-5`: variants={none,low,medium,high,xhigh,max} in=[text+image+pdf]
- `opencode-go/muse-spark-1.3-contributor`: variants={minimal,low,medium,high,xhigh} in=[text+image+video+audio+pdf] — **no `max` exposed**
- `opencode-go/muse-spark-1.2-contributor`: variants={minimal,low,medium,high,xhigh} in=[text+image+video+audio+pdf]
- `opencode-go/gpt-6-luna`: variants={none,low,medium,high,xhigh,max} in=[text+image+pdf]
- `opencode-go/gpt-5.6-luna`: variants={none,low,medium,high,xhigh,max} in=[text+image+pdf]
- `opencode-go/mimo-v2.6-flash`: variants={} in=[text+image+audio+video]
- `opencode-go/mimo-v2.6-pro`: variants={} in=[text+image+audio+video]
- `opencode-go/glm-5.4`: variants={low,high,max} in=[text+image+pdf] — NEW 2026-12-03
- `opencode-go/glm-5.3`: variants={low,high,max} in=[text]
- `opencode-go/glm-5.3-flash`: variants={low,high,max} in=[text+image+video]
- `opencode-go/hy3`: variants={none,low,high} in=[text]
- `opencode-go/hy4`: variants={none,high} in=[text+image] — canonical `tencent/hy4`, family hy, added 2026-11-04
- `opencode-go/hy4-flash`: variants={none,high} in=[text+image] — canonical `tencent/hy4-flash`
- `opencode-go/hy4-preview`: variants={none,high} in=[text]
- `opencode-go/longcat-2.5`: variants={} in=[text+image] — China-hosted, needs Global region
- `opencode-go/qwen4-max`: variants={none,low,high,xhigh} in=[text+image] — canonical `alibaba/qwen4-max`, serves Anthropic-style `/messages`
- `opencode-go/qwen3.8-max`: variants={none,low,medium,xhigh} in=[text+image+video]
- `opencode-go/qwen3.8-flash`: variants={none,low,medium,xhigh} in=[text+image+video]
- `opencode-go/qwen3.7-plus`: variants={none,high,max} in=[text+image+video]
- `opencode-go/gemini-4-argon`: variants={low,medium,high} in=[text+image+video+audio+pdf]
- `opencode-go/kimi-k3.1-pro`: variants={low,high,max} in=[text+image+video]
- `opencode-go/kimi-k3`: variants={max} in=[text+image+video]
- `opencode-go/minimax-m4`: variants={low,medium,high,xhigh,max} in=[text+image+video] — NEW 2026-12-03
- `opencode-go/minimax-m3.1-flash`: variants={low,medium,high,xhigh,max} in=[text+image+video]
- `opencode-go/minimax-m3`: variants={none,thinking} in=[text+image+video]
- `opencode-go/grok-4.7`: variants={low,medium,high,xhigh} in=[text+image] — **lost pdf**
- `opencode-go/step-5`: variants={} in=[text+image+video] — renamed from step-5-preview; no variants, no preview label
- `opencode-go/subq-savant-1.4-free`: variants={low,high,max} in=[text+image+pdf] — NEW 2026-12-06
- `opencode-go/beam-contributor`: variants={low,medium,high,xhigh,max} in=[text]
- `opencode-go/iceman-contributor-free`: variants={} in=[text]

**Zen free pool:**
- `opencode/deepseek-v4.1-flash-free`: variants={low,high,max} in=[text+image]
- `opencode/mimo-v2.6-flash-free`: variants={} in=[text+image+audio+video]
- `opencode/nemotron-3.5-super-vl-free`: variants={none,minimal,low,medium,high,xhigh} in=[text+image]
- `opencode/nemotron-3.5-lightning-free`: variants={} in=[text]
- `opencode/flint-40b-free`: variants={low,medium,high,xhigh,max} in=[text]
- `opencode/big-pickle`: variants={} in=[text]
- `opencode/seaglass-alpha-free`: variants={all rungs} in=[text] — NEW stealth codename, unidentified vendor
- `opencode/tidepool-alpha-free`: variants={all rungs} in=[text] — NEW stealth codename, unidentified vendor
- `opencode/tinsel-alpha-free`: variants={max} in=[text+image+video+audio+pdf] — NEW stealth codename; delisted from aggregator feeds ~22h before 2026-12-06
- `opencode/hy4-flash-free`: variants={none,high} in=[text+image]
- `opencode/iceman-free`: variants={} in=[text]

**Diff vs 2026-10-25:** NEW glm-5.4, hy4, hy4-flash, longcat-2.5, qwen4-max, minimax-m4, subq-savant-1.4-free, beam-contributor, zen seaglass/tidepool/tinsel-alpha-free, zen hy4-flash-free, zen iceman-free. CHANGED deepseek-v4.1-flash labelled 1017; grok-4.7 text+image (pdf dropped); step-5-preview → step-5 with no variants and no preview label; gemini-4-argon discount lapsed. REMOVED mimo-v2.5, mimo-v2.5-pro, kimi-k2.7-code, glm-5.2, longcat-2.0, `opencode-go/beam-free`, `step-5-preview`, zen `glm-5.3-flash-free`, zen `nemotron-3-ultra-free`, zen `beam-free`. Older entries pruned accordingly.

## Quota Snapshot (as-of 2026-12-06; source: https://opencode.ai/v2/docs/console/go/ — re-fetched every refresh)

**Estimated Requests, Go plan (req/5h) + list price in/out per 1M tokens.** Week ≈ 2.5× and month ≈ 5× the 5h row on the shared pool; the page's table is authoritative.

| Model | req/5h | $ in/out | Monthly $ cap |
|---|---|---|---|
| Hy4-Flash | 60,700 | 0.07 / 0.281 | 100 |
| Muse Spark 1.3 Contributor | 45,300 | 0.10 / 0.20 | 60 |
| Muse Spark 1.2 Contributor | 45,300 | 0.10 / 0.20 | 60 |
| DeepSeek V4.1 Flash | 43,300 | 0.15 / 0.60 | 100 |
| MiMo-V2.6-Flash | 30,100 | 0.14 / 0.28 | — |
| LongCat-2.5 | 11,400 | 0.30 / 1.20 | — |
| GLM-5.3-Flash | 6,320 | 0.15 / 0.50 | 60 |
| Qwen3.8 Flash | 5,400 | 0.15 / 0.47 | — |
| Qwen3.7 Plus | 4,310 | 0.40 / 1.60 | — |
| Hy3 | 4,300 | 0.14 / 0.58 | — |
| GPT-6 Luna | 4,230 | 0.10 / 0.50 | 15 |
| MiniMax M3.1 Flash | 3,880 | 0.15 / 0.60 | — |
| Claude Haiku 5.5 | 3,850 | 0.10 / 0.50 | 15 |
| MiMo-V2.6-Pro | 3,260 | 0.435 / 0.87 | — |
| MiniMax M3 | 3,210 | 0.30 / 1.20 | — |
| Hy4 | 2,710 | 0.834 / 2.501 | 60 |
| GLM-5.3 | 2,640 | 1.40 / 4.40 | 60 |
| GPT-5.6 Luna | 2,050 | 0.20 / 1.20 | 15 |
| Hy4 preview | 1,350 | 0.834 / 2.501 | — |
| DeepSeek V4 Pro | 1,040 | 0.66 / 1.98 | 15 |
| MiniMax M4 | 790 | 0.80 / 3.10 | 15 |
| Kimi K3.1 Pro | 588 | 2.00 / 10.00 | — |
| Qwen4 Max | 463 | 1.50 / 4.50 | 15 |
| Step 5 | 426 | 1.00 / 2.70 | 15 |
| GLM-5.4 | 198 | 1.40 / 4.40 | 15 |
| Grok 4.7 | 169 | 2.00 / 6.00 | — |
| Qwen3.8 Max | 162 | 2.00 / 6.00 | — |
| Gemini 4 Argon | 142 | 4.00 / 20.00 | — |
| Kimi K3 | 98 | 3.00 / 15.00 | — |
| Beam Contributor | unlimited (limited time/region) | free | — |
| Iceman Contributor Free | unlimited (limited time/region) | free | — |
| SubQ Savant 1.4 Free | unlimited (limited time) | free | — |

**Diff vs 2026-10-25:** **DeepSeek V4.1 Flash 34,670 → 43,300**; **GLM-5.3 220 → 2,640** (price now $1.40/$4.40, no longer premium-burn by price but still 2,640); **Kimi K3.1 Pro 147 → 588**; **Gemini 4 Argon 440 → 142** and its 50% discount **expired 2026-11-30** (now full $4/$20). New rows: GLM-5.4 198, Qwen4 Max 463, MiniMax M4 790, Hy4 2,710, Hy4-Flash 60,700, LongCat-2.5 11,400, SubQ unlimited. Flat: Muse 45,300, MiMo-Flash 30,100, GLM-5.3-Flash 6,320, Qwen3.8 Flash 5,400, Qwen3.7 Plus 4,310 (was listed 4,300), Hy3 4,300, GPT-6 4,230, Haiku 3,850, MiMo-Pro 3,260 (was 3,250), MiniMax-M3 3,210, GPT-5.6 2,050, V4 Pro 1,040, Step 5 426 (was 430), Grok 169, Qwen3.8 Max 162, Kimi K3 98. **No price-discount modifiers remain on the page.**

**Policy #4 consequences:** sub-800 req/5h models (MiniMax M4 790, Kimi K3.1 Pro 588, Qwen4 Max 463, Step 5 426, GLM-5.4 198, Grok 169, Qwen3.8 Max 162, Gemini 142, Kimi K3 98) are unusable anywhere including hot-lane fallbacks. MiniMax also stays barred by policy #10.

## Stable Quota Facts (90-day TTL; last re-verified 2026-12-06)

- **Muse Spark 1.3/1.2 Contributor:** discounted pricing in exchange for permission to train future Meta models; availability limited to regions permitted by Meta's Geographic Use Policy; requires the workspace opt-in for paid training endpoints. Training-on-prompts accepted on any lane by user decision (Sep 24 2026).
- **DeepSeek:** ZDR agreement renewed — current agreement valid **through 2026-12-31** (renew before lapse). Prompts not used for training; 0-day retention footnote applies to V4.1 Flash / V4 Pro.
- **OpenAI (GPT-6/5.6 Luna):** abuse-monitoring logs generated for all API usage, retained up to 30 days; training not used.
- **Anthropic (Claude Haiku 5.5):** requests retained 30 days per Anthropic data policies.
- **MiMo (Xiaomi):** not used for training, 0-day retention.
- **ZDR/training flags from the model endpoint:** zdr=true for DeepSeek, GLM family, Hy3/Hy4/Hy4-Flash, Kimi, MiMo, MiniMax, Qwen, Step 5, LongCat; zdr=false for Gemini, GPT Lunmas, Claude Haiku, Grok; SubQ zdr=false; Muse training=true.
- **Beam Contributor / Iceman Contributor Free:** free for a limited time; long region-exclusion list (BY, CN/HK/MO, CU, IR, KP, RU, SY, VE, etc.); Beam/Iceman train on prompts; 30-day retention.
- **LongCat-2.5:** China-hosted; requires the Global region in the client.
- **Endpoints:** Go is served through `/zen/go/...` with `/v1/chat/completions`, `/v1/responses`, `/v1/messages` paths; Responses/Anthropic paths are where most tool-schema wiring defects appear.
- **Quota shape:** one combined 5h/week/month pool shared across all models; per-model req/5h figures are burn rates against that shared cap, not separate budgets.
- **Limit framing:** limits are expressed as monthly dollar amounts per model (Go plan), with 5h = 20% of that monthly limit and week = 50%; token prices are flat between Go and Go Plus, and **Go Plus** carries ~3× the allowances at the same prices (not the subscribed plan). Every response reports its own charge as `opencode.allowance`. Extra Usage can spill to Console balance.

## Per-Model Research

### opencode-go/deepseek-v4.1-flash
- as-of: 2026-12-06
- benchmarks: AA II **32 (max)** [(32.4 on v5.0.1 mirror)]; TB4.1 **32.3%**; TB4.0 33.8%; 184 tok/s; Design Arena Code 1342; AA Coding Agent **36.8** (DeepSeek harness); SWE-bench/LiveCodeBench: no independent row. (AA v5.0.2, 2026-12-04; benchleader.com/models/deepseek-v4-1-flash-1017)
- community: HN launch 2026-09-10; no new hands-on themes this cycle.
- go-route: **FLAGGED high.** **#50206 OPEN** — Go models emit malformed `<｜DSML｜>`/XML tool calls as plain text; recurred through 2026-11-28. #63966 TTFT p50 +93%/throughput −30% (2026-11-10) closed 2026-11-19 as capacity crunch. **#60530 OPEN** (Anthropic `/messages` ignores `output_config.effort`); **#63131 OPEN** (DSH setup omits reasoningEfforts). **#67394/#68314** sessions billed or executed as step-5 / GLM-5.3-Flash while 1017 was selected. #50761 (route-dependent ctx ceilings: novita 582k vs deepseek 970k) OPEN; #51201 closed 2026-10-29 as dup. #57033 (truncation) closed 2026-10-20, email-only, no commit; nothing since.

### opencode-go/muse-spark-1.3-contributor
- as-of: 2026-12-06
- benchmarks: AA II **37 (max)** [(36.6 v5.0.1)]; TB4.1 **33.3%**; 105 tok/s; Design Arena Code **1405**. Full multimodal. $0.10/$0.20. AA max row 48 from the old scale is not comparable and not servable (map stops at xhigh).
- community: praised visual/output quality (pelican-SVG HN 2026-09-03); no new hands-on agentic reports.
- go-route: **one open defect — #67943 (2026-12-03)**: a stale text-only override blocks PNG input despite an image/png catalog entry; #56665 (empty/garbled tool params when context is full); #50297 (MCP schemas >10 levels rejected). Contributor tier: region + workspace opt-in.
- failure shapes (intrinsic): overconfident "done" claims, looped file edits; no exposed thinking traces.

### opencode-go/claude-haiku-5-5
- as-of: 2026-12-06
- benchmarks: AA II **37 (max) / 35 (xhigh)** [(36.5 v5.0.1)]; TB4.1 **33.3%**, TB4.0 32.8 (max); SWE-bench Pro V2 87.2; 254 tok/s; Design Arena Code 1337. No LCB/CAI update.
- community: HN launch 2026-10-07 (`https://news.ycombinator.com/item?id=49996437`) — "designed for small edits"; delegating deep work "falls apart"; fast workhorse/subagent profile (intrinsic).
- go-route: **#63148** 403 "Endpoint is unavailable" on Nov 10–11 only, closed not-planned, **no recurrence after 2026-11-11**. #62555 OPEN (effort switch rewrites the prompt cache — cost, not correctness).

### opencode-go/gpt-6-luna
- as-of: 2026-12-06
- benchmarks: AA II **28 (max)** [(27.9 v5.0.1)]; TB4.1 **12.6%**; TB4.0 12.6%; CAI 25.9 (Codex harness); 149 tok/s; Design Arena Code 1310. text+image+pdf, 4,230 req/5h.
- community: supervised-worker profile with unsupervised-drift failures (intrinsic); silent-fallback reports.
- go-route: **FLAGGED low-medium** — #57046 (2026-10-19 country/region restriction) closed by design 2026-10-20; **#61614 OPEN** (hosted `web_search` silently dropped).

### opencode-go/gpt-5.6-luna
- as-of: 2026-12-06
- benchmarks: AA II **24 (max)** [(23.8 v5.0.1)]; TB4.1 **11.6%**; SWE-bench Verified 93.0 (Vals); 97 tok/s; Design Arena Code 1271. text+image+pdf, 2,050 req/5h.
- community: same luna-family presentation strengths; no new reports.
- go-route: standing geo gating (#47439, #45220, #41518); nothing since 2026-10-25.

### opencode-go/hy4
- as-of: 2026-12-06
- benchmarks: AA II **35** [(34.6 v5.0.1)]; TB4.1 **37.9%**, TB4.0 37.4%; 96 tok/s; Design Arena Code **1311**; no CAI row. text+image, 2,710 req/5h, $0.834/$2.501, canonical `tencent/hy4`.
- community: no OpenCode field reports of substance; #67171 favorable FR feedback.
- go-route: **clean** — added 2026-11-04 (#61709), no defect reports through 2026-12-06.

### opencode-go/glm-5.3
- as-of: 2026-12-06
- benchmarks: AA II **32 (max)** [(31.6 v5.0.1)]; TB4.1 **40.9%**, TB4.0 41.9; SWE-bench 95.4 / Pro V2 95.6; LiveCodeBench 80.5; AA Coding Agent **40.1** (OpenCode harness); 83 tok/s; Design Arena Code 1337. text-only, 2,640 req/5h, $1.40/$4.40.
- community: no new substantive reports.
- go-route: mostly clean — #57844 (CJK corruption umbrella) closed 2026-11-12; #61555 (ACP compact empty) closed.

### opencode-go/glm-5.3-flash
- as-of: 2026-12-06
- benchmarks: AA II **28 (max)** [(27.7 v5.0.1)]; TB4.1 **32.8%**, TB4.0 32.8; SWE-bench 92.0; LiveCodeBench 80.5; AA Coding Agent **38.9** (Claude Code harness); 111 tok/s (OpenRouter median, not AA); Design Arena Code 1321. text+image+video, 6,320 req/5h, $0.15/$0.50.
- community: no new reports.
- go-route: **history, partly open** — #62411 Polish text corrupted with CJK/Cyrillic on the Go route (closed as dup of #57844 after the fix); **#62900** degenerate repetition at very large context; #50146 long streams cut, closed 2026-10-21.

### opencode-go/glm-5.4
- as-of: 2026-12-06
- benchmarks: AA II **42 (max)**; TB4.1 **46.5%**; 101 tok/s; no CAI/Design Arena row; FrontierCode 28%. Sources conflict on TB (one aggregator shows TB4.0 11.4 — treat TB4.1 46.5 as the AA figure, TB4.0 unverified). text+image+pdf, 198 req/5h, $1.40/$4.40.
- community: added 2026-12-03; no bug reports.
- go-route: **clean/too new** — no OpenCode route reports.

### opencode-go/hy4-flash
- as-of: 2026-12-06
- benchmarks: AA II **24.0**; TB4.1 **11.8%**; no AA speed row; Design Arena Web 1272; 60,700 req/5h, $0.07/$0.281.
- community: none.
- go-route: **FLAGGED — #67525 OPEN**: UI shows "Hy4 flash Free" while the console logs step-5 429s and burns Go quota.

### opencode-go/mimo-v2.6-flash
- as-of: 2026-12-06
- benchmarks: AA II **27** [(26.8 v5.0.1)]; TB4.1 **23.7%**, TB4.0 22.7; 36 tok/s; no Design Arena row. text+image+audio+video, 30,100 req/5h, $0.14/$0.28.
- community: documented nested-conditional tool calls and cyclic grep-retry loops (intrinsic).
- go-route: **#60868 OPEN** — effort `xhigh` → 400 invalid JSON / "Param Incorrect"; #63064 closed coming_soon; #60916 closed.

### opencode-go/mimo-v2.6-pro
- as-of: 2026-12-06
- benchmarks: AA II **30** [(29.9 v5.0.1)]; TB4.1 **35.4%**, TB4.0 34.9; 56 tok/s; Design Arena Code 1370. Omnimodal, 3,260 req/5h, no effort knob.
- community: overthinking, 39–49 s time-to-first-answer (intrinsic); acceptable in deliberative seats.
- go-route: clean apart from the shared **#60868** effort defect.

### opencode-go/minimax-m4
- as-of: 2026-12-06
- benchmarks: AA II **47 (max)**; TB4.1 **56.1%** (56.6 vendor); 149 tok/s; Design Arena Code 1415; extremely verbose (~149k output tokens/task, $1.74/task).
- community: none specific.
- go-route: **#67971 OPEN PR** (no effort variants wired; M4/M3.1 always-think); #54801 OPEN. **Policy #10 ban stands; 790 req/5h is also sub-floor.**

### opencode-go/qwen4-max
- as-of: 2026-12-06
- benchmarks: AA II **43 (xhigh)**; TB4.1 47.5, TB4.0 48.5; 93 tok/s; Design Arena Code **1426**; LiveBench 2.0 Coding 69.8; no CAI row.
- community: none.
- go-route: no reports; serves Anthropic-style `/messages`. **463 req/5h — sub-floor / premium-burn.**

### opencode-go/step-5
- as-of: 2026-12-06
- benchmarks: AA II **40**; TB4.1 44.4; CAI 35.8 (Preview, Claude Code); 426 req/5h, $1.00/$2.70.
- community: no new reports.
- go-route: **FLAGGED via misroute** — #67394/#67525 report Go traffic silently executed as step-5 under another selected model. Sub-floor at 426.

### opencode-go/longcat-2.5
- as-of: 2026-12-06
- benchmarks: AA unranked; vendor TB 38.5, LCB 95.1; benchgap model-based TB4.1 estimate 33.0 (not a measurement); 11,400 req/5h, $0.30/$1.20, text+image.
- community: no reports.
- go-route: no reports; China-hosted, Global region required, 0-day retention.

### opencode-go/gemini-4-argon
- as-of: 2026-12-06
- benchmarks: AA II 52.56 on the old scale (pre-rebase); TB4.0 57.1; 80.75 tok/s.
- community: HN 2026-09-30 + 2026-10-13; no new coding-specific finding.
- go-route: Oct 2026 429 outage cleared; **142 req/5h and full $4/$20 since the discount expired 2026-11-30 → banned by policy #4.**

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

### zen stealth previews — seaglass / tidepool / tinsel alpha-free
- as-of: 2026-12-06
- benchmarks: **unmeasured and unidentified** — OpenCode lists them only as stealth models, free for a limited time, with no vendor or model card.
- go-route: seaglass **#67260 OPEN** (session stuck on fork); tidepool clean; tinsel clean but **delisted from aggregator feeds ~22h before 2026-12-06**. No go alias; unknown expiry (policy #11).

### Carried, stale, out of every chain (re-research before any promotion)
- `opencode-go/deepseek-v4-pro` (as-of 2026-12-06, re-verified route only): **FLAGGED** — #57397 OPEN (`oa-compat` turns `tool_search`/`web_search` into nameless functions); DSV3#1244 OPEN since 2026-04-24 (tool calls as text); 1,040 req/5h, $0.66/$1.98; needs Global region.
- `opencode-go/qwen3.8-flash` (2026-10-11): AA 40 old scale, 5,400 req/5h, image+video; route flags #45987 max-truncation, qwen-code#8003 long-ctx XML tool-call leak, #100854 hermes 404 — all stale, unconfirmed.
- `opencode-go/qwen3.7-plus` (2026-10-11): 4,310 req/5h, no independent benchmark of note.
- `opencode-go/qwen3.8-max` (2026-10-11): AA 43 old scale, 162 req/5h → premium-burn banned.
- `opencode-go/kimi-k3` (2026-10-11): AA 44 old scale, 98 req/5h → premium-burn banned.
- `opencode-go/grok-4.7` (2026-10-11): AA 46 old scale, 169 req/5h → permanently excluded (premium-burn, user-rejected).
- `opencode-go/minimax-m3.1-flash` / `-m3` (2026-10-11): policy #10 barred.
- `opencode-go/hy3` (2026-10-11): AA 23 old scale, 4,300 req/5h, text-only, route-PASS — reliability-first cheap option.
- `opencode-go/hy4-preview` (2026-10-11): text-only, 1,350 req/5h; superseded by hy4, expiry/preview watch.
- zen free ids (deepseek-v4.1-flash-free, mimo-v2.6-flash-free, nemotron-3.5-*, flint-40b-free, big-pickle, hy4-flash-free, iceman-free): no per-model research beyond availability; the paid `opencode-go` twins are preferred per policy #2.

## Doc Snapshots
- README Pantheon: fetched 2026-10-11 — **not re-fetched 2026-12-06** (inside the 90-day window, no role guidance in dispute). Role anchors unchanged: orchestrator delegation, oracle read-only judgment, designer aesthetics, fixer last-builder, librarian docs+pixels, explorer fast scout, council chorus.
- council.md: fetched 2026-10-25 — **not re-fetched 2026-12-06** (inside the 90-day window). Doctrine in force: councillors run permission-enforced read-only read/glob/grep; "seat quality outranks seat count"; finding-level overlap 52–62% same-model vs 37–46% cross-model; no intra-council critique (ADR-002); seat `model` accepts a string or ordered chain with a separate `variant`; synthesis lives under `presets.<name>.council.model`.

## Benchmark scale note
AA rebased the Intelligence Index to **v5.0.2 on 2026-10-27**. All figures above are v5.0.2 unless marked "(old scale)" or given in brackets as the v5.0.1 mirror. Do not compare across the rebase: the same model can move 10+ points (e.g. GLM-5.3 45 → 32, Haiku 41.25 → 37). AA publishes no model-level Coding Agent Index — the index is per harness+model pair, and GLM-5.4 / Qwen4 Max / MiniMax M4 / Hy4 had no row as of the 2026-12-04 snapshot.
