# Model Choices — Why Each Agent Runs What It Runs

Reasoning behind every model assignment in [`oh-my-opencode-slim.json`](config/oh-my-opencode-slim.json). Snapshot rewritten **2026-12-06** from a full `/model-refresh`; evidence cited from Artificial Analysis (Intelligence Index v5.0.2, Terminal-Bench 4.1, Design Arena Code), OpenCode GitHub route reports, community field reports, and the OpenCode Go Estimated Requests table (burn authority — see principles). Transition history lives in [`MODEL_CHANGELOG.md`](./MODEL_CHANGELOG.md); raw findings in [`MODEL_EVIDENCE_CACHE.md`](./MODEL_EVIDENCE_CACHE.md).

Paid Contributor SKUs are already sub-cent, so paid entries are kept for route stability. **Privacy disclosure:** Contributor SKUs (Muse Spark) may train on prompts — usable on any lane per user decision (Sep 24 2026); every Contributor seat in this file names its non-training privacy alternative.

## General principles

1. **Burn authority = the Estimated Requests table** at <https://opencode.ai/v2/docs/console/go/#estimated-requests> (req/5h per model). **Never** reason from dollar prices or monthly dollar caps — quota economics are request-rate economics on a shared pool. Key burn facts (full table: MODEL_EVIDENCE_CACHE.md §Quota Snapshot, as-of 2026-12-06): Hy4-Flash 60,700 req/5h, Muse Spark 1.3 Contributor 45,300, DeepSeek V4.1 Flash 43,300, MiMo-V2.6-Flash 30,100, LongCat-2.5 11,400, GLM-5.3-Flash 6,320 (floor reference), Qwen3.8 Flash 5,400, Qwen3.7 Plus 4,310, Hy3 4,300, GPT-6 Luna 4,230, Claude Haiku 5.5 3,850, MiMo-V2.6-Pro 3,260, Hy4 2,710, GLM-5.3 2,640, GPT-5.6 Luna 2,050, DeepSeek V4 Pro 1,040, MiniMax M4 790, Kimi K3.1 Pro 588, Qwen4 Max 463, Step 5 426, GLM-5.4 198, Grok 4.7 169, Qwen3.8 Max 162, Gemini 4 Argon 142, Kimi K3 98. **The price-discount modifier column is empty this refresh** — the Gemini 4 Argon 50% promotion lapsed on 2026-11-30 and no other model carries a discount, so every burn figure above stands at full list price with no expiry to track.
2. **Burn floor for hot lanes** — any lane the user actively works through (orchestrator, explorer, librarian, designer, fixer) needs ≥~800 req/5h at every chain position. Sub-floor models are only acceptable where calls are genuinely rare.
3. **Premium-burn models are excluded from every lane including council.** As of this refresh that bans Kimi K3, Gemini 4 Argon, Qwen3.8 Max, Grok 4.7, GLM-5.4, Step 5, Qwen4 Max, Kimi K3.1 Pro, MiniMax M4, DeepSeek V4 Pro — all currently format-strong and all unusable here on burn or floor grounds.
4. **Quality-first for judgment lanes** (orchestrator/oracle/designer/fixer), **cheap-but-fast for volume lanes** (explorer/librarian). **Quality is bought efficiently**: on quality per burn (AA score vs req/5h), never raw quality or raw cheapness — a modest quality gain at a disproportionate burn multiple is rejected; run the cheaper model and iterate instead (only a missing capability like vision or catastrophic-failure risk overrides — never the burn floor or premium ban).
5. **Effort ceilings** — `high` default everywhere; `max` is reserved for oracle and council; **`xhigh` is allowed on any lane** (policy #7 amended 2026-10-06). Variants are set **only** where the model's live variant map has the entry: `muse-spark-1.3-contributor` exposes {minimal…xhigh} (no `max`), `hy4` exposes {none, high}, `glm-5.3-flash` exposes {low, high, max}, and `deepseek-v4.1-flash` exposes {low, high, max}.
6. **Two-deep chains** — primary + one fallback, family-diverse within each lane and across orchestrator vs oracle. The same model/family across different agents' chains is fine. Current cross-check: orchestrator {DeepSeek, OpenAI} vs oracle {Meta-muse, Anthropic} — **no overlap**.
7. **Provider inclusion + Go-route reliability hard gate** — only `opencode-go/...` (paid Go pool) and free zen (`opencode/...`) models are eligible for any chain; all other providers are out of scope by default (policy amended Sep 24 2026). Proxy wiring (variants, tool calls, thinking blocks) matters more than raw benchmarks, and it is re-verified per model every refresh.
8. **Evidence hierarchy and scale** — independent benchmarks (AA Intelligence Index) > community role-specific reports > vendor claims. "No data found" is recorded as unverified, never guessed. **AA rebased to Intelligence Index v5.0.2 on 2026-10-27**; every score in this file is on that scale and is **not comparable** with pre-rebase figures (the old 45-class scores read ~32–37 now).

---

## Orchestrator

**Chain:** `opencode-go/deepseek-v4.1-flash (high)` → `opencode-go/gpt-6-luna (high)`
📖 [What the Orchestrator does](https://github.com/alvinunreal/oh-my-opencode-slim#01-orchestrator-the-embodiment-of-order)

**Why DeepSeek V4.1 Flash (1017) leads:** the orchestrator delegates constantly, so decode speed compounds across every specialist spawn — latency is the lane's dominant tax, and this model is the fastest quality-tier option in the pool (184 tok/s, AA 32 at max, 32.4 on the v5.0.1 mirror). Burn is **43,300 req/5h** — the best headroom of any quality-tier model — with a $0.15/$0.60 price. Native image input, so the lane can read screenshots itself and the observer stays disabled. Run at `high`, not `max`: the family exposes low/high/max, and routing needs snappy turns rather than depth.

**Route caveat (accepted, flagged):** **#50206 is open at high severity** — Go models emit malformed `<｜DSML｜>`/XML tool calls as plain text, recurring through 2026-11-28. This is the exact failure mode that corrupts delegation, so the lane stays at `high`, the orchestrator is supervised and resumable, and its fallback is a non-DeepSeek model. Secondary flags: #60530 (Anthropic `/messages` ignores `output_config.effort`) and #63131 (DSH setup omits `reasoningEfforts`), both open; #63966 (TTFT p50 +93%, throughput −30%) was closed 2026-11-19 as a resolved capacity crunch; #50761 (route-dependent context ceilings) is open. Re-checked every refresh — see watch-list.

**Why GPT-6 Luna as #2:** the family-diverse (OpenAI vs DeepSeek) rescue with text+image+pdf input at **4,230 req/5h**, training not used. Its AA 28 / TB4.1 12.6% makes it unsuitable as a lead, which is exactly why it sits at fallback depth: it exists to keep the lane alive if DeepSeek's route degrades, and its pdf input is the one capability no other position in this chain has. Known limits, accepted only at fallback depth: supervised-worker profile with documented unsupervised-drift, and #61614 (hosted `web_search` silently dropped) remains open. Go-route status low-medium; the 2026-10-19 region report (#57046) was closed by design.

**Next best alternative:** `opencode-go/hy4 (high)` — the stronger independent profile (AA 35, TB4.1 37.9) at 2,710 req/5h, clean route, image input; loses on **pdf support**, which this chain keeps only in the fallback, and on being a one-month-old model in the rescue slot that matters most when the primary route is already degraded. `opencode-go/glm-5.3 (high)` (AA 32, TB4.1 40.9, 2,640) is text-only and its AA figure is measured at `max`, which policy #7 forbids on a daily lane. `opencode-go/glm-5.4` (AA 42) is 198 req/5h — sub-floor and premium-burned.

## Oracle

**Chain:** `opencode-go/muse-spark-1.3-contributor (xhigh)` → `opencode-go/claude-haiku-5-5 (xhigh)`
📖 [What the Oracle does](https://github.com/alvinunreal/oh-my-opencode-slim#03-oracle-the-guardian-of-paths)

**Why Muse Spark 1.3 Contributor leads:** the lane exists for hard judgment calls on artifacts the orchestrator hands over, and this is the strongest policy-eligible model that fits quota on both axes at once — AA Intelligence **37 (max)** at **45,300 req/5h**, with full multimodal input (image+video+audio+pdf) so it can actually *read* the diagram, screenshot, or PDF it is asked to judge, plus 105 tok/s. Contributor SKU — **trains on prompts** (accepted, see header), region-limited by Meta's geographic policy. Run at `xhigh`: the highest rung the Go route exposes (no `max`).

**Why Claude Haiku 5.5 as #2:** the route-clean, non-training rescue at **3,850 req/5h** — AA **35 (xhigh) / 37 (max)**, TB4.1 33.3%, 254 tok/s, image+pdf input, training not used. It is the strongest non-contributor option in the pool and the named privacy alternative for this lane. Its profile is a fast workhorse/subagent rather than a deep reasoner, which is precisely why it sits at fallback depth for an advisory seat rather than leading. Go-route record is clean apart from a two-day 403 window (#63148, Nov 10–11, closed not-planned, no recurrence); #62555 (effort switch rewrites the cache) is open and costs money, not correctness.

**Alternatives considered:** `opencode-go/hy4 (high)` — AA 35, TB4.1 37.9, 2,710 req/5h, clean route, image input; a legitimate side-grade for the fallback slot, but it does not displace haiku's pdf+non-training profile at fallback depth and is already used at fallback depth in designer and as council synthesis. `opencode-go/gpt-6-luna (high)` — AA 28, route-clean-ish, but 7 AA behind the fallback at comparable burn. `opencode-go/glm-5.3 (max)` — AA 32 / TB4.1 40.9 / CAI 40.1 at 2,640, the strongest eligible non-multimodal reasoner, but text-only and its `high` rung is unmeasured. `opencode-go/glm-5.4` (AA 42) and `opencode-go/minimax-m4` (AA 47) are the strongest models in the pool and both are **premium-burn banned** (198 / 790 req/5h), the latter also by policy #10. `opencode-go/deepseek-v4.1-flash` — 43,300 headroom but #50206 moves a high-severity tool-path defect into a lane that reads files and returns advice.

> **Privacy alternative:** `opencode-go/claude-haiku-5-5 (xhigh)` — in place as the fallback, so this chain already has a fully non-contributor rescue without any swap.

## Explorer

**Chain:** `opencode-go/deepseek-v4.1-flash (high)` → `opencode-go/glm-5.3-flash (high)`
📖 [What the Explorer does](https://github.com/alvinunreal/oh-my-opencode-slim#02-explorer-the-eternal-wanderer)

**Why DeepSeek V4.1 Flash leads:** scouts live and die on latency — this is the fastest quality-tier model in the config (184 tok/s), with image input so it can read UI screenshots while mapping a codebase. Burn **43,300 req/5h** puts it far above the hot-lane floor. Deliberately run at `high`, not `max` — probing does not need depth, and the family's `max` rung is where the #50206 tool-call corruption reports cluster. Explorer output is grist the orchestrator re-reads rather than an artifact of record, which is why the shared route flag is acceptable here.

**Why GLM-5.3-Flash as #2:** the cheap, fast, route-proven rescue — AA **28 (max)**, TB4.1 32.8%, 111 tok/s decode, 6,320 req/5h (8× the floor), image+video input, $0.15/$0.50, ZDR on. It replaces MiMo-V2.6-Flash, which had zero independent benchmarks, 36 tok/s decode, documented cyclic grep-retry loops, and an open `xhigh`→400 defect (#60868). Accepted risk: the Go route has a CJK/Cyrillic glyph-corruption history on this id (#62411, closed as a duplicate of the multilingual umbrella #57844 after the fix landed) and #62900 reports degenerate repetition at very large context — both are watched, and explorer scope is bounded by the orchestrator.

> **Upgrade path:** `opencode-go/hy4 (high)` = quality option (AA 35, TB4.1 37.9, clean route) if a stronger scout is wanted at 2,710 req/5h; `opencode-go/hy4-flash` = maximum-headroom option (60,700) but TB4.1 11.8% and an open misroute/billing bug, so it is not promoted.

## Librarian

**Chain:** `opencode-go/muse-spark-1.3-contributor (xhigh)` → `opencode-go/deepseek-v4.1-flash (high)`
📖 [What the Librarian does](https://github.com/alvinunreal/oh-my-opencode-slim#05-librarian-the-weaver-of-knowledge)

**Why Muse Spark 1.3 leads:** research is network-latency-dominated, so TTFT doesn't disqualify it — and its strengths matter for docs: AA **37 at max** (the measured rung, `xhigh`), full multimodal reading (image+video+audio+pdf) for screenshot- and diagram-bearing documentation, and **45,300 req/5h** making it effectively unbilletable at $0.10/$0.20. Contributor SKU — **trains on prompts** (accepted, see header). Its #67943 image-override defect is the lane's open risk: a stale text-only override has blocked PNG input on this id, which is precisely the capability it was chosen for; re-check before promoting it anywhere else.

> **Privacy alternative:** the in-place fallback `opencode-go/deepseek-v4.1-flash (high)` is non-contributor (not used / 0 days) — this chain has a fully non-contributor rescue already in place without any swap.

**Why DeepSeek V4.1 Flash as #2:** AA 32 at max, native image input, **43,300 req/5h** (11× haiku's headroom), and the fastest decode in the config — a route-clean-enough, non-contributor rescue that reads diagrams. Run at `high` (daily ceiling).

**Next best alternative:** `opencode-go/glm-5.3-flash (high)` — AA 28, 111 tok/s, 6,320 req/5h, image+video; the cheaper non-contributor pick if DeepSeek's #50206 worsens. `opencode-go/hy3 (high)` — AA 23, 4,300 req/5h, text-only; reliability-first last resort.

## Designer

**Chain:** `opencode-go/muse-spark-1.3-contributor (xhigh)` → `opencode-go/hy4 (high)`
📖 [What the Designer does](https://github.com/alvinunreal/oh-my-opencode-slim#06-designer-the-guardian-of-aesthetics)

**Why Muse Spark 1.3 leads:** the strongest design-adjacent evidence in the roster — Design Arena Code Elo **1405** (top of the eligible pool), praised visual output (pelican-SVG test, HN 2026-09-03), AA **37** at max, full multimodal reading for screenshot/video-bearing UI work, and **45,300 req/5h** burn headroom (far above the hot-lane floor). MiMo-Pro's documented overthinking (39–49 s time-to-first-answer, no effort knob) disqualifies it in the most latency-sensitive interactive lane; muse answers at ~4 s route-measured. Contributor SKU — **trains on prompts** (accepted, see header). Run at **`xhigh`**, the highest rung the route serves.

**Tradeoffs accepted:** known failure shapes at xhigh are overconfident "done" claims, looped file edits, and no exposed thinking traces (harder to audit design reasoning). Its share of the config is the concentration cost of using the best contributor-tier model broadly.

**Why hy4 as #2:** the strongest clean-route fallback that keeps image input — AA **35**, TB4.1 37.9%, Design Arena Code **1311**, 96 tok/s, **2,710 req/5h** (3.4× the hot-lane floor), $0.834/$2.501, Tencent family (diverse from Meta-muse). It replaces GPT-5.6 Luna, which was the lowest-AA (24) and lowest-DA-Code (1271) candidate in the slot with TB4.1 11.6%; hy4 buys +11 AA and +40 DA Elo for 1.32× the burn. Accepted: hy4 is new (2026-11-04) with thin design-specific field feedback, and it drops pdf (irrelevant for screenshot-driven UI work).

> **Privacy alternative:** `opencode-go/claude-haiku-5-5 (xhigh)` — Design Arena Code 1337, 254 tok/s, image+pdf, 3,850 req/5h; the recorded swap-back when a fully non-training chain is required, at 1.42× hy4's burn.

**Next best alternative:** `opencode-go/glm-5.3 (max)` — DA Code 1337, AA 32, TB4.1 40.9 at 2,640, but text-only and `max`-ceiling; it cannot see the screenshot it is asked to improve. `opencode-go/mimo-v2.6-pro` (DA 1370, AA 30, 3,260) remains the quality revert for deliberative design passes, with the overthinking tax accepted.

## Fixer

**Chain:** `opencode-go/deepseek-v4.1-flash (high)` → `opencode-go/muse-spark-1.3-contributor (high)`
📖 [What the Fixer does](https://github.com/alvinunreal/oh-my-opencode-slim#07-fixer-the-last-builder)

**Why DeepSeek V4.1 Flash leads:** quality + speed + headroom in one pick — 184 tok/s decode, **43,300 req/5h** (54× the 800 hot-lane floor), AA 32 at max. Run at `high` (daily-lane ceiling). This is the lane the #50206 route flag touches most consequentially — malformed DSML tool calls emitted as plain text are exactly the failure mode that breaks an edit loop — which is why this chain runs `high`, why the fallback is a full-quality model rather than another flash variant, and why the swap to muse was evaluated and declined this refresh: muse's +5 AA does not pay for a 105→184 tok/s decode regression in the most iteration-heavy lane, while the fallback already covers the corruption case.

**Why Muse Spark 1.3 Contributor as #2:** on **quality per burn** it is the standout fallback — AA **37 (max)** at **45,300 req/5h**, i.e. ~11× the headroom of the next full-quality candidate at the same sub-cent class, clean route, full multimodal (image+video+audio+pdf), 105 tok/s. Contributor SKU — **trains on prompts** (accepted, see header). Run at **`high`** at fallback depth, where the slot rarely fires; its measured rung is `xhigh`, so a promotion would also raise effort.

> **Privacy alternative:** `opencode-go/glm-5.3-flash (high)` — non-contributor, AA 28, TB4.1 32.8, 111 tok/s, 6,320 req/5h, image+video; retained as the revert if a fully non-training chain is required.

**Next best alternative:** none promoted. `opencode-go/glm-5.3 (max)` (AA 32, TB4.1 40.9, 2,640) is the strongest eligible non-multimodal code model but text-only and `max`-capped. `opencode-go/minimax-m4` (AA 47) is premium-burn and policy-#10 barred. `opencode-go/deepseek-v4-pro` remains route-flagged and is the worst possible pick in the most tool-call-dense lane. `opencode-go/step-5` (AA 40, TB4.1 44.4) is sub-floor at 426 req/5h.

---

## Council

**Seats:** alpha=`opencode-go/claude-haiku-5-5 (xhigh)` · beta=`opencode-go/mimo-v2.6-pro` · gamma=`opencode-go/muse-spark-1.3-contributor (xhigh)` · synthesis=`opencode-go/hy4 (high)`
📖 [What the Council does](https://github.com/alvinunreal/oh-my-opencode-slim#04-council-the-chorus-of-minds)

Council needs **distinct strong models across distinct families** so a consensus verdict isn't three opinions from one lineage. Four families here — Anthropic / Xiaomi / Meta-muse / Tencent — and **zero premium-burn**. Per `docs/council.md`, seat quality outranks seat count: the spread between the strongest and weakest reviewer model exceeds the whole spread across same-model setups, so no seat is allowed to be a weak model or a broken route.

- **alpha — claude-haiku-5-5 (xhigh):** the route-clean reviewer. Seat sessions get **read-only codebase tools** (read/glob/grep, permission-enforced), so a tool-path defect in a seat is live rather than theoretical — and this seat is the council's cleanest route record. AA 35 xhigh / 37 max, TB4.1 33.3%, 254 tok/s, 3,850 req/5h, image+pdf. Open risk is #62555 (effort switch rewrites the cache), a cost issue rather than a correctness one.
- **beta — mimo-v2.6-pro:** the strongest non-premium non-multimodal reasoner in the pool. AA 30 / TB4.1 35.4, nowhere near premium burn (**3,260 req/5h**), omnimodal so it can judge screenshots too, family-diverse from alpha (Xiaomi vs Anthropic) and gamma (Meta-muse). Its documented overthinking is tolerable here — a deliberative seat prices depth over time-to-answer (user decision 2026-09-27, reaffirmed 2026-10-06 and 2026-10-25). `xhigh` stays unset: #60868 turns that rung into a 400.
- **gamma — muse-spark-1.3-contributor (xhigh):** highest AA ceiling among the seats at the rung the Go route actually serves (37 at max; the map stops at `xhigh`). Contributor SKU — **trains on prompts** (accepted, see header). Privacy alternative: `opencode-go/claude-haiku-5-5`, already seat alpha.
- **synthesis — hy4 (high):** a single judgment+writing call; **2,710 req/5h**, non-premium (policy #13), AA 35 / TB4.1 37.9, family-distinct from every seat so the synthesis is not a fourth voice from a voting lineage. Its map exposes only {none, high}, so `high` is the top rung and `max` is correctly absent from this lane for the first time since the seat existed.

Seat `model` values stay plain strings per plugin schema; `variant` is a separate field (alpha and gamma carry it), and synthesis carries its variant inside the chain entry.

**Next best alternatives:** `opencode-go/glm-5.3 (max)` — AA 32, TB4.1 40.9, CAI 40.1 at 2,640, third family (Zhipu), text-only; the synthesis revert if hy4 disappoints. `opencode-go/deepseek-v4.1-flash (high)` (AA 32, 43,300) would be the cheapest strong seat but carries #50206 into the one place a silent tool failure corrupts a vote. `opencode-go/gpt-6-luna (high)` (AA 28) is the fallback judge if haiku's route degrades. `opencode-go/glm-5.4` (AA 42) and `opencode-go/minimax-m4` (AA 47) are premium-burn banned; the latter also by policy #10.

---

## Observer *(optional agent — currently disabled)*

**Chain:** `opencode-go/mimo-v2.6-flash` → `opencode-go/muse-spark-1.3-contributor (high)`
📖 [What the Observer does](https://github.com/alvinunreal/oh-my-opencode-slim#observer-the-silent-witness)

**Disabled** (`disabled_agents: ["observer"]`) per the enablement rule: the observer is enabled only when the orchestrator chain cannot see images. Orchestrator primary deepseek-v4.1-flash reports `input=[text+image]` in the live API, so the system already reads screenshots.

Dormant chain: mimo-v2.6-flash leads the rescue lineup with muse-spark-1.3-contributor (high) — full multimodal, 45,300 req/5h — behind it. If the orchestrator ever reverts to a text-only lead, re-enable the observer (`disabled_agents: []`) before any screenshot-heavy session; note that mimo-v2.6-flash's `xhigh` rung is unusable (#60868), so keep it at the default effort.

---

## Watch-list

Things the next `/model-refresh` must **re-check** — conditions that can change on their own: route flags clearing, serving stabilizing, benchmarks landing, previews rolling, quota facts moving. **Intrinsic model traits do not belong here** and neither do lane-slot concentration counts.

- **#50206 (open, high) — malformed DSML/XML tool calls emitted as plain text** on the DeepSeek Go route, recurring through 2026-11-28. Live in four chains (orchestrator/explorer primaries, librarian/fixer fallbacks). A verified fix would make `opencode-go/deepseek-v4-pro` (AA 39.7, 1,040 req/5h, route-flagged by #57397 and DSV3#1244) worth re-evaluating for oracle.
- **#50761 (open)** — route-dependent context ceilings on deepseek-v4.1-flash (novita 582k vs deepseek 970k); #60530 and #63131 (effort plumbing on `/messages` and DSH) also open.
- **Misroute class #67394 / #68314 / #67525** — sessions billed or executed as step-5 or glm-5.3-flash while a different model is selected, and the Hy4-Flash-Free row logging step-5 429s. Watch whether the client-side fix lands; it distorts every burn observation.
- **muse-spark-1.3 #67943 (open)** — stale text-only override blocks PNG input despite the image/png catalog entry; blocks promotion of muse anywhere image reading is load-bearing (librarian, oracle, designer).
- **GLM-5.3-Flash route history** — #62411 CJK/Cyrillic glyph corruption (closed as dup of the multilingual umbrella after the fix) and #62900 degenerate repetition at very large context. Clear after a quiet window.
- **hy4** — new (2026-11-04), route clean, but thin design/agentic field feedback; re-check for reports before promoting it to a primary.
- **MiniMax M4 / M3.1** — #67971 open (no effort variants wired) plus policy #10's standing ban; revisit only after verified Go-route fixes.
- **Preview/free expiry** — zen `seaglass-alpha-free`, `tidepool-alpha-free`, `tinsel-alpha-free` are unidentified stealth models, free-only, with no AA data and unknown expiry (tinsel was delisted from aggregator feeds ~22h before 2026-12-06); `subq-savant-1.4-free` is unlimited "for a limited time" (#68376 fixed 2026-12-04); `beam-contributor`/`iceman-contributor-free` are limited-region training SKUs.
- **Quota drift** — re-fetch `/v2/docs/console/go/` every refresh: the Gemini 4 Argon discount lapsed 2026-11-30 (now full $4/$20 at 142 req/5h), the modifier column is otherwise empty, DeepSeek V4.1 Flash moved 34,670 → 43,300, GLM-5.3 moved 220 → 2,640 (price now $1.4/$4.4), Kimi K3.1 Pro 147 → 588, and new rows (GLM-5.4 198, Qwen4 Max 463, MiniMax M4 790, Hy4 2,710, Hy4-Flash 60,700, LongCat-2.5 11,400) re-shape the eligible pool.
- **DeepSeek ZDR** — the agreement now runs through **2026-12-31**; re-verify before it lapses, since it underwrites the two highest-burn DeepSeek positions.
- **Benchmark gaps** — no AA Coding Agent Index row yet for GLM-5.4, Qwen4 Max, MiniMax M4 or Hy4; LongCat-2.5 is unranked (vendor/estimate figures only) and China-hosted (Global region); GLM-5.4's TB 4.0/4.1 figures conflict across sources. Any of these landing could reopen a lane.
- **gpt-6-luna #61614 (open)** — hosted `web_search` silently dropped; matters if the orchestrator fallback is ever used for search-heavy delegation.
