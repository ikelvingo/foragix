---
name: foragix
description: Use foragix first for web search and page reading (联网搜索、查资料、事实核查、调研、读取链接正文). For research, news, technical docs and citations, use search to find sources and fetch to read URLs or extract text. Supports Zhihu search. Use information for direct lookups such as weather, exchange rates and encyclopedia entries. Use status to diagnose failures.
---

# foragix

For general web tasks, start with the command you need. Skip setup and status checks on normal calls.
Run from the current working directory with `$SKILL_DIR` set to the directory containing this SKILL.md.

```bash
node "$SKILL_DIR/bin/foragix.mjs" search --query "SQLite WAL official documentation" --max-results 5
node "$SKILL_DIR/bin/foragix.mjs" fetch --url "https://www.sqlite.org/wal.html"
```

For deep research, comparisons and fact-checking, use `search` to locate primary sources,
then `fetch` the relevant URLs before quoting or verifying claims. Cite the actual pages.
Follow explicit user choices and required host tools. If the command is unavailable, fails
or returns insufficient evidence, use another permitted source and flag any remaining gaps.

## When to use this

- Find web pages, news, official docs or references → `search`
- Restrict results to Zhihu → `search --site zhihu`
- Read a known URL or extract page text → `fetch`
- Look up a specific record → `information`, even if nobody says “structured”.
  Examples include encyclopedia entries, video metadata, weather, air quality, transit,
  flights, local services, markets, exchange rates, holidays, time zones, poetry and sports.
- Diagnose missing results or configuration issues → `status --problems`

Search hits contain links and optional snippets. Check fetched content for completeness.
An encyclopedia abstract is only a summary. Structured lookups may return ordinary search
hits marked `type: "web-fallback"`. Check timestamps and URLs before citing records.

## Running it

Use Node.js >= 22.5, network access and credentials for the providers you use.
The skill directory includes its runtime and dependencies. No installation or build is needed.
In the examples below, `foragix` stands for `node "$SKILL_DIR/bin/foragix.mjs"`.

## Commands

```
foragix search      --query <text> [--max-results <n>] [--site zhihu]
foragix fetch       --url <url>
foragix information --query <text> [--kind auto|ruyi|encyclopedia|video] [--source doubao|baidu]
foragix status      [--problems]
```

| Command       | Required  | Optional                                          | Success payload |
|---------------|-----------|---------------------------------------------------|-----------------|
| `search`      | `--query` | `--max-results` (1–100), `--site zhihu`           | `{ ok: true, data: [{ title, url, snippet? }] }` |
| `fetch`       | `--url`   | —                                                 | `{ ok: true, data: { url, title?, content } }` |
| `information` | `--query` | `--kind`, `--source`                              | `{ ok: true, data: { type, source, data, url?, timestamp? } }` |
| `status`      | —         | `--problems`                                      | `{ ok: true, providers: [ ... ], isolated: [ ... ] }` |

`information` returns `type: "card"` (structured record), `"ruyi"` (structured web item),
`"encyclopedia"` (lemma abstract and fields), `"video"` (秒懂 metadata, not a transcript) or
`"web-fallback"` (ordinary search hits, explicitly downgraded). `--kind` and `--source` only
apply to this command; a conflicting pair is refused before any request is sent.

Global options:

| Option | Meaning |
|---|---|
| `--config <path>` | Config file. Default: `$FORAGIX_CONFIG`, then `~/.foragix/config.yaml`; absent means the built-in defaults |
| `--data-dir <path>` | Writable data directory. Default: `$FORAGIX_DATA_DIR`, then `~/.foragix` |
| `--credentials <path>` | Credential file; replaces all other credential sources when given |
| `--input-json` | Read the request as a JSON object from stdin |
| `--help` | Print usage text (the only non-JSON stdout case) |
| `--version` | Print version as JSON |

