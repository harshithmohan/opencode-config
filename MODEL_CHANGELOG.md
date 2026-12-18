# Model Changelog

Append-only history of model assignment changes in
[`oh-my-opencode-slim.json`](config/oh-my-opencode-slim.json), newest entry first.
`/model-refresh` inserts one entry per run directly below this header (including
"no changes" entries); `MODEL_CHOICES.md` holds the current rationale snapshot.
Never rewrite or delete prior entries.

## 2026-12-18 — periodic refresh (Go roster shifts to DeepSeek 1214 + Muse Ember 1.1; dead muse-spark positions replaced; explorer fast SKU trial)

Scope: full `/model-refresh` of `/home/harshith/.config/opencode-go/oh-my-opencode-slim.json` (preset `opencode-custom`). Availability was re-derived (`opencode models` + `opencode api GET /api/model`) and quota was re-fetched from the Go console's Estimated Requests table (the `/v2/docs/console/go/` page now resolves to `/console/go`, with the live table in the embedded client script). Per-model research was reused for unchanged models within the 30-day window; fresh research and route checks covered the new/changed SKUs (`muse-ember-1.1`, `deepseek-v4.1-flash` 1214, `deepseek-v4.1-flash-fast`, `step-5`) and the watch-list. All existing `opencode-go/muse-spark-1.3-contributor` references were dead: that id disappeared from the live catalog, so oracle primary, designer primary, fixer fallback, observer fallback and council gamma all required replacement. No librarian or handyman lane is configured in this profile; docs now describe this `opencode-custom` roster (and the oracle chain mirrored in `~/.config/opencode/oh-my-opencode-slim.json`).

