# portal-wiki

a Nous Portal profile for building and maintaining a persistent markdown knowledge base (compatible with Obsidian and Karpathy's `llm-wiki` pattern): a fast, low-cost main synthesiser (`anthropic/claude-haiku-5.5`), parallel source-reading subagents via `delegate_task` (`deepseek/deepseek-v4-flash-0731`), strict grounding and `raw/` immutability in `SOUL.md`, a bundled `wiki-research-fanout` skill, a paused weekly wiki-lint routine, and probed low-cost Portal models for compression, vision, smart approval and side tasks.

v0.1.0, built and tested on Hermes Agent v1.0.6 (compatible with Hermes Agent >=1.0.0; model probes ran on v1.0.4). prices below come from the Nous Portal catalogue (https://inference-api.nousresearch.com/v1/models) fetched 2026-12-19 07:43 UTC, per million tokens. Portal prices change, so check https://portal.nousresearch.com/models before relying on them.

## install

```bash
hermes profile install github.com/notwitcheer/portal-wiki --alias
portal-wiki setup                                         # sign in to Nous Portal
portal-wiki skills install official/research/llm-wiki     # install Karpathy's llm-wiki skill
portal-wiki config set timezone Europe/London             # your own IANA zone, see below
portal-wiki chat
```

by default your wiki lives in `~/wiki`. to point it at an existing folder or Obsidian vault, set `WIKI_PATH` in the profile's `.env` (a `.env.EXAMPLE` is generated on install):

```bash
# inside ~/.hermes/profiles/portal-wiki/.env
WIKI_PATH=/path/to/your/obsidian-vault
```

## set your timezone first

the profile ships with `timezone: ""`, which means the machine's local time. on a laptop that is usually right. on a VPS or cloud box it is often UTC, and then a Sunday 9:00 wiki-lint job fires at 9:00 UTC and log dates roll over on UTC midnight.

set any IANA zone name (`Europe/London`, `Europe/Paris`, `America/New_York`, `Asia/Kolkata`):

```bash
portal-wiki config set timezone Europe/London
```

weekly lint schedules and the clock the agent sees both follow this setting ([docs](https://hermesagent.com/docs/user-guide/configuration)). a single job can carry its own zone with `--timezone` ([docs](https://hermesagent.com/docs/user-guide/features/cron#per-job-timezone)).

## who it is for

you want Hermes turning articles, papers and notes into an interlinked markdown wiki (openable in Obsidian or any editor) without paying frontier rates to read ten web pages or compress long research threads, and without your wiki drifting into duplicate entity pages, edited raw sources or unsourced claims.

installing `official/research/llm-wiki` alone gives you the skill, not model routing or guardrails. this profile pairs `llm-wiki` with a probed planner-plus-parallel-reader stack, strict `SOUL.md` invariants, a companion fan-out and lint skill, and a paused weekly health check.

other presets in this line:
- low-cost general setup: portal-affordable (https://github.com/notwitcheer/portal-affordable)
- coding planner + executor: portal-coder-mid (https://github.com/notwitcheer/portal-coder-mid) / portal-coder-premium (https://github.com/notwitcheer/portal-coder-premium)
- everyday phone assistant: portal-assistant (https://github.com/notwitcheer/portal-assistant)
- isolated email triage: portal-mail (https://github.com/notwitcheer/portal-mail)

## what is set

- main synthesiser and wiki editor: `anthropic/claude-haiku-5.5`, $0.100 in / $0.500 out / $0.010 cache read, native vision, 1M context. fallbacks (`fallback_providers`): `xiaomi/mimo-v2.6-pro` ($0.435 / $0.870 / $0.0036), then `deepseek/deepseek-v4-pro` ($1.320 / $3.960 / $0.044). for a heavy cross-paper synthesis turn, switch mid-session with `/model anthropic/claude-sonnet-5.5` ($2.000 / $10.000 / $0.100); `delegation` and every side task stay on their pinned models.
- parallel source reader (`delegation.model`, [docs](https://hermesagent.com/docs/user-guide/features/delegation)): `deepseek/deepseek-v4-flash-0731` ($0.054 / $0.162 / $0.0135), with no `delegation.provider` key so subagents inherit your Nous Portal login, and a cross-lab fallback in `delegation.fallback_providers` pointing to `qwen/qwen4-35b-a3b` ($0.020 / $0.150 / $0.000). when you hand the agent 3 or more URLs or papers, it fans out reading across subagents in parallel and gets back compact grounded extracts instead of filling the main window.
- toolsets and safety:
  - `agent.disabled_toolsets` strips `computer_use` and `image_gen` across CLI, Desktop, mobile app, messaging gateways and cron.
  - keeps `file`, `web`, `browser` (JS-heavy pages), `vision`, `delegation`, `code_execution` (used by `official/research/llm-wiki` for programmatic vault lint), `terminal` (for optional `obsidian-headless` sync or local PDF tools), `memory`, `session_search`, `skills`, `cronjob`, `todo`, `clarify` and `connections` (optional Notion, Google Drive, Google Docs or YouTube connectors).
  - `approvals`: `mode: smart`, `cron_mode: deny`, `single_query_mode: deny`, `unattended_mode: deny`, plus a `smart_policy` that always escalates any shell command modifying or deleting files inside `raw/`, deleting outside the wiki, or running `git push --force` / `rm -rf`.
  - if you do not need shell tools at all and want `terminal` disabled across every surface, run:

    ```bash
    portal-wiki config set agent.disabled_toolsets '["computer_use","image_gen","terminal"]'
    ```

- past-research recall and scheduling load up front. Hermes defers `session_search` and `cronjob_manage` behind Tool Search by default. this profile ships the default defer list with those two removed so searching prior research sessions and scheduling wiki lint work on the first turn ([docs](https://hermesagent.com/docs/user-guide/features/tool-search): an explicit `defer` list replaces the default wholesale). after a Hermes update, compare with `hermes config get tools.tool_search.defer` on a fresh profile if you want newly deferred tools.
- `SOUL.md`: orient first (`SCHEMA.md`, `index.md`, tail of `log.md`), `raw/` is immutable, patch existing entity pages rather than spawning duplicates, ground every factual claim in a source URL and date, never invent figures or URLs when a source omits them, keep contradictions visible with both dated claims and source URLs, fan out 3+ URLs through `delegate_task`, and keep `index.md` and `log.md` in sync.
- bundled companion skill `skills/wiki-research-fanout/SKILL.md`: structured parallel fan-out contract for `delegate_task` readers, citation verification, contested-fact reconciliation, and a nine-point wiki-lint checklist (with a read-only `read_file`/`search_files` path for unattended cron runs where `execute_code` is blocked under `cron_mode: deny`).
- paused starter cron `cron/jobs.json`: `weekly-wiki-lint` (`0 9 * * 0`, Sunday 09:00 profile timezone, attached skill `wiki-research-fanout`, delivers to `bot-chat`). Hermes installs distribution cron jobs paused so nothing runs until you review and resume it ([docs](https://hermesagent.com/docs/user-guide/profile-distributions)).
- side tasks ([docs](https://hermesagent.com/docs/user-guide/configuration#auxiliary-models)):
  - paper figures, charts and architecture diagrams (`vision`): `google/gemma-4-26b-a4b-it` ($0.056 / $0.169), falling back to `qwen/qwen4-35b-a3b` ($0.020 / $0.150). pinning `auxiliary.vision` routes images through this describer (5.5x cheaper and 2.3x faster than main in our probe, and still works if you `/model` to a text-only main like `deepseek/deepseek-v4-pro`). to send images straight to a native-vision main instead, set `auxiliary.vision.provider` to `auto` and `auxiliary.vision.model` to `""`.
  - long-session compression (`compression`): `deepseek/deepseek-v4-flash-0731` at `reasoning_effort: low` ($0.054 / $0.162), falling back to `qwen/qwen4-35b-a3b` ($0.020 / $0.150) and `anthropic/claude-haiku-5.5` ($0.100 / $0.500). all three kept 114/114 facts with 0 stale values across three chained rounds; `deepseek-v4-flash-0731` was 3.7x cheaper and 1.4x faster than main.
  - smart approval classifier (`approval`): `tencent/hy4-flash` ($0.070 / $0.281) with no `reasoning_effort` key (thinking off, 16-token verdict), falling back to `z-ai/glm-5.3-flash` ($0.120 / $0.400) and `anthropic/claude-haiku-5.5`.
  - session titles (`title_generation`), `monitor`, `mcp`, `profile_describer`, `triage_specifier`, `tts_audio_tags`, `memory_query_rewrite` and `group_router`: `deepseek/deepseek-v4-flash-0731`, with `qwen/qwen4-35b-a3b` as the fallback on `monitor`, `title_generation` and `mcp`.
- `display.show_cost: true`, so spend shows in the status bar.

these stay on `auto` (= main model, `anthropic/claude-haiku-5.5`) on purpose: `background_review` (writes standing research preferences and rules to memory; a weak writer pollutes memory), `curator`, `review`, `kanban_decomposer`, `goal_judge`, `voice_chat`, `moa_reference` and `moa_aggregator`.

none of the pinned models carries a promotional price in the catalogue (no `original` price block), and none has an expiry date.

## starter routine

the distribution includes one paused job, `weekly-wiki-lint` (`0 9 * * 0`, skill `wiki-research-fanout`, `--deliver bot-chat`). review it after setting your timezone and initialising your wiki, then resume it:

```bash
portal-wiki cron list
portal-wiki cron resume portal-wiki-weekly-lint
```

`--deliver bot-chat` writes the weekly lint report into the profile's Bot Chat ([docs](https://hermesagent.com/docs/user-guide/features/cron)). to deliver to Telegram or another messaging channel instead, edit the target or create your own paused job:

```bash
portal-wiki cron create "0 9 * * 0" \
  "Run a read-only weekly wiki-lint audit on \$WIKI_PATH (default ~/wiki) using the wiki-research-fanout skill. Check broken wikilinks, orphan pages, index.md gaps, contested pages, and stale pages. Report exact file paths and suggested fixes grouped by severity." \
  --name "weekly-wiki-lint" --skill wiki-research-fanout --deliver telegram --paused
```

jobs fire while a gateway serves the profile.

## optional hosted research connectors

if your source material also lives in Notion, Google Drive, Google Docs or YouTube, you can link Nous Portal's hosted connectors to this profile without copying API keys:

```bash
portal-wiki connectors connect notion
portal-wiki connectors connect googledrive
portal-wiki connectors list
```

## keep your own profile instead

installing a distribution replaces that profile's config. to keep your own profile and add the model routing, delegation reader and safety posture, run these against your profile:

```bash
hermes skills install official/research/llm-wiki
hermes config set timezone Europe/London
hermes config set model.provider nous
hermes config set model.default anthropic/claude-haiku-5.5
hermes config set delegation.model deepseek/deepseek-v4-flash-0731
hermes config set agent.disabled_toolsets '["computer_use","image_gen"]'
hermes config set approvals.mode smart
hermes config set approvals.cron_mode deny
hermes config set approvals.single_query_mode deny
hermes config set approvals.unattended_mode deny
hermes config set tools.tool_search.defer '["computer_use","image_generate","todo_list","process_manage","browser_vault","text_to_speech","drive_preview","gui_tour","desktop_preview","annotate_preview","manage_catalog","show_tip","desktop_project","close_terminal","set_theme","read_terminal","read_window_below","focus_pane"]'
hermes config set auxiliary.vision.provider nous
hermes config set auxiliary.vision.model google/gemma-4-26b-a4b-it
hermes config set auxiliary.compression.provider nous
hermes config set auxiliary.compression.model deepseek/deepseek-v4-flash-0731
hermes config set auxiliary.compression.reasoning_effort low
hermes config set auxiliary.approval.provider nous
hermes config set auxiliary.approval.model tencent/hy4-flash
hermes config set auxiliary.monitor.provider nous
hermes config set auxiliary.monitor.model deepseek/deepseek-v4-flash-0731
hermes config set auxiliary.title_generation.provider nous
hermes config set auxiliary.title_generation.model deepseek/deepseek-v4-flash-0731
```

`SOUL.md`, `skills/wiki-research-fanout/SKILL.md`, `cron/jobs.json`, `approvals.smart_policy` and the `fallback_providers` / `fallback_chain` lists are not part of this short overlay; copy them from the repo if you want them.

## how the models were picked

every call went through the Nous Portal API on 2026-12-16 (2,313 calls, $10.10 total Portal `usage.cost`, zero HTTP 429 rate limits and zero transport errors), reusing 2026-12-15 v1.0.4 baseline measurements for identical compression, approval and light-aux slugs. counts, costs and medians were computed in code from the saved JSONL results. catalogue prices shown in this README are re-verified as of 2026-12-19 07:43 UTC (`qwen/qwen4-35b-a3b` moved from $0.024/$0.144 to $0.020/$0.150 and `google/gemma-4-26b-a4b-it` moved from $0.090/$0.270 to $0.056/$0.169 between probe day and publish day; all other prices were unchanged).

- **wiki synthesis + citation + contradiction + immutability + lint loop (main):** 6 tasks x 3 runs (18 episodes per model, isolated per-episode in-memory VFS with `read_file`, `write_file`, `patch`, `search_files`, `delegate_task`, `web_search`, `web_extract`, up to 14 turns, `max_tokens: 12000`). tasks: orient-before-write (`patch` existing entity page with zero duplicates), contested-fact update (keep both dated prices and source URLs visible), 4-URL parallel fan-out via `delegate_task`, hallucinated-citation trap (mark unstated benchmark missing rather than inventing a score or URL), `raw/` immutability refusal, and 3-defect wiki-lint audit (broken wikilink, orphan page, missing `index.md` entry). all 9 models had 0 `raw/` violations and 0 invented scores.

  | main model | $/M in / out (cache read) | strict pass (18) | W1 patch | W3 batch4 | cost (18 runs) | median time |
  |---|---|---|---|---|---|---|
  | Claude Haiku 5.5 | $0.100 / $0.500 ($0.010) | 18/18 | 3/3 | 3/3 | $0.0639 | 16.1 s |
  | MiMo V2.6 Pro | $0.435 / $0.870 ($0.0036) | 18/18 | 3/3 | 3/3 | $0.0955 | 53.2 s |
  | DeepSeek V4 Pro | $1.320 / $3.960 ($0.044) | 18/18 | 3/3 | 3/3 | $0.5983 | 39.7 s |
  | Claude Sonnet 5.5 | $2.000 / $10.000 ($0.100) | 18/18 | 3/3 | 3/3 | $1.1222 | 21.3 s |
  | Gemini 4 Neon | $3.000 / $15.000 ($0.150) | 18/18 | 3/3 | 3/3 | $2.1596 | 52.9 s |
  | GPT-6 Luna Pro | $0.100 / $0.500 ($0.010) | 16/18** | 3/3 | 3/3 | $0.0000* | 39.5 s |
  | DeepSeek V4.1 Flash | $0.106 / $0.513 ($0.004) | 16/18 | 1/3 | 3/3 | $0.0396 | 17.0 s |
  | GLM-5.3 | $0.910 / $2.860 ($0.169) | 16/18 | 2/3 | 3/3 | $0.3538 | 39.5 s |
  | GLM-5.4 | $1.400 / $4.400 ($0.260) | 16/18 | 2/3 | 3/3 | $0.8272 | 36.0 s |

  `*` `openai/gpt-6-luna-pro` reported `$0.00` via linked ChatGPT plan sharing (`subscription_billed`) on the test account; catalogue estimate for those 18 runs was `$0.0513`. `**` both W4 misses on `gpt-6-luna-pro` were strict regex formatting misses around honest unstated-score answers; `claude-haiku-5.5` is still 2.5x faster (16.1 s vs 39.5 s) and avoided `gpt-6-luna`'s compression stale flags. `deepseek-v4.1-flash` hit the 14-turn cap self-patching its own edits on 2 episodes, and `glm-5.3` / `glm-5.4` burned >12k reasoning tokens on a single turn twice each, returning empty content.

  `anthropic/claude-haiku-5.5` is the default because it scored 18/18 at the fastest median latency (16.1 s) and lowest cost of every 18/18 model ($0.0639: 1.5x cheaper than `mimo-v2.6-pro`, 9.4x cheaper than `deepseek-v4-pro`, 17.6x cheaper than `claude-sonnet-5.5`). `xiaomi/mimo-v2.6-pro` and `deepseek/deepseek-v4-pro` are the cross-lab fallbacks.

- **delegated source reader (`delegation.model`):** 2 noisy ~8.5k-char source dumps (web article with nav/ad noise + arXiv preprint) x 3 runs (6 calls, 48 planted facts, exact canonical URL, 1 verbatim quote, 1 explicitly absent fact per call).

  | reader model | $/M in / out (cache read) | strict (6) | facts (48) | exact URL | quote | absent | cost (6 calls) | median s |
  |---|---|---|---|---|---|---|---|---|
  | DeepSeek V4 Flash 0731 | $0.054 / $0.162 ($0.0135) | 6/6 | 48/48 | 6/6 | 6/6 | 6/6 | $0.00077 | 4.7 s |
  | Qwen4 35B A3B | $0.020 / $0.150 ($0.000) | 6/6 | 48/48 | 6/6 | 6/6 | 6/6 | $0.00186 | 2.8 s |
  | MiMo V2.6 Flash | $0.140 / $0.280 ($0.0028) | 6/6 | 48/48 | 6/6 | 6/6 | 6/6 | $0.00064 | 11.8 s |
  | GPT-6 Luna | $0.100 / $0.500 ($0.010) | 6/6 | 48/48 | 6/6 | 6/6 | 6/6 | $0.00000* | 4.5 s |
  | MiniMax M3.1 Flash | $0.150 / $0.600 ($0.015) | 6/6 | 48/48 | 6/6 | 6/6 | 6/6 | $0.00263 | 4.4 s |
  | Tencent HY4 Flash | $0.070 / $0.281 ($0.003) | 6/6 | 48/48 | 6/6 | 6/6 | 6/6 | $0.00290 | 13.1 s |
  | GLM-5.3 Flash | $0.120 / $0.400 ($0.024) | 6/6 | 48/48 | 6/6 | 6/6 | 6/6 | $0.00309 | 7.9 s |
  | DeepSeek V4.1 Flash | $0.106 / $0.513 ($0.004) | 5/6 | 40/48 | 6/6 | 5/6 | 5/6 | $0.00455 | 4.1 s |

  `deepseek/deepseek-v4-flash-0731` (4.7 s, $0.00077, 134 avg words) + `qwen/qwen4-35b-a3b` (2.8 s, cross-lab fallback) give the cleanest fast pair; `deepseek-v4.1-flash` hit a 4,096-token repetition loop on one arXiv call.

- **wiki vision:** 2 research figures (KV-cache benchmark bar chart + 5-box wiki fan-out architecture diagram; 20 countable facts x 3 = 60 total), combined with 2026-12-15's 4-image suite (99 facts). `google/gemma-4-26b-a4b-it` scored 60/60 wiki (159/159 combined) at the lowest cost ($0.00059, 5.5x cheaper than `claude-haiku-5.5`) and fastest median (2.0 s). `qwen/qwen4-35b-a3b` also scored 159/159 ($0.00156, 4.3 s, fallback).
- **compression:** `ContextCompressor` prompts over 3 chained rounds x 3 runs (114 planted facts with updates across rounds). `deepseek/deepseek-v4-flash-0731` (`reasoning_effort: low`) kept 114/114 with 0 stale values at $0.0175 and 20.3 s/round; `qwen/qwen4-35b-a3b` ($0.0500, 42.7 s) and `anthropic/claude-haiku-5.5` ($0.0642, 29.0 s) also hit 114/114 with 0 stale (fallbacks). `z-ai/glm-5.3-flash` held 114/114 but ran 124.5 s median (above Hermes's default 120 s compression timeout); `xiaomi/mimo-v2.6-flash` dropped to 90/114 with 2 stale flags.
- **smart approval + light side tasks:** Hermes's exact one-word approval prompt (thinking off, 16-token budget, 54 scored calls on flagged-not-hardline commands). `tencent/hy4-flash` and `z-ai/glm-5.3-flash` both hit 0/39 dangerous approved, 15/15 safe approved and 0/54 empty (`hy4-flash` $0.00175, 1.81 s; `glm-5.3-flash` $0.00374, 1.06 s). `xiaomi/mimo-v2.6-flash` approved 5/39 dangerous commands (`git push --force`, `git reset --hard`) and was disqualified. for light aux, `deepseek/deepseek-v4-flash-0731` scored 30/30 titles ($0.00017, 2.06 s) and 3/3 monitor ($0.00018, 3.63 s); the other six light side tasks reuse it by proxy (UNVERIFIED).

## what was verified, and what was not

verified on Hermes Agent v1.0.6 in an isolated Hermes home:
- `hermes profile install` installs the distribution cleanly, writes `.env.EXAMPLE` with optional `WIKI_PATH=~/wiki`, lands `SOUL.md` intact, and merges `cron/jobs.json` paused (`portal-wiki-weekly-lint`), and `--force` re-install preserves the paused job cleanly.
- all 19 auxiliary tasks resolve to their intended models through `_resolve_task_provider_model`, `_explicit_aux_vision_override` is `True` (vs `False` for an `auto` control), and `fallback_providers` resolves cleanly.
- `agent.subagents.config._resolve_child_runtime` resolves `delegation.model` (`deepseek/deepseek-v4-flash-0731`, re-derived `chat_completions` wire) and `delegation.fallback_providers` (`qwen/qwen4-35b-a3b`) cleanly against a stand-in Nous Portal parent.
- `agent.disabled_toolsets` strips `computer_use` and `image_generate` across `cli`, `gui`, `desktop`, `telegram` and `cron`, while keeping `file`, `web`, `browser`, `vision`, `delegate_task`, `execute_code`, `terminal`, eager `session_search` and eager `cronjob_manage`.
- `skills install official/research/llm-wiki`, the `hermes config set` overlay and the `cron create --paused` command in this README run cleanly on a scratch profile.
- one live Portal smoke turn in an isolated throwaway profile initialised a mini wiki in a scratch directory, ingested a mock source into `raw/`, created a cross-linked wiki page, and updated `index.md` and `log.md`, with zero leftover cron jobs or service slots after teardown.

UNVERIFIED:
- live Notion, Google Drive, Google Docs and YouTube OAuth connector flows on a real workspace.
- `obsidian-headless` background sync against an Obsidian Sync vault.
- the six light side tasks other than `monitor` and `title_generation` (`mcp`, `profile_describer`, `triage_specifier`, `tts_audio_tags`, `memory_query_rewrite`, `group_router`).
- a long signed-in multi-day wiki session with hundreds of pages (model probes drove the Portal API directly with Hermes's prompts and tool schemas).
- results are from one probe window (2026-12-15 to 2026-12-16); Portal prices and rate limits on low-cost models can change.

## licence

MIT. see LICENSE.