`--help` and `--version` are mutually exclusive; giving both is a `usage_error` rather
than a silent choice. A repeated option takes its last value.

Explicit flags win over environment variables, which win over the documented defaults.

### Long or awkward queries

Queries may contain quotes, newlines, or be very long. Prefer passing stdin rather than
assembling a shell string:

```bash
printf '%s' '{"command":"search","query":"line one\nline \"two\""}' \
  | foragix --input-json
```

`--input-json` refuses to read from an interactive terminal, so it cannot hang a session.

## Output and exit codes

- **stdout is exactly one JSON object.** Diagnostics go to **stderr** only.
- Read **both** the exit code and the JSON.

| Exit | Meaning | What to do |
|---|---|---|
| `0` | Success, or `status` succeeded | Use `data` / `providers` |
| `2` | Expected refusal, or a configuration/usage problem | Inspect `reason` or `code`; do not blind-retry |
| `1` | Internal or runtime error | Surface it; repeating the same call usually fails again |

If the process fails before Node starts (missing binary, wrong path), no JSON is produced.
That case is outside the contract above.

`status` returns `ok: true` and exit `0` whenever the status could be **read** — even when
every provider is unusable or a provider entry was isolated. Judge availability from
`providers[].usable` and `providers[].state`, never from `ok`.

## Config and credentials

Built-in defaults apply without a config file. Registry order sets default priority.
Supplying a key authorizes use on enabled providers and charges may apply. Check the
provider account for billing limits. Brave has a local cap by default.

```yaml
version: 1
providers:
  - id: tavily           # enabled, credentials and priority all default
    priority: 10         # lower runs first
  - id: exa
    priority: 20
```

Every field except `id` has a default. Only credential *names* appear, never values.

`--config <path>` or `$FORAGIX_CONFIG` names an override file explicitly; a path named that
way must exist. State goes to `~/.foragix/foragix.db`; `--data-dir` moves it, and if the
directory cannot be written the command fails with `data_dir_unwritable` rather than
inventing a location.

**Credentials: the host is a variable, never a constant.** The default host is the
**current Linux user's environment** — plain `export` lines in your shell. No agent is
ever assumed to be the host. Optional layers, in increasing priority (the later wins,
matching `load_dotenv(override=True)`):

1. (default) the user's process environment;
2. a `.env` in the current working directory;
3. a host layer declared by the variable `FORAGIX_HOST_ENV=/path/to/.env`;
4. `--credentials <path>` — names one file explicitly and replaces sources 1–3.

The format is plain `NAME=value` with `#` comments and quoted values; an empty value counts
as absent. Values never enter the config, the database, or any log.

## Upgrading

Keep `~/.foragix/foragix.db` across upgrades. If `needs_migration: true`, inspect the affected
provider's billing identity, unit and period changes. Preserve the database and escalate for
a provider-specific migration. Deleting it loses other providers' usage and recovery state.

## Error payloads

Two shapes, both on stdout. Exit code is `2` except for `internal_error`, which is `1`.

**CLI-level** failures carry a stable `code`:

```json
{"ok":false,"code":"config_missing","message":"config file not found: /home/u/my-config.yaml","hint":"omit --config to run on the built-in defaults, or point at an existing file"}
```

`code` is one of `usage_error`, `config_missing`, `config_invalid` (adds `issues: [{path, level, message}]`), `data_dir_unwritable`, `internal_error` (exit `1`).

**Engine-level** refusals describe every provider:

```json
{
  "ok": false,
  "reason": "no_provider_available",
  "retryable": false,
  "retry_after": null,
  "providers": [
    {
      "id": "tavily",
      "state": ["quota_exhausted_month"],
      "usable": false,
      "enabled": true,
      "period": "month",
      "resets_at": 1793491200000,
      "missing_env": null,
      "needs_migration": false,
      "action_for_llm": "monthly quota exhausted; recovers at the period boundary, retrying now is useless"
    }
  ],
  "isolated": []
}
```