**Changes:**
- **Oracle primary (both profiles):** `opencode-go/muse-spark-1.3-contributor (xhigh)` → `opencode-go/muse-ember-1.1 (xhigh)`; fallback remains `opencode-go/claude-haiku-5-5 (xhigh)`. Mirrored into `/home/harshith/.config/opencode/oh-my-opencode-slim.json`, where only the oracle chain was touched. Why: the incumbent vanished from the Go catalog, and Ember 1.1 is the strongest policy-eligible quality-per-burn model — AA Intelligence **41** at `max`, TB4.1 **54.0%** (AA), Design Arena Code **1436/1437** preliminary, **215 tok/s**, **41,200 req/5h**, $0.07/$0.35, full text+image+video+pdf input, with `max` exposed. Gained: +4 AA, a dramatically stronger agentic/coding profile, non-training endpoint metadata (30-day retention, `zdr=false`, Meta geo-limited), and top-rung availability; lost: a little headroom (45,300 → 41,200 req/5h still leaves large margin), and a brand-new direct route whose launch drew third-party Responses/early-stop/XML-leak wrapper reports (`oh-my-pi` #22339 merged / #22423 open, CommandCode #1216, `opencode-cmd-provider` #376, `magpie` #9967). Watch Ember's knowledge/hallucination weakness and verbosity; fallback Haiku stays at `xhigh` for its mature route and speed.
- **Designer primary:** `opencode-go/muse-spark-1.3-contributor (xhigh)` → `opencode-go/muse-ember-1.1 (xhigh)`. Why: dead SKU replaced by the top eligible design model on the independent boards — Design Arena Code **1436/1437** preliminary, Website **1362**, Agentic 1246, plus AA 41 / TB4.1 54.0% / full multimodal / 41,200 req/5h at $0.07/$0.35. Gained: +4 AA, a major design-board and multimodal upgrade, and max-headroom at a hot-lane-safe burn far above the 800 floor; lost: the same route-maturity/watch caveats as oracle plus slightly lower req/5h than the former 45,300 row.
- **Designer fallback:** `opencode-go/gpt-5.6-luna (xhigh)` → `opencode-go/deepseek-v4.1-flash (high)` (now serving the 1214 snapshot). Why: gpt-5.6-luna was far behind the eligible field (AA 24, TB4.1 11.6%, Design Arena Code 1271, 2,050 req/5h), while the 1214 build brings AA **41**, Design Arena Code **1384** / Website **1313**, TB **57.0%** (BenchLeader round-up; version not stated), LiveBench 2.0 coding 67.3%, strong agents-and-tools behavior, image input, **43,330 req/5h**, and $0.15/$0.60. Gained: +17 AA, ~113 Design Arena Code points, vastly more headroom, and a DeepSeek family distinct from Meta primary; lost: pdf input on the fallback (primary already carries pdf/video) and accepts the open high-severity **#50206** DSML tool-call leak as a fallback risk. Run at `high`.
- **Fixer fallback:** `opencode-go/muse-spark-1.3-contributor (high)` → `opencode-go/muse-ember-1.1 (high)`; primary remains `opencode-go/deepseek-v4.1-flash (high)`, which now serves the 1214 snapshot. Why: the old fallback was gone; the user kept DeepSeek primary for the tool-heavy repair loop (AA **41**, agents & tools 77, LiveBench 2.0 coding 67.3%, TB 57.0%, parallel tool calls, **43,330 req/5h**, `high` effort) and paired it with the family-diverse Meta rescue (AA **41**, TB4.1 **54.0%**, Design Arena Code **1436/1437**, full image+video+pdf, **215 tok/s**, **41,200 req/5h**, $0.07/$0.35) at `high`. Gained: a live, top-tier rescue matching the primary on AA while adding full multimodal and stronger design/code boards; lost: nothing relative to the dead slot, but both positions now carry re-checkable route caveats (DeepSeek `#50206` open; Ember direct-route wrapper reports/geo limits).
- **Orchestrator fallback:** `opencode-go/gpt-6-luna (high)` → `opencode-go/hy4 (high)`; primary remains `opencode-go/deepseek-v4.1-flash (high)` (1214 snapshot). Why: gpt-6-luna (AA 28, TB4.1 12.6%, open `#61614` hosted `web_search` silently dropped, supervised-worker drift profile) was a weak rescue, while hy4 gives AA **35**, TB4.1 **37.9%**, Design Arena Code 1311, image input, 96 tok/s, **2,710 req/5h**, $0.834/$2.501, and a clean Go route with `high` as its top rung. Gained: +7 AA, +25 TB points, a clean-route family-distinct rescue, and orchestrator `{DeepSeek, Tencent}` remains disjoint from oracle `{Meta, Anthropic}`; lost: gpt-6-luna's pdf input, which neither the primary nor this delegation lane needs. DeepSeek's `#50206` high-severity flag remains accepted with supervision/resumability.
- **Explorer primary and fallback (full lane change):** `opencode-go/deepseek-v4.1-flash (high)` → `opencode-go/deepseek-v4.1-flash-fast (high)`, and `opencode-go/mimo-v2.6-flash` → `opencode-go/glm-5.3-flash (high)`. Why: the user explicitly chose fast primary with GLM fallback after being shown the risks. The fast SKU (released **2026-12-15**) is the same canonical DeepSeek V4.1 Flash 1214 under a faster serving profile, with verified `{low,high,max}` variants and text+image input; `high` keeps probing snappy. **Open burn risk:** fast is absent from the Estimated Requests table, lists at $0.30/$1.20 (2× base) with a $20 allowance, and has no published req/5h figure. **Open route risk:** **`#71644`** (opened 2026-12-16) reports HTTP 400 "Failed to parse the request body as JSON" at a ~48 KiB/16 KiB body boundary; being the same canonical 1214 model (only serving speed and price differ), its quality evidence is the shared 1214 snapshot (AA 41, TB 57.0% BenchLeader, LiveBench 2.0 coding 67.3%, Design Arena Code 1384); no separate benchmark is expected. GLM-5.3-Flash supplies the measured rescue at AA **28**, TB4.1 **32.8%**, SWE-bench 92.0, LiveCodeBench 80.5, AA Coding Agent 38.9, 111 tok/s, **6,320 req/5h**, image+video, $0.15/$0.50, ZDR, with its old `#62411`/`#62900` reports now closed; it beats the old MiMo primary (no independent benchmark suite, 36 tok/s, cyclic grep-retry loops, open `#60868` xhigh→400). Gained: a faster 1214 trial in the latency lane, independent benchmarks and ~3× decode in the fallback, and a family-diverse rescue far above the floor; lost: verified burn and route stability in the primary slot. The burn-published base `opencode-go/deepseek-v4.1-flash (high)` remains the named alternative if either fast risk becomes blocking.
- **Observer (still dormant):** primary `opencode-go/mimo-v2.6-flash` → `opencode-go/muse-ember-1.1 (high)`; fallback `opencode-go/muse-spark-1.3-contributor (high)` → `opencode-go/mimo-v2.6-flash` (no variant). Why: observer stays disabled per policy #12 because the orchestrator chain includes image input (`deepseek-v4.1-flash` and `hy4` are both text+image), but the dormant chain had to lose the dead SKU and should put the strongest multimodal reader first. Ember brings AA 41, full image+video+pdf, 41,200 req/5h at $0.07/$0.35; MiMo fallback is omni-modal, 30,100 req/5h, and has `variants={}`, so no effort setting is attached and `#60868` xhigh→400 cannot trigger. Gained: a live, top-quality multimodal chain if observer is ever enabled; lost: nothing against the dead fallback.
- **Council gamma:** `opencode-go/muse-spark-1.3-contributor (xhigh)` → `opencode-go/muse-ember-1.1 (max)`; alpha `opencode-go/claude-haiku-5-5 (xhigh)` and beta `opencode-go/mimo-v2.6-pro` (plain string, no variant) unchanged. Why: dead SKU replaced by the highest eligible council ceiling — AA **41** at `max`, TB4.1 **54.0%**, Design Arena Code **1436/1437**, full multimodal, **41,200 req/5h**, $0.07/$0.35; Ember's live map exposes `max`, and policy #7 permits `max` for council. Gained: +4 AA and top-rung availability where the old SKU capped at `xhigh` (and no longer exists); lost: route-maturity comfort (direct OpenCode route appears clean, wrapper reports watched), while seat families remain Anthropic/Xiaomi/Meta.
- **Council synthesis:** `opencode-go/gpt-5.6-luna (max)` → `opencode-go/hy4 (high)`. Why: the old synthesizer was ten-plus AA points behind the eligible field (AA 24, TB4.1 11.6%, 2,050 req/5h) while holding the config's last non-oracle `max` slot; hy4 at `high` (its top rung — the map is `{none,high}`) is AA **35**, TB4.1 **37.9%**, 2,710 req/5h, image-capable, clean-route, and family-distinct from all three seats (Tencent). Gained: a materially stronger synthesis, removal of the extra non-oracle `max`, and a fourth distinct family; lost: nothing operational (output is text; pdf/video are irrelevant to merging replies).

**No change (kept):** orchestrator primary (`opencode-go/deepseek-v4.1-flash (high)`, now serving 1214), oracle fallback (`opencode-go/claude-haiku-5-5 (xhigh)`), fixer primary (`opencode-go/deepseek-v4.1-flash (high)`, now serving 1214), council alpha (`opencode-go/claude-haiku-5-5 (xhigh)`) and beta (`opencode-go/mimo-v2.6-pro`), observer disabled (`disabled_agents: ["observer"]` — orchestrator still image-capable). No librarian or handyman lane exists in this profile; docs now omit those stale rows. Config JSON validated after every lane edit; both edited configs parse cleanly.

**Availability diff vs 2026-12-06:** NEW `opencode-go/muse-ember-1.1` {minimal,low,medium,high,xhigh,max} in=[text+image+video+pdf] (Meta, released 2026-12-16, `max` exposed, 41,200 req/5h, $0.07/$0.35, non-training, 30-day retention, `zdr=false`, Meta geo-limited); `opencode-go/deepseek-v4.1-flash-fast` {low,high,max} in=[text+image] (released 2026-12-15, same canonical 1214, not in req/5h table, $0.30/$1.20, $20 allowance, `zdr=true`); zen `opencode/muse-ember-1.1-free` {minimal,low,medium,high,xhigh,max} in=[text+image+video+pdf], `opencode/flint-v1.1-free` {} in=[text], `opencode/subq-savant-1.4-free` {low,high,max} in=[text+image+pdf]. CHANGED `opencode-go/deepseek-v4.1-flash` now the **1214** snapshot (canonical `deepseek/deepseek-v4.1-flash-1214`, released 2026-12-14, `{low,high,max}`, 43,330 req/5h, base price $0.15/$0.60 and 100 allowance unchanged); `opencode-go/step-5` gained variants {low,medium,high,xhigh,max} (was `{}`), req/5h row rose to 1,704, price $1.00/$2.70; `opencode-go/qwen4-max` gained video input (text+image+video). REMOVED `opencode-go/muse-spark-1.3-contributor`, `opencode-go/muse-spark-1.2-contributor`, `opencode-go/hy3`, `opencode-go/hy4-preview`, zen `opencode/seaglass-alpha-free`, `opencode/tidepool-alpha-free`, `opencode/tinsel-alpha-free`, `opencode/flint-40b-free`. Quota-table-only rows not in the live catalog: GLM-5.2 (880), MiMo-V2.5 (30,100), MiMo-V2.5-Pro (3,250); `opencode-go/muse-spark-1.2-contributor` also vanished from the quota table.

**Quota diff vs 2026-12-06:** **Muse Spark 1.3 Contributor (45,300) removed → Muse Ember 1.1 41,200** new at $0.07/$0.35 (60 allowance), fresh + Meta region flags. **DeepSeek V4.1 Flash 43,300 → 43,330** and renamed **1214** with base price/allowance unchanged; **DeepSeek V4.1 Flash Fast** new at $0.30/$1.20 with $20 allowance and **no req/5h row**. **Step 5 426 → 1,704 req/5h** (4×, now clears the 800 floor, `limitedTime`, variants expanded, $1.00/$2.70). **Gemini 4 Argon 142 → 220** (still sub-floor; $4/$20; its old discount remains expired). **Kimi K3 98 → 110**; **Qwen3.8 Max 162 → 160**; **Qwen4 Max 463 → 460**; **DeepSeek V4 Pro 1,040 → 1,050**; **MiMo-V2.6-Pro 3,260 → 3,250**; everything else essentially flat (Hy4-Flash 60,700 · MiMo-Flash 30,100 · LongCat-2.5 11,400 · GLM-5.3-Flash 6,320 · Qwen3.8 Flash 5,400 · Qwen3.7 Plus 4,300 · GPT-6 4,230 · MiniMax M3.1 Flash 3,880 · Haiku 3,850 · MiniMax M3 3,200 · Hy4 2,710 · GLM-5.3 2,640 · GPT-5.6 2,050 · GLM-5.4 198 · Grok 169 · Kimi K3.1 Pro 588 · MiniMax M4 790; hy3/hy4-preview/glm-5.3? no). **No discount modifiers remain**; weekday peak factor 2× applies to DeepSeek V4.1 Flash and V4 Pro during 01:00–04:00 and 06:00–10:00 UTC (burn headwind, not a discount). DeepSeek ZDR agreement runs through **2026-12-31** (renewal watch).

**Benchmark deltas that mattered:** `muse-ember-1.1` entered with **AA Intelligence 41 at max** (40.8 unrounded), **TB4.1 54.0%** (AA; BenchmarkAlmanac xhigh/Muse Code 47.3%), TB-Science 27.1%, **215 tok/s**, ~95.9k output tokens and ~7.4 min/task, ≈$0.077/task, Design Arena Code **1436/1437** preliminary (top eligible), Website 1362, Agentic 1246; weakness: knowledge/hallucination (AA-Omniscience accuracy 25.0%, hallucination 24.2%) and verbosity. `deepseek-v4.1-flash` 1214 jumped from the 1017's 32 to **AA 41** (BenchLeader v5.0.1 mirror 40.6), BenchLeader launch round-up **Terminal-Bench 57.0%** (version unstated; vendor TB4.1 61.1% not independent), LiveBench 2.0 **70.2%** / coding 67.3%, Vals 61.5, Design Arena Code **1384**, AA-Briefcase 1635, but is very verbose (~208k output tokens/index task) and stays route-flagged (`#50206` open through 12-17 on the 1214 build; new `#71644` fast body-size 400). `step-5` re-research: AA 40, TB4.1 44.4%, FrontierCode 25.1%, AA-Briefcase 1479, AutomationBench 65.5%, TB-Science 22.9%, price $1/$2.70; the 1,704 req/5h row clears the floor but is dominated by Ember's AA 41 at 24× more headroom and retains misroute history (`#67525` open, `#67394` closed). Unchanged models reused cached Dec 6 benchmarks: Haiku 5.5 AA 37/35 xhigh, TB4.1 33.3; Hy4 AA 35, TB4.1 37.9; GLM-5.3-Flash AA 28, TB4.1 32.8; MiMo-Pro AA 30, TB4.1 35.4; MiMo-Flash AA 27, TB4.1 23.7; GPT-6 Luna AA 28, TB4.1 12.6; GPT-5.6 Luna AA 24, TB4.1 11.6. Route re-checks: `#62555` still open (Haiku effort/cache cost), `#60868` still open (MiMo xhigh→400; no variant set on either MiMo chain position), `#61614` open (GPT-6 hosted web_search dropped, not in chains), `#67525` open (Hy4 Flash/step-5 misroute, Hy4 Flash not in chains), `#62411`/`#62900`/`#63148`/`#67394` closed; DeepSeek `#54861`, `#60530`, `#63131`, `#50761`, `#55378`, `#72019`, `#57344` remain open alongside `#50206`. DeepSeek fast shares the 1214 row by design (same canonical model, faster at 2× price; no separate benchmark expected). Doc snapshots (`README.md` Pantheon fetched 2026-10-11, `council.md` fetched 2026-10-25) remain inside the 90-day window and were not re-fetched. `MODEL_CHOICES.md` rewritten as the 2026-12-18 current-state snapshot for this `opencode-custom` roster; `MODEL_EVIDENCE_CACHE.md` refreshed with fresh availability/quota snapshots and new as-of entries.

## 2026-12-06 — periodic refresh (AA scale rebase; two fallbacks off stale routes; council synthesis leaves the max rung)

Scope: full `/model-refresh`. Availability re-derived (`opencode models` + `opencode api GET /api/model`) and quota re-fetched (`/v2/docs/console/go/#estimated-requests`); every per-model research entry was >30 days old, so benchmarks, community reports and Go-route reliability were re-researched pool-wide. Three lanes changed; every other chain kept.

**Changes:**
- **Explorer fallback:** `opencode-go/mimo-v2.6-flash` → `opencode-go/glm-5.3-flash (high)`. Why: the incumbent had zero independent benchmarks, 36 tok/s decode, documented cyclic grep-retry loops, and an open `xhigh`→400 defect (#60868) — a poor rescue for a lane that runs grep/AST sweeps. GLM-5.3-Flash brings AA 28 / TB4.1 32.8% at 111 tok/s for 4.8× the burn (30,100 → 6,320 req/5h, still 8× the hot-lane floor). Gained: independent benchmarks, 3× decode, a measured coding profile. Lost: 24k req/5h of headroom in a fallback slot, and the id carries a closed CJK-glyph corruption history (#62411) plus a large-context repetition report (#62900) now on the watch-list.
- **Designer fallback:** `opencode-go/gpt-5.6-luna (xhigh)` → `opencode-go/hy4 (high)`. Why: the incumbent was the weakest candidate in the slot on both axes that matter for UI work — AA 24 and Design Arena Code 1271, the lowest of any eligible model — and TB4.1 11.6% made it a poor second pair of hands. hy4 gives AA 35 / TB4.1 37.9% / DA Code 1311 for 1.32× the burn (2,050 → 2,710). Gained: +11 AA, +40 DA Elo, a clean route, image input kept. Lost: pdf input (irrelevant here), and a one-month-old model now sits in a hot lane before design-specific field feedback exists.
- **Council synthesis:** `opencode-go/gpt-5.6-luna (max)` → `opencode-go/hy4 (high)`. Why: synthesis is one judgment+writing call, and the synthesizer was 11 AA points behind the best eligible non-premium model while holding the config's last non-oracle `max` slot. hy4 at `high` (its top rung — the map is {none, high}) is AA 35 at 2,710 req/5h, family-distinct from all three seats. Gained: a materially stronger synthesis, no `max` outside oracle, and a fourth distinct family. Lost: nothing operational — the output is text, so hy4's missing pdf does not matter.

**No change (kept):** orchestrator (`opencode-go/deepseek-v4.1-flash (high) → opencode-go/gpt-6-luna (high)`), oracle (`opencode-go/muse-spark-1.3-contributor (xhigh) → opencode-go/claude-haiku-5-5 (xhigh)`), explorer primary (`opencode-go/deepseek-v4.1-flash (high)`), librarian (`opencode-go/muse-spark-1.3-contributor (xhigh) → opencode-go/deepseek-v4.1-flash (high)`), designer primary (`opencode-go/muse-spark-1.3-contributor (xhigh)`), fixer (`opencode-go/deepseek-v4.1-flash (high) → opencode-go/muse-spark-1.3-contributor (high)`), council seats alpha `opencode-go/claude-haiku-5-5 (xhigh)` / beta `opencode-go/mimo-v2.6-pro` / gamma `opencode-go/muse-spark-1.3-contributor (xhigh)`, observer (dormant). The fixer inversion (muse primary, DeepSeek fallback) was evaluated on the new AA scale — muse is +5 AA at ~equal burn — and **declined by the user**: decode 184 → 105 tok/s is the wrong trade in the most iteration-heavy lane, and the muse fallback already covers DeepSeek's #50206 corruption case. The orchestrator fallback (gpt-6-luna → hy4) was also proposed and declined, keeping pdf input and an OpenAI rescue in the delegation lane.

**Availability diff vs 2026-10-25:** NEW `opencode-go/glm-5.4` {low,high,max} text+image+pdf; `opencode-go/hy4` {none,high} text+image; `opencode-go/hy4-flash` {none,high} text+image; `opencode-go/longcat-2.5` {} text+image; `opencode-go/qwen4-max` {none,low,high,xhigh} (Anthropic-style `/messages`); `opencode-go/minimax-m4` {low…max}; `opencode-go/subq-savant-1.4-free` {low,high,max} text+image+pdf; `opencode-go/beam-contributor` {low…max} text-only; zen `opencode/seaglass-alpha-free`, `opencode/tidepool-alpha-free`, `opencode/tinsel-alpha-free`, `opencode/hy4-flash-free`, `opencode/iceman-free`. CHANGED: `deepseek-v4.1-flash` is now explicitly the **1017** snapshot (canonical `deepseek/deepseek-v4.1-flash-1017`, released 2026-10-17, variants low/high/max); `grok-4.7` lost pdf input; `step-5-preview` → **`step-5`** (no variants, text+image+video); `gemini-4-argon` discount lapsed. REMOVED: `mimo-v2.5`, `mimo-v2.5-pro`, `kimi-k2.7-code`, `glm-5.2`, `longcat-2.0`, `opencode-go/beam-free`, `step-5-preview`, zen `glm-5.3-flash-free`, `nemotron-3-ultra-free`, zen `beam-free`.

**Quota diff vs 2026-10-25:** **DeepSeek V4.1 Flash 34,670 → 43,300 req/5h**; **GLM-5.3 220 → 2,640** (list price now $1.4/$4.4); **Kimi K3.1 Pro 147 → 588**; **Gemini 4 Argon 440 → 142 and its 50% discount expired 2026-11-30** (now full $4/$20). New rows: GLM-5.4 198, Qwen4 Max 463, MiniMax M4 790, Hy4 2,710, Hy4-Flash 60,700, LongCat-2.5 11,400, SubQ Savant 1.4 Free unlimited. Everything else flat (Muse 45,300 · MiMo-Flash 30,100 · GLM-5.3-Flash 6,320 · Qwen3.8 Flash 5,400 · Qwen3.7 Plus 4,310 · Hy3 4,300 · GPT-6 4,230 · Haiku 3,850 · MiMo-Pro 3,260 · MiniMax-M3 3,210 · GPT-5.6 2,050 · V4 Pro 1,040 · Step 5 426 · Grok 169 · Qwen3.8 Max 162 · Kimi K3 98). **No discount modifiers remain anywhere on the page.** DeepSeek ZDR agreement now runs through **2026-12-31**.

**Benchmark deltas that mattered:** AA rebased its Intelligence Index to **v5.0.2 on 2026-10-27**; every score shifted down and the cached 45-class figures are not comparable. On the new scale the eligible ranking reads Haiku 5.5 37 = Muse 37 > Hy4 35 > DS V4.1 Flash 32 = GLM-5.3 32 > MiMo-Pro 30 > GLM-5.3-Flash 28 = GPT-6 28 > GPT-5.6 24, with the banned tier above it (MiniMax M4 47, Qwen4 Max 43, GLM-5.4 42, Step 5 40). Design Arena Code puts Muse at 1405, Qwen4 Max 1426, MiMo-Pro 1370, Haiku/GLM-5.3 1337, GLM-5.3-Flash 1321, Hy4 1311, GPT-6 1310, GPT-5.6 1271. AA publishes no model-level Coding Agent Index (it is harness-paired); GLM-5.4, Qwen4 Max, MiniMax M4 and Hy4 have no CAI row yet.

## 2026-10-25 — periodic refresh (oracle re-ranked on quality-per-burn; council alpha off the flagged route; effort alignment)

Scope: full `/model-refresh`. Availability re-derived (`opencode models` + `opencode api GET /api/model`) and quota re-fetched (`/docs/go`); benchmarks, community reports and Go-route reliability re-researched for the models touched by this cycle (haiku, v4.1-flash, v4-pro, both lunas, step-5, gemini-4-argon, kimi-k3.1-pro, minimax-m3.1-flash, the two new free ids). Four lanes changed; every other chain kept.

**Changes:**
- **Oracle (position swap):** `opencode-go/claude-haiku-5-5 (xhigh)` → `opencode-go/muse-spark-1.3-contributor (xhigh)` as **primary**, and muse → haiku as **fallback**. Why: the chain had its stronger model in the second position on every axis — AA 45 vs 41.25 at xhigh, and **45,300 vs 3,850 req/5h** — while policy #1 puts the best model that fits quota in first position; fresh community evidence sharpened this (haiku's HN launch thread: "designed for small edits", delegating deep work to it "just falls apart"), which is the oracle's exact job description. Gained: +3.75 AA points and 12× the burn headroom in the first position, plus pdf/audio input for artifact review. Lost: the non-contributor model is no longer first (muse trains on prompts — accepted any-lane since Sep 24 2026), and muse rises to 7 chain slots / 3 of them primaries, so one Meta-contributor outage now degrades three primaries at once (each has a fallback).
- **Council alpha:** `opencode-go/deepseek-v4-pro` → `opencode-go/claude-haiku-5-5 (xhigh)`. Why: `docs/council.md` (re-fetched) confirms councillors run **read-only codebase tools**, so a tool-path defect corrupts a vote rather than being theoretical — and v4-pro's flags are unchanged-to-worse: #42090 closed **unfixed** (re-reported as #57397, open), DSV3#1244 (tool calls emitted as text) still open upstream, #58027 recurred 2026-10-22. Haiku is route-clean with zero reports since release. Gained: the last flagged seat in the council is gone and the seat gains burn headroom (3,850 vs 1,050 req/5h, ~3.7×). Lost: v4-pro's stronger pure-correctness reputation (TB2.1 87.9, SWE-bench Verified 80.6%) — it stays the named revert once a verified Go-route fix lands.
- **Librarian primary variant:** `opencode-go/muse-spark-1.3-contributor (high)` → `(xhigh)`. Why: `high` is the one rung AA has never measured for this model, while `xhigh` is where the 45 came from; at 45,300 req/5h the extra thinking tokens are economically irrelevant and the lane is network-latency-dominated anyway. Gained: the lane's primary now runs its measured, best-served effort. Lost: nothing material (slightly longer turns).
- **Council gamma variant:** `opencode-go/muse-spark-1.3-contributor` (harness default) → `(xhigh)`. Why: same unmeasured-default problem; `xhigh` is the highest variant the Go route actually exposes for this id. Note: `max` (AA 48) was attempted first and **reverted before write-back** — the live variant map is `{minimal,low,medium,high,xhigh}`, so a `max` setting would have been silently ignored.

**No change (kept):** orchestrator (`deepseek-v4.1-flash (high) → gpt-6-luna (high)`), explorer (`deepseek-v4.1-flash (high) → mimo-v2.6-flash`), designer (`muse-spark-1.3-contributor (xhigh) → gpt-5.6-luna (xhigh)`), fixer (`deepseek-v4.1-flash (high) → muse-spark-1.3-contributor (high)`), librarian fallback (`deepseek-v4.1-flash (high)`), council beta (`mimo-v2.6-pro`), council synthesis (`gpt-5.6-luna (max)`), observer (dormant — orchestrator primary still image-capable).

**Availability diff vs 2026-10-11:** NEW `opencode-go/gemini-4-argon` (low/medium/high, text+image+video+audio+pdf — renamed from a Contributor id), NEW `opencode-go/kimi-k3.1-pro` (low/high/max, text+image+video), NEW `opencode-go/minimax-m3.1-flash` (low→max, text+image+video), NEW `opencode-go/beam-free` + zen `opencode/beam-free` (low→max, text-only), NEW zen `opencode/deepseek-v4.1-flash-free` (low/high/max, text+image), zen `opencode/glm-5.3-flash-free`, `opencode/nemotron-3.5-lightning-free`, `opencode/nemotron-3.5-super-vl-free`, `opencode/nemotron-3-ultra-free`, `opencode/flint-40b-free`, `opencode/big-pickle`, `opencode/mimo-v2.6-flash-free`, NEW `opencode-go/iceman-contributor-free` (no variants, text — list membership/identity unconfirmed). REMOVED: `space-bunny`(+`-free`), `longcat-2.5-preview-free`, `deepseek-v4-flash`, `step-5-preview-free` → `step-5-preview` (now paid), `minimax-m2.7`, `exo-free`, `ling-2.6-flash-free`, `muse-spark-1.3-contributor-free`, `grok-4.6`. **`opencode-go/deepseek-v4-pro` now exposes variants {high,max}** and `muse-spark-1.3-contributor` exposes {minimal…xhigh} (no max).

**Quota diff vs 2026-10-11:** **no usage multipliers exist anywhere** — the multiplier column is gone from `/docs/go`. **DeepSeek V4.1 Flash 26,000 → 34,670 req/5h** (monthly cap now $80; peak windows 01:00–04:00 and 06:00–10:00 UTC weekdays). New rows: Gemini 4 Argon 440 (50% off through 2026-11-30), Kimi K3.1 Pro 147, MiniMax M3.1 Flash 3,880, Beam Free unlimited (limited time/region), LongCat-2.0 11,400, Kimi K2.7 Code 1,350. **DeepSeek ZDR agreement expires 2026-10-31.** Everything else flat (Muse 45,300 · MiMo-Flash 30,100 · GLM-5.3-Flash 6,320 · GPT-6 Luna 4,230 · Haiku 3,850 · MiMo-Pro 3,250 · GPT-5.6 Luna 2,050 · V4 Pro 1,050 · Step 5 430 · GLM-5.3 220 · Grok 4.7 169).

**Benchmark deltas that mattered:** AA now scores `DeepSeek V4.1 Flash 1017 (Max)` at Intel 45.10 / TB4.0 33.8% (base slug rows read 39–40; whether Go serves the 1017 snapshot is unverified); Step 5 Preview got its first independent agentic figure (TB4.0 33.3%, Intel 43.73, 430 req/5h); every genuinely stronger new model landed in the banned class (Gemini 4 Argon 52.56, Kimi K3.1 Pro 55.09, MiniMax M3.1 Flash policy-barred) — so the eligible pool did not grow this cycle.

## 2026-10-11 — periodic refresh (fixer fallback de-risked; oracle primary → claude-haiku-5-5)

Scope: full `/model-refresh`. Availability re-derived (`opencode models` + `opencode api GET
/api/model`) and quota re-fetched (`/docs/go`); only changed/new models re-researched (the two
new SKUs). Every other chain kept.

**Change:**
- **Fixer fallback:** `opencode-go/qwen3.8-flash (medium)` → `opencode-go/muse-spark-1.3-contributor (high)`.
  Why: the Oct-6 snapshot deferred this exact evaluation ("the quality-per-burn standout — a
  candidate to evaluate next refresh"). Muse wins quality-per-burn (AA 45 xhigh vs qwen 40;
  **45,300 vs 5,400 req/5h** headroom), is route-clean, and removes the config's last
  route-flagged chain position. Gained: a higher-quality, far-higher-headroom, clean-route
  fallback. Lost: the Alibaba family slot in this lane (both fixer positions now run families
  used elsewhere), and muse-spark-1.3 concentration rises to 6 slots (Contributor SKU — trains
  on prompts, accepted any-lane). The displaced `opencode-go/qwen3.8-flash (medium)` remains the
  named non-contributor privacy alternative/revert, but its Go-route flags are still open.
- **Oracle primary:** `opencode-go/gpt-6-luna (xhigh)` → `opencode-go/claude-haiku-5-5 (xhigh)`.
  Why: on quality-per-burn (the mandate's metric) haiku beats luna by ~7–9 AA points at *every*
  effort tier (xhigh 41 vs 34; max 43 vs 37) at slightly *less* burn (3,850 vs 4,230 req/5h), and
  it **clears the config's only cross-lane family overlap** (gpt-6-luna sat at both orchestrator
  fallback and oracle primary) — oracle is now {Anthropic, Meta-muse} vs orchestrator
  {DeepSeek, OpenAI}. The "workhorse, not deep reasoner" caveat did **not** count against haiku:
  luna carries the same supervised-worker profile, and the oracle seat is read-only advice.
  Gained: a stronger primary and better family isolation. Lost: a field-proven model — haiku is
  ~4 days old with no Go-route history; the fallback (muse-spark-1.3, AA 45) is stronger than
  both, and `gpt-6-luna (xhigh)` is the named flip-back if field reports disappoint.

**No change (kept):** orchestrator (`deepseek-v4.1-flash → gpt-6-luna`), explorer
(`deepseek-v4.1-flash → mimo-v2.6-flash`), librarian
(`muse-spark-1.3-contributor → deepseek-v4.1-flash`), designer
(`muse-spark-1.3-contributor (xhigh) → gpt-5.6-luna (xhigh)`), observer (dormant), council
(alpha `deepseek-v4-pro` / beta `mimo-v2.6-pro` / gamma `muse-spark-1.3-contributor`,
synthesis `gpt-5.6-luna (max)`).

**Availability diff vs 2026-10-06:** NEW `opencode-go/claude-haiku-5-5` (variants none→max,
text+image+pdf); NEW `opencode-go/step-5-preview-free` + zen `opencode/step-5-preview-free`
(low/medium/high, text+image+video); the zen free pool gained `opencode/exo-free` (listed but
dead — HTTP 410 ModelDeprecated, #54209) and lost `opencode/fledge-alpha-free`;
`opencode-go/longcat-2.0` variant map went {low,medium,high} → {} (metadata-only; AA 19). All
8 config models remain present with valid variants.

**Watched, not promoted:** `step-5-preview-free` (AA 44 independent, but coding numbers
vendor-only and community reports failures on large PRs; free window ~Oct 15 — policy #11);
`space-bunny` (still zero independent benchmarks; OpenRouter delisted Oct 5); `hy4-preview`
(still rolling). `claude-haiku-5-5` left this list — promoted to oracle primary (see Change).

**Watch-list refresh:** every Oct-6 route flag is still OPEN, no fix — `deepseek-v4.1-flash`
#51990; `deepseek-v4-pro` #1244/#42090; `qwen3.8-flash` #45987/#8003/#100854; GPT-Luna region
403; GLM-5.3-Flash serving still not stabilizing. Quota: still no multipliers anywhere; the
Kimi K2.6 row re-appears in the `/docs/go` table (1,150/$60) but is not in the catalog.

## 2026-10-06 — full refresh (mimo-v2.6-pro leaves oracle; librarian/observer fallbacks de-free'd; xhigh opened to daily lanes)

Scope: full `/model-refresh`, triggered by the user directive to move away from
opencode-go/mimo-v2.6-pro ("It's thinking a lot in loops"). Availability diff vs Sep 27:
opencode-go/glm-5.1 and opencode-go/kimi-k2.6 were removed from the catalog; the free
opencode-go/space-bunny-free became the paid opencode-go/space-bunny ($0.15/$0.60, 3,130
req/5h, $30/m cap, variants low→max) with a zen free sibling retaining the old SKU;
qwen3.8-flash gained a `none` variant; six new zen free models appeared (big-pickle,
fledge-alpha-free, ling-3.0-flash-fin-free, ling-3.1-flash-free, nemotron-3-ultra-free,
nemotron-3.5-lightning-free) — none promoted. Quota re-fetch: new **Go Plus $40/mo** tier
above the $10 Go plan; DeepSeek ZDR window extended to **Oct 31 2026**; deepseek-v4.1-flash's
"4x · Ends Sep 27" multiplier expired → flat permanent 26,000 req/5h; no per-model multipliers
anywhere in the catalog. Go-route re-verify: deepseek-v4-pro and qwen3.8-flash still flagged;
**new** intermittent opaque 400 on deepseek-v4.1-flash (#51990); gpt-5.6-luna/gpt-6-luna clean.

- **oracle: opencode-go/mimo-v2.6-pro → opencode-go/gpt-6-luna (xhigh)**; **fallback
  opencode-go/deepseek-v4-pro (high) → opencode-go/muse-spark-1.3-contributor (xhigh)**.
  Gained: a route-clean lead with a real effort ladder (mimo-pro runs bare and pays a 39–49s
  time-to-first-answer overthinking tax) and a third-family (Meta-muse) fallback that no
  longer depends on deepseek-v4-pro's unresolved Go-route tool-call flag. Lost: mimo-pro's
  AA 46 ceiling and deepseek-v4-pro's strongest-verified correctness (TB2.1 87.9 / SWE 80.6 /
  LCB 93.5) — both surrendered for route reliability; accepted the gpt-6-luna family overlap
  with the orchestrator fallback.
- **librarian: fallback opencode-go/longcat-2.5-preview-free (high) → opencode-go/deepseek-v4.1-flash (high)**
  — primary opencode-go/muse-spark-1.3-contributor (high) unchanged. Gained: a route-clean
  non-contributor rescue with image input and the config's fastest decode. Lost: the
  zero-burn free fallback (longcat had an unverified ~Oct 9 expiry, zero benchmarks, and an
  untested route — session choice was to run paid here).
- **designer: both positions `high` → `xhigh`** — remains opencode-go/muse-spark-1.3-contributor
  (xhigh) → opencode-go/gpt-5.6-luna (xhigh). Gained: runs the lead at the effort its AA 45
  measurement was actually taken at (the `high` variant is unmeasured). Lost: some latency
  headroom in an interactive lane.
- **observer (dormant): fallback opencode-go/longcat-2.5-preview-free (high) → opencode-go/muse-spark-1.3-contributor (high)**
  — primary opencode-go/mimo-v2.6-flash unchanged; observer stays disabled (orchestrator is
  image-capable).
- **council beta: opencode-go/mimo-v2.6-pro — unchanged** by explicit user decision
  ("Keep mimo in council, it's fine"); its overthinking is acceptable in a deliberative seat.
- **Policy #7 amended** in the `/model-refresh` command: `max` is now reserved for
  oracle and council only; `xhigh` is allowed on any lane (`high` remains the default).

Unchanged lanes: orchestrator (opencode-go/deepseek-v4.1-flash:high → opencode-go/gpt-6-luna:high),
explorer (opencode-go/deepseek-v4.1-flash:high → opencode-go/mimo-v2.6-flash), fixer
(opencode-go/deepseek-v4.1-flash:high → opencode-go/qwen3.8-flash:medium), council seats and
synthesis (alpha deepseek-v4-pro, beta mimo-v2.6-pro, gamma muse-spark-1.3-contributor,
synthesis gpt-5.6-luna:max).

## 2026-09-27 — full refresh + second pass (glm-5.3-flash demoted everywhere; longcat-2.5-preview-free added; designer → muse-spark-1.3)

Scope: full refresh plus a targeted oracle/designer re-analysis. New model found:
opencode-go/longcat-2.5-preview-free (2026-09-25, free/unlimited limited-time, image input,
variants low/medium/high); quota table otherwise unchanged, no multipliers. Research
confirmed glm-5.3-flash's slowness is documented (4–60 tok/s serving variance; user-observed
<10–20 tok/s dips) and mimo-v2.6-pro's overthinking is documented (cached "~17.6s TTFT" was
a TTFT/TTFAT mix-up — real time-to-first-answer 39–49s, ~59% reasoning share, no effort knob
on the Go route); go-route re-checks left deepseek-v4-pro and qwen3.8-flash still flagged.
Also confirmed via DeepSeek launch specs (2026-09-10): deepseek-v4.1-flash is natively
image-capable; deepseek-v4-flash-vision-exp is a retired alias routing to it.

- **orchestrator: opencode-go/glm-5.3-flash (high) → opencode-go/deepseek-v4.1-flash (high)**
  — fallback opencode-go/gpt-6-luna (high) unchanged. Gained: fastest model in the config
  (198.6 tok/s) with 4x the burn headroom (26,000 vs 6,320 req/5h) at equal AA class (39–40
  vs 42). Lost: flash's proven route record and always-on screenshot reading until
  v4.1-flash images are exercised on the Go route.
- **librarian: fallback opencode-go/glm-5.3-flash (high) → opencode-go/longcat-2.5-preview-free (high)**
  — primary opencode-go/muse-spark-1.3-contributor (high) unchanged. Gained: zero-burn
  image-capable non-contributor rescue. Lost: a route-proven fallback (longcat untested,
  unofficial ~Oct 9 expiry on watch).
- **council beta: opencode-go/glm-5.3-flash → opencode-go/mimo-v2.6-pro** (plain seat
  string). Gained: AA 46 vs 42, native omnimodal, 3,250 req/5h, family diversity preserved.
  Runner-up glm-5.2 rejected (AA unverified).
- **observer (dormant, still disabled): opencode-go/glm-5.3-flash (high) →
  opencode-go/mimo-v2.6-flash** (promoted from fallback) and **fallback opencode-go/mimo-v2.6-flash →
  opencode-go/longcat-2.5-preview-free (high)**. Orchestrator primary is image-capable, so
  observer stays disabled.
- **designer (second pass): opencode-go/mimo-v2.6-pro (bare) → opencode-go/muse-spark-1.3-contributor (high)**
  — fallback opencode-go/gpt-5.6-luna (high) unchanged. Gained: 4.14s route latency vs 39–49s
  TTFAT, strongest design evidence (Arena WebDev splits, pelican-SVG), 45,300 req/5h. Lost:
  verified AA at designer-usable effort (muse measured only at xhigh 45, v4.3.2 scale; high
  unmeasured) and the privacy-clean profile (muse trains on prompts — accepted per Sep 24
  decision). Recorded revert: opencode-go/mimo-v2.6-pro.
- **oracle + council beta (second pass): no change** — mimo-v2.6-pro kept by user decision
  (overthinking tax buys +4–19pts on hard tasks; tolerable in advisory/deliberative seats);
  oracle fallback opencode-go/deepseek-v4-pro (high) unchanged.
- Impact: glm-5.3-flash absent from every config position (was 4) — catalog revert if Z.ai
  serving stabilizes; MiMo concentration 4 slots, new Muse concentration 3 slots; designer
  escape hatch is its own fallback (opencode-go/gpt-5.6-luna). JSON validated after each
  lane edit.

## 2026-09-26 — Watch-lane refresh + handyman lane removed

Scope: watch-lane refresh (availability re-diffed via `opencode models opencode-go --verbose`
— no new/removed/changed models vs cache; quota economics re-fetched per the never-trust-cache
rule; go-route re-verification via @librarian for all flagged watch-list models) plus a
usage-data verdict on the custom handyman agent.

- **handyman (custom agent): removed** — the entire `agents.handyman` block was deleted
  from `oh-my-opencode-slim.json` after a session-log audit (`opencode.db`: 127 sessions,
  7,268 messages). Usage evidence: 15 assistant messages ever (Sep 20 + Sep 25, 4 sessions;
  18 bash calls) vs the orchestrator's 462 direct bash calls in the last 14 days — the
  orchestrator's delegation rule treats single isolated low-risk actions (commit, lint,
  status check) as direct work, which describes nearly the whole handyman lane, so
  delegation almost never fires. Gained: less dormant config; rare mechanical delegations
  route back to the orchestrator, which demonstrably does this work itself. Lost: the
  option of offloading batch mechanical task cycles without burning orchestrator context
  on tool output — re-add via a custom agent block if that need shows up in practice.
  deepseek-v4-flash leaves the config with the lane (remains in the catalog, cache entry
  kept); muse-spark-1.3 stays librarian primary + council gamma. JSON validated after the
  edit.
- **oracle: no changes** — mimo-v2.6-pro → deepseek-v4-pro (high) reaffirmed; user accepted
  the flagged fallback at the oracle's moderate tool exposure.
- **council: no changes** — alpha deepseek-v4-pro reaffirmed (beta glm-5.3-flash, gamma
  muse-spark-1.3-contributor, synthesis gpt-5.6-luna (max) untouched).
- **quota resolution (no config change)** — DeepSeek V4.1 Flash verified flat 26,000 req/5h
  ($60/m tier); the 4x promo display was removed from opencode.ai/go and the user confirmed
  the increase is permanent (no multiplier). The flat rate clears every floor the promo rate
  did, so no chain was touched.
- **flags unchanged** — deepseek-v4-pro, deepseek-v4-flash, qwen3.8-flash re-verified STILL
  FLAGGED (zero fixes since Apr, no new reports either; #45987 still open unrefuted).

## 2026-09-24 — 9-lane refresh: 5 new Go models onboarded, MiMo experiment lanes

Full-scope run: availability re-diffed via `opencode models opencode-go --verbose` (5 new
models: gpt-6-luna, grok-4.7, mimo-v2.6-flash, mimo-v2.6-pro, space-bunny-free); fresh
research pass via @librarian (AA benchmarks, community, Go-route sweep, req/5h burn table —
all as-of 2026-09-24); every lane reviewed with user confirmation. No removals from the
catalog; space-bunny-free quarantined (privacy contradiction blocker); grok-4.7 rejected on
burn cost. deepseek-v4-pro, deepseek-v4-flash, and qwen3.8-flash remain STILL FLAGGED after
re-verification.

- **orchestrator (fallback):** `opencode-go/deepseek-v4-pro (high)` → `opencode-go/gpt-6-luna (high)`
  — deepseek-v4-pro is STILL FLAGGED (model-side tool-args-as-text, #1244 open since Apr) and
  the orchestrator is the max tool-call exposure lane. gpt-6-luna (released 2026-09-22): AA 37
  (ties 5.6-Luna), route-clean, training Not used, 4,230 req/5h (~2x 5.6-Luna at half price).
  Gained: quota headroom + distinct family (OpenAI vs Zhipu). Lost: fallback coding strength
  (CAI 41 vs 5.6's 43, presentation-Elo regressions) — irrelevant at fallback depth.
  Fixes part of the family-diversity gap (deepseek-v4-pro had been in both orchestrator
  fallback and oracle lead).
- **oracle (primary):** `opencode-go/deepseek-v4-pro (high)` → `opencode-go/mimo-v2.6-pro`
  (plain string — no variant map). **(oracle fallback):** `opencode-go/gpt-5.6-luna (high)` →
  `opencode-go/deepseek-v4-pro (high)` — gpt-5.6-luna leaves the lane. User chose the
  MiMo experiment: AA Intelligence 46, top open-weights (1st/114), now natively omnimodal,
  MIT weights, 3,250 req/5h, privacy Not used/0d. deepseek-v4-pro (still flagged, strongest
  cached verification evidence) demoted to fallback — tolerable at the oracle's moderate
  tool exposure. Gained: ~3x verified intelligence jump on the evidence hierarchy at ~1/3
  of the previous lead's burn; lost: proven coding-agent record (no AA Coding Agent page
  yet) and a fast first token (TTFT ~17.6s, workload-dependent). Now zero family overlap
  with the orchestrator chain {Zhipu, OpenAI} vs {Xiaomi, DeepSeek}.
- **explorer (fallback):** `opencode-go/muse-spark-1.3-contributor (high)` →
  `opencode-go/mimo-v2.6-flash` (plain string — no variant map) — user chose the privacy-clean
  (Not used/0d) trial over the higher-AA training SKU: same $0.14/$0.28 class, 30,100 req/5h,
  vendor TB2.1 87.6. Lost: AA-verified quality (61 vs no AA page) and 45,300 req/5h burn;
  muse's grep-retry failure shapes also matter in a lane that runs grep/AST sweeps. Primary
  unchanged.
- **designer (primary):** `opencode-go/glm-5.3-flash (high)` → `opencode-go/mimo-v2.6-pro`
  (plain string) — verified quality jump: AA 46 vs 42, omnimodal, 3,250 req/5h clears the
  hot-lane floor. User accepted the workload-dependent TTFT (~17.6s, AA-measured, not
  Go-verified). glm-5.3-flash leaves the lane; the recorded revert if TTFT proves annoying
  in practice. grok-4.7 (premium, 169 req/5h) and gpt-6-luna (CAI + presentation-Elo
  regressions) rejected for this quality-first hot lane.
- **handyman (primary):** `opencode-go/mimo-v2.5` → `opencode-go/mimo-v2.6-flash`
  (plain string) — generational like-for-like upgrade at identical burn (30,100 req/5h,
  $0.14/$0.28): vendor TB2.1 87.6 vs v2.5's AA 22–38, same multimodal input, privacy
  Not used/0d. grep-loop failure shapes are shell-irrelevant. Fallback
  `deepseek-v4-flash (low)` unchanged.
- **observer (dormant, stays disabled) fallback:** `opencode-go/mimo-v2.5` →
  `opencode-go/mimo-v2.6-flash` — same gen-upgrade logic in a dormant rescue slot;
  zero AA verification accepted at that depth. Primary glm-5.3-flash (high) unchanged.
- **librarian: no changes** — muse-spark-1.3 (AA 61, full multimodal docs reading,
  45,300 req/5h) beats all candidates including mimo-v2.6-flash on economics + verification.
- **fixer: no changes** — deepseek-v4.1-flash (high) → qwen3.8-flash (medium); mimo-v2.6-pro
  promotion deferred to avoid triple MiMo concentration while the oracle/designer experiments
  bake in; qwen `medium` remains the only variant ceiling safe under both observed variant maps.
- **council: no changes** — alpha deepseek-v4-pro / beta glm-5.3-flash / gamma
  muse-spark-1.3-contributor / synthesis gpt-5.6-luna (max); grok-4.7 (the only
  council-eligible premium) rejected by the user on burn cost; mimo-v2.6-pro recorded as
  the future candidate after the oracle/designer bake-in.

## 2026-09-12 — Escalation agent removed (config + docs)

- **escalation (custom agent): removed** — the `agents.escalation` block
  (`opencode-go/glm-5.3 (max)` → `opencode-go/deepseek-v4-pro (max)`) was deleted from
  `oh-my-opencode-slim.json` at user request (agent existed only in this config; it is not a
  built-in). JSON validated after the edit.

Transition story: the lane was removed by explicit user decision, not by model quality or
quota findings. Consequences: hard-debug/root-cause work (bugs surviving 2+ fix attempts,
high-stakes design) now routes to the built-in `@oracle` chain —
`deepseek-v4-pro (high)` → `gpt-5.6-luna (high)` — instead of a dedicated max-effort lane.
Gained: a simpler roster; glm-5.3 (the config's only sub-floor model at 220 req/5h) leaves
every chain. Lost: the guaranteed max-effort heavyweight lane; `@oracle` now absorbs the
load at `high` effort. Both models remain available in the catalog and in other lanes
(deepseek-v4-pro still fronts oracle and council alpha), so a future re-add needs no
availability re-check beyond a normal refresh. If the lane is ever re-created, glm-5.3 (max)
is the recorded candidate.

Docs synced: `MODEL_CHOICES.md` escalation section removed (handyman is now the only custom
agent); watch-list escalation sub-floor bullet replaced with a removal note.

## 2026-09-12 — Full 10-lane refresh (all lanes reviewed)

Full-scope run: availability re-diffed via `opencode models opencode-go --verbose`; fresh
research pass (AA Intelligence Index v4.3, community, Go-route sweep, Estimated Requests
burn table) via @librarian; every lane reviewed with user confirmation. Burn policy updated
this run: **burn authority is the req/5h Estimated Requests table
(opencode.ai/docs/go#estimated-requests), never dollar cost**; **~800 req/5h floor for hot
lanes** (orchestrator/explorer/librarian/designer/fixer); premium burn only when absolutely
required and no alternatives exist (designer removed from the rare-fire premium exception;
even council ended up fully non-premium).

- **oracle (fallback):** `opencode-go/kimi-k2.6` → `opencode-go/gpt-5.6-luna (high)` — K2.6
  deprecated (AA 31, weakest in config); Luna Pareto-optimal (AA 33 high, CAI 75,
  2,050 req/5h), family-diverse vs the DeepSeek lead. Lost: nothing material (K2.6 was
  deprecated, 42 tok/s, 262k ctx).
- **explorer (primary):** `opencode-go/deepseek-v4-flash (high)` → `opencode-go/deepseek-v4.1-flash (high)`
  — released 2026-09-10: AA 40, 198.6 tok/s (fastest in config), image input, 4× usage
  multiplier → 6,500 req/5h. Kept at `high` (v4-family `max`→null wiring gap). Lost:
  community track record (2 days old).
- **explorer (fallback):** `opencode-go/muse-spark-1.2-contributor (high)` → `opencode-go/muse-spark-1.3-contributor (high)`
  — like-for-like upgrade to AA 61 at identical 45,300 req/5h; the Sep 5 hold (knowledge
  regression) was re-examined and dropped for a query-based research/recon lane.
- **librarian (primary):** `opencode-go/muse-spark-1.2-contributor (high)` → `opencode-go/muse-spark-1.3-contributor (high)`
  — same upgrade case: AA 57→61, full multimodal docs reading, unbilletable burn. Privacy
  tradeoff (prompt training) accepted for this cheap lane.
- **designer:** `opencode-go/kimi-k3` → `opencode-go/glm-5.3-flash (high)` primary;
  `opencode-go/glm-5.3 (high)` → `opencode-go/gpt-5.6-luna (high)` fallback — designer became
  a high-use lane, so the ~800 req/5h floor applies: kimi-k3 (110) and glm-5.3 (220,
  text-only) both fail it. GLM-5.3-flash (AA 42, vision, 6,320) leads; Luna (AA 33, CAI 75,
  2,050) backs. Lost: peak UI-generation quality of kimi-k3; gained a lane that can run all
  day without quota pain.
- **fixer:** `opencode-go/qwen3.8-flash (medium)` → `opencode-go/deepseek-v4.1-flash (high)` primary;
  `opencode-go/deepseek-v4-flash (high)` → `opencode-go/qwen3.8-flash (medium)` fallback —
  user-specified swap; both slots now clear the floor (6,500 / 5,400 req/5h). Qwen demoted
  for its long-task loops / >90k-ctx crawl; also corrects that it has no `high` variant
  (`medium` is the daily-lane ceiling). deepseek-v4-flash leaves fixer entirely (remains in
  handyman fallback).
- **council (synthesis):** `opencode-go/qwen3.7-max` → `opencode-go/gpt-5.6-luna (max)` —
  qwen3.7-max deprecated (AA 30, 170 req/5h); Luna max is a single deep synthesis call and
  2,050 req/5h. The standing premium-synthesis exception ended up unused.
- **council (beta):** `opencode-go/glm-5.3` → `opencode-go/glm-5.3-flash` — sub-floor burn
  (220 vs 6,320 req/5h) no longer justified; vision gain for screenshot-judging seats.
- **council (gamma):** `opencode-go/kimi-k3` → `opencode-go/muse-spark-1.3-contributor` —
  user explicitly swapped out the last premium seat (110 req/5h) for Muse Spark (AA 61,
  45,300 req/5h), accepting the prompt-training tradeoff for a manual-only lane.
- **unchanged:** orchestrator (`glm-5.3-flash (high)` → `deepseek-v4-pro (high)`), observer
  (disabled; dormant chain `glm-5.3-flash (high)` → `mimo-v2.5` reviewed and confirmed),
  escalation (`glm-5.3 (max)` → `deepseek-v4-pro (max)`; sub-floor primary accepted as
  rare-fire tradeoff), handyman (`mimo-v2.5` → `deepseek-v4-flash (low)`).

Gained: every hot lane clears the ~800 req/5h floor; four-family council with zero
premium-burn models; deprecated models (kimi-k2.6, qwen3.7-max) fully retired from chains.
Lost: peak single-shot quality at designer/council depth (kimi-k3); community track record
on the new deepseek-v4.1-flash primary picks. All edits JSON-validated after each lane.

Watch-list: v4.1-flash multiplier/wiring maturity; DSv4 family tool-call text-leak;
qwen3.8-flash no-`high` + max truncation (#45987); hy4-preview free window ended ~2026-09-11;
Muse training acceptance scope. Full list in `MODEL_CHOICES.md`.

## 2026-09-05 — Cheap-lane refresh (scope: explorer, librarian, observer only)

Scope-limited run: review and research covered only the three cheap lanes (explorer,
librarian, observer) per user instruction; all other lanes were left untouched.

- **explorer (fallback):** `opencode-go/muse-spark-1.2-contributor (high)` → `opencode-go/muse-spark-1.3-contributor (high)`
- **librarian:** no change (`opencode-go/muse-spark-1.2-contributor (high)` → `opencode-go/glm-5.3-flash (high)`)
- **observer:** no change (still disabled; chain unchanged)

Transition story: Muse Spark 1.3 (released 2026-09-02, same $0.10/$0.20 price and cheapest
burn class at 45,300 req/5h) is a like-for-like upgrade for codebase recon — AA Intelligence
61 vs 57, Terminal-Bench 2.1 85% vs 80%, MRCR long-context 98.5% vs 66.3%, and vendor-reported
20% fewer tool calls / 25% fewer tokens per task. Its regressions (AA-LCR −4, AA-Omniscience
−3) hit knowledge recall, which is why librarian **held** 1.2: the upgrade case inverts for
docs research. Explorer keeps DeepSeek V4 Flash as primary (7,600 req/5h, spotless Go record).
The 1.3 free twin was considered and rejected: it inherits the Muse Go bug class plus a 500
on `/chat/completions` requiring `/responses` pinning
([#44659](https://github.com/anomalyco/opencode/issues/44659)), while the paid SKU is already
sub-cent. Omen Alpha (released 2026-09-04) was evaluated for all three lanes and held/rejected:
11,600 req/5h makes it quota-cheap (the policy's "premium-burn" label is stale/inverted), but
it has zero independent benchmarks, an undisclosed vendor, and `low`/`high` variants only.
Gained: stronger recon fallback at identical cost. Lost: nothing material; watch the
502-truncation issue ([#2156](https://github.com/anomalyco/opencode/issues/2156)) on large
sweeps — 1.2 is the named revert option.

Watch-list: Omen Alpha identity reveal + first AA run; Muse 1.3 502 fix (#2156);
deepseek-v4-flash-vision-exp graduation; glm-5.3-flash 2x promo persistence; MiniMax ban
re-verification. Full list in `MODEL_CHOICES.md`.

## 2026-08-31 — hy3 lanes review (usage promotion ended)

Scope: hy3 lanes only (fixer, handyman); all other agents untouched.

- **handyman (primary):** `opencode-go/hy3 (low)` → `opencode-go/mimo-v2.5`
- **fixer (fallback):** `opencode-go/hy3 (high)` → `opencode-go/deepseek-v4-flash (high)`
- **fixer (primary, variant fix):** `opencode-go/qwen3.8-flash (high)` → `opencode-go/qwen3.8-flash (medium)`

Transition story: Hy3's 8x usage promotion on OpenCode Go ended 2026-08-30
([PR #46213](https://github.com/anomalyco/opencode/pull/46213)), moving it to the standard 6x
tier ($60 usage) — so the economics alone no longer forced a change. The evidence pass
(benchmarks, community reports, Go-route reliability) did: Hy3 carries open Go-route hard
gates — empty SSE streams on `stream:true` ([#43852](https://github.com/anomalyco/opencode/issues/43852)),
auto-compaction never triggering with context pinned at 196,608 raw tokens for silent
multi-million-token cost blowups ([#45168](https://github.com/anomalyco/opencode/issues/45168),
[#46137](https://github.com/anomalyco/opencode/issues/46137)), and 30s–7min time-to-first-token
([#44579](https://github.com/anomalyco/opencode/issues/44579)) — plus text-only input and the
lowest relevant intelligence (AA 42 vs DeepSeek V4 Flash 52, MiMo weaker but reliable).
Handyman primary went to MiMo V2.5 (same 6x cheapest tier, most reliable cheap model on the
Go route, most concise output, multimodal). Fixer fallback went to DeepSeek V4 Flash high
(stronger rescue capability; family-diverse from the qwen lead). The fixer variant change
corrects an invalid setting: qwen3.8-flash's variant map is `low/medium/xhigh` — `high` was
silently ignored; `medium` is the highest effort inside the daily-lane `high` ceiling, and
`max` is broken on the Go route
([#45987](https://github.com/anomalyco/opencode/issues/45987)). Gained: route reliability,
rescue quality, multimodal handyman. Lost: hy3's careful low-edit behavior and its (former)
8x subsidy; fallback burn rises from 6x to 3x tier. Hy3 is now absent from the config.

Watch-list: deepseek-v4-flash rejects `minimum`/`maximum` tool-schema keywords
([#43378](https://github.com/anomalyco/opencode/issues/43378)); qwen3.8-flash `max` truncation
([#45987](https://github.com/anomalyco/opencode/issues/45987)); hy3 fixes
([#43852](https://github.com/anomalyco/opencode/issues/43852) /
[#45168](https://github.com/anomalyco/opencode/issues/45168)) would make it viable again at
its 6x tier.

## 2026-08-31 — Changelog created (baseline)

No changes in this entry. Roster at bootstrap:

- **orchestrator:** `opencode-go/glm-5.3-flash (high)` → `opencode-go/deepseek-v4-pro (high)`
- **oracle:** `opencode-go/deepseek-v4-pro (high)` → `opencode-go/kimi-k2.6`
- **explorer:** `opencode-go/deepseek-v4-flash (high)` → `opencode-go/muse-spark-1.2-contributor (high)`
- **librarian:** `opencode-go/muse-spark-1.2-contributor (high)` → `opencode-go/glm-5.3-flash (high)`
- **designer:** `opencode-go/kimi-k3` → `opencode-go/glm-5.3 (high)`
- **fixer:** `opencode-go/qwen3.8-flash (high)` → `opencode-go/hy3 (high)`
- **observer (disabled):** `opencode-go/glm-5.3-flash (high)` → `opencode-go/mimo-v2.5`
- **council:** alpha=`opencode-go/deepseek-v4-pro` · beta=`opencode-go/glm-5.3` · gamma=`opencode-go/kimi-k3` · synthesis=`opencode-go/qwen3.7-max`
- **escalation:** `opencode-go/glm-5.3 (max)` → `opencode-go/deepseek-v4-pro (max)`
- **handyman:** `opencode-go/hy3 (low)` → `opencode-go/deepseek-v4-flash (low)`
