# Research index

Design decisions and findings for llm-catalogue. Read this first in a new session.

## Decisions

- [0001 — Why this repo exists](0001-why-this-repo-exists.md): the plan, copied from chat 0048. The three kinds of fact, why the repo is public, git-dependency pinning, the rollout order across the five apps.
- [0002 — The catalogue as built](0002-the-catalogue-as-built.md): name, layout, one writer per fact, `None` for unmeasured, `none` on the ladder, the extra fields, how refresh fails.
- [0003 — What the first refresh and probes found](0003-first-refresh-and-probes.md): DeepInfra discounts, OpenAI price cuts and long-context tier, Sonnet 5.5 cache at 0.05x, Claude 5.5 and MiMo probe results. Read before piloting an app.
- [0004 — Adding DeepSeek-V4.1-Flash-1017](0004-deepseek-v4.1-flash-1017.md) (entry superseded by 0014): the first model added after the build. Probed fresh on DeepInfra, ladder `none/low/high/max`, 0.51 promo discount, not on Together yet.
- [0005 — V4.1-Flash-1017 replaces the September checkpoint and becomes the default](0005-v4.1-flash-1017-replaces-september-and-becomes-default.md) (1017 itself replaced by 1214 in 0014): the September entry is removed; assistant defaults and every use of the old Flash move to 1017; wandly and legal switch only after their quality harnesses pass.
- [0006 — V4.1-Flash-1017 on Together](0006-v4.1-flash-1017-on-together.md) (entry superseded by 0014): probed fresh on Together. Unset is **on** (unlike DeepInfra), ladder `none/high/max` (`low` doesn't separate), no cost reported, 3-4x DeepInfra's price.
- [0007 — GPT-6.1 Sol: the real window, and replay measured](0007-gpt-6.1-sol-window-and-replay.md): `context_tokens` 272,000 → 922,000 off the model page (the floor made wandly's thread ceiling negative); `none`/`minimal` 400, all five levels call tools; replayed encrypted reasoning is counted as input, across turns too.
- [0008 — Tools and reasoning replay on the frontier gateways](0008-frontier-reasoning-replay.md): the four OpenAI models call tools with reasoning on through `/v1/responses` (`supports_tools=True`); encrypted items and Anthropic's signed thinking, resent between tool calls, are counted as input on all six models (`preserves_replayed_reasoning=True`). Anthropic also accepts the loop with them left out, so dropping them fails silently.
- [0009 — GPT-6.1 Terra, and Sol's images and temperature](0009-gpt-6.1-terra.md): `openai:gpt-6.1-terra` added, $1 / $5, 922,000 window, ladder `none` to `max` (Sol rejects `none`), temperature 400, images, replay counted. Sol gains `supports_images=True` and `supports_temperature=False`. No 6.1 Luna exists. GLM-5.3-Flash's promotion ended.
- [0010 — ChatGPT plan usage is not a gateway here](0010-chatgpt-plan-usage.md): the plan is the Responses API with an OAuth token and matched `openai:` on every catalogued fact (wandly 0205), so no `chatgpt:` gateway. For apps: `stream=False` is a 400, `max_output_tokens` is enforced, and plan-written reasoning is silently ignored by the API. **Since measured: `gpt-5.5` is not served on the plan, Sol at `high` reasons about 40% as much there, and the plan's prompt cache needs a `session_id` header.**
- [0011 — GPT-6.2 Sol](0011-gpt-6.2-sol.md): `openai:gpt-6.2-sol` added. Same prices ($2 / $10, cache 0.05x), 922,000 window, ladder `low` to `max` (`none` 400), temperature 400, images and replay counted as 6.1 Sol. A drop-in rename for apps. No 6.2 Terra exists.
- [0012 — GPT-6.2 Astra, and what the ChatGPT plan serves](0012-gpt-6.2-astra.md) (entry superseded by 0013): `openai:gpt-6.2-astra` added, $8 / $40 (4x Sol), otherwise the same facts as 6.2 Sol. The plan serves 6.1/6.2 Sol and 6/6.2 Astra; **Astra for Law (`gpt-6.2-astra-law`) is refused on the plan and missing on the API key** (Enterprise, Trusted Access only).
- [0013 — GPT-6.3 Astra replaces 6.2 Astra, and every app offers it](0013-gpt-6.3-astra-replaces-6.2.md): `openai:gpt-6.3-astra` replaces `openai:gpt-6.2-astra`. Same price ($8 / $40) and the same measured facts; served on the plan. Lachlan's call: it goes into every app's menu, and no default moves. The kit maps stored 6.2 Astra conversations to 6.3. **Rolled out 2026-12-13** to every app with an OpenAI key (fitness has none) and personal-agent's `/model`.
- [0014 — V4.1-Flash-1214 replaces 1017](0014-v4.1-flash-1214-replaces-1017.md) (D1 the measurements, D2 replace, D3 menus, D4 no harness first): both 1017 entries are replaced. On DeepInfra **unset now thinks** (`below_max`) and `low` left the ladder (`none/high/max`); on Together `max` left it (`none/high`) and the price fell to $0.24 / $0.96. Apps keep `high` as the blank position on both. Default in chat and fitness; offered in wandly, moving-house and personal-agent.

## Across repos

- **OpenAI calls on the ChatGPT plan, the API key as fallback: done 2026-11-15** in all three
  apps, through a `chatgpt-plan` package in `../shared-tools`. The record is
  `../legal-assistant/research/0042-openai-calls-on-the-chatgpt-plan.md`. What it measured
  that bears on this catalogue is appended to 0010, with one open question for Lachlan:
  whether the plan now differs enough from the API to be a gateway here.

## Debug notes

None yet. Issue-specific investigations go in `debug/YYYY-MM-DD-slug.md`.