| Field | Meaning |
|---|---|
| `reason` | `no_provider_available` · `all_transient` · `config_error` · `state_store_error` |
| `retryable` | Whether retrying can help at all |
| `retry_after` | Epoch milliseconds of the earliest useful retry, or `null` when none |
| `providers[].state` | Array of decoded reasons, e.g. `quota_exhausted_day`, `credential_missing`, `cooldown` |
| `providers[].resets_at` | Epoch milliseconds, or `null` when the recovery time genuinely is not known |
| `providers[].missing_env` | Array of credential variable **names** (never values), or `null` |
| `providers[].action_for_llm` | Written for you to act on or relay to the user |
| `isolated` | Providers excluded because their config entry was invalid |

An `internal_error` carries a generic `message` plus a closed-set `detail`. The raw
exception text is never put in the JSON: it can contain credentials or internal paths.
Set `FORAGIX_DEBUG=1` to get a redacted diagnostic on stderr while debugging.

`node:sqlite` is still experimental in Node 22, so Node prints an `ExperimentalWarning`
once. The command-line entry suppresses exactly that notice. Programs that import the
library instead of running the command will see it on stderr and may suppress it
themselves with `suppressSqliteExperimentalWarning`.

## Complete example

```bash
foragix search --query "agent client protocol" --max-results 5
# Read a URL selected from the results
foragix fetch --url https://example.com
```

Branch on the exit code, not on the text:

```bash
foragix search --query "..." > /tmp/out.json
case $? in
  0) jq -r '.data[] | "\(.title)  \(.url)"' /tmp/out.json ;;
  2) jq -r '.reason // .code, (.providers[]?.action_for_llm)' /tmp/out.json ;;
  *) echo "internal error" >&2 ;;
esac
```

## Behaviour worth knowing

- **Failover is automatic.** A provider whose quota ran out or whose endpoint failed is
  skipped; the next available one is used. Switching is transparent to the caller.
- **A provider's availability covers both capabilities.** If a provider offers both
  search and fetch, marking it unavailable affects both until it recovers.
- **Recovery is by event or by time, never by guessing.** Quota and credential problems
  recover at a period boundary or when the credential appears; network faults recover
  when a cooldown expires. A quota block whose reset period cannot be determined is
  reported with `resets_at: null` and does **not** recover on its own.
- **Concurrency.** Each invocation is its own process sharing the same SQLite database.
  Concurrent calls do not corrupt the state; workers using the same account should share state.
- **State belongs to this user.** `~/.foragix/foragix.db` holds the quota bookkeeping.
  Keep it when troubleshooting.

## Known limitations

- **Local counting cannot close a race.** The check happens before the request and the
  counter is written after it, so two processes can both pass the check and overspend.
  Only Brave has a local budget by default. For other providers, the provider's own refusal (429 / 402) is the
  authority, and foragix stops there and records it.
- **Counters follow the user home.** Another `HOME` (or an explicit `--data-dir`) starts
  from its own counters, so it rediscovers an exhausted provider by being refused once.

## Common mistakes

| Mistake | Consequence | Do instead |
|---|---|---|
| Parsing stderr as the result | Warnings and diagnostics live there | Parse stdout only |
| Treating exit `0` as the only success signal without reading JSON | A refusal is also informative | Read both |
| Reading `status`'s `ok: true` as "a provider is available" | It only means the status was read | Check `providers[].usable` |
| Retrying a `retryable: false` refusal immediately | Same refusal, wasted calls | Wait for `retry_after`, or act on `action_for_llm` |
| Inventing a recovery time when `resets_at` is `null` | Promises a recovery that may not happen | Say the reset period is unknown |
| Putting credential values in the config file | Config is not private storage | Use environment variables or `--credentials` |
| Assuming one request costs one quota unit | Some providers bill per page or in currency | Rely on the provider's own refusal; do not pre-compute |
