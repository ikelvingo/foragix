# foragix

foragix is a web-search and page-fetch tool for AI agents: it pools the free quotas of 20 providers — whoever still has free quota goes first, and spent ones fail over automatically.

English | [简体中文](README.zh-CN.md)

## Quick start

```bash
npx skills add ikelvingo/foragix -g
export TAVILY_API_KEY=<your key>
```
Once installed, the agent uses it through `SKILL.md`; run `status` any time to check the install and missing keys.

## System requirements

- Node.js 22.5.0 or later (for the built-in `node:sqlite` used for local state; no separate SQLite installation is needed).
- Network access to the APIs of the enabled providers.

## Tools provided by this skill

- **`search`**: Search the web and return relevant pages with snippets.
- **`fetch`**: Read the content of a specified web page.
- **`status`**: Check whether search and page-reading providers are available and help diagnose why a service may be unavailable.
- **`information`**: Look up specific information directly, such as weather, encyclopedia entries, exchange rates, or Zhihu content. In addition to web search and page fetching, the agent can use this tool to choose a suitable source based on the type of question:
  - **Structured information such as weather, air quality, travel, exchange rates, market quotes, holidays, and sports events**: Prefer [Doubao Search Custom (Volcano Ruyi)](https://docs.volcengine.com/docs/networked-search/huoshan-ruyi-data-structure?lang=zh); it shares its usage count with Doubao Search.
  - **Baidu Baike entries and senses**: Prefer the Baidu Baike API. Usage is counted separately, with 100 free requests per day.
  - **Baidu Miaodong (秒懂百科) video information**: Prefer the Baidu Miaodong API. Usage is counted separately, with 50 free requests per day.
  - **Zhihu content**: Prefer Zhihu site search. Search results are snippets, and searches count toward Zhihu's shared daily allowance of 5,000. When reading a Zhihu page, the agent still attempts to fetch its page content; Zhihu's official full-text API only supports content created by the current account.
  - **Other web pages**: Continue using the existing web-search and page-fetch providers.

  If the preferred source has no suitable result, the agent tries other available channels and indicates when the result is a fallback. Baike content may be a summary rather than the full entry; Miaodong returns video information, not subtitles. Provider free quotas are counted separately, and exceeding them may incur charges; local usage records do not represent the balance in a provider account.

> [!TIP]
> For web research, ask the agent to use foragix `search` to find sources and `fetch` to read them. Keep other tools available for fallback. Research workflows with their own routing may need this preference in the task instructions.

## Ways to hand over a key (highest priority first)

1. `--credentials <file path>`: use this key file (any file path works; the environment variable `FORAGIX_CREDENTIALS=<file path>` is equivalent); it replaces every way below.
2. `FORAGIX_HOST_ENV=<file path>`: declare a key file (any file path).
3. A `.env` file in the current working directory.
4. System environment variables: `export TAVILY_API_KEY=<your key>`.

Whichever way: the key value goes only to the environment or that file — the config file always names the variable and never holds the value.

## Configuration reference

The config file lives at `~/.foragix/config.yaml` (optional: omit it to use the built-in defaults; anything you write overrides them). Keys come from the ways above; the config file always names the variable and never holds the value. The table below lists each provider's optional `account` settings; API keys go under `credentials` or in the environment, not `account`.

```yaml
version: 1                     # only 1 is accepted
providers:
  - id: tavily                 # required; one of the 21 ids
    enabled: true              # default: true
    priority: 30               # overriding to 30; omit = list position ×10, lower runs first
    credentials:               # omit the whole block = each provider's own declared names
      - name: TAVILY_API_KEY   # the environment variable NAME, never the value
        required: true         # without the variable the provider is not used
    account: {}                # optional provider-specific settings; see the table below
  - id: minimax_cn            # default-off: enable explicitly only when intended
    enabled: true
    account:
      base_url: https://api.minimax.cn
  - id: minimax
    enabled: true              # default-off; turned on explicitly here
    account:
      base_url: https://api.minimax.io
```

| provider id | `account` key | What to enter | Default |
| --- | --- | --- | --- |
| `minimax_cn` | `base_url` | Optional MiniMax CN API host override | `https://api.minimax.cn` |
| `keenable` | — | No provider-specific `account` setting | — |
| `searxng` | `base_url` | URL of your SearXNG instance | `https://search.ikelvin.space:8443` |
| `minimax` | `base_url` | Optional MiniMax API host override | `https://api.minimax.io` |
| `tinyfish` | — | No provider-specific `account` setting | — |
| `you` | — | No provider-specific `account` setting | — |
| `zhihu` | `db` | `zhihu` calls the Zhihu site-search endpoint; `global` calls general search with `SearchDB=all` | `zhihu` |
| `anysearch` | — | No provider-specific `account` setting | — |
| `ollama` | — | No provider-specific `account` setting | — |
| `parallel` | — | No provider-specific `account` setting | — |
| `linkup` | — | No provider-specific `account` setting | — |
| `exa` | — | No provider-specific `account` setting | — |
| `metaso` | — | No provider-specific `account` setting | — |
| `firecrawl` | — | No provider-specific `account` setting | — |
| `tavily` | — | No provider-specific `account` setting | — |
| `brave` | `capped_free` | `true` keeps the local free-usage cap; `false` removes it | `true` |
| `doubao` | `version` | `global` uses Global Search; `custom` uses Custom (Ruyi) Search | `global` |
| `baidu` | — | No provider-specific `account` setting | — |
| `deepseek` | — | No provider-specific `account` setting | — |
| `zhipu_cn` | `base_url` | Optional Zhipu CN API host override | `https://open.bigmodel.cn/api/paas/v4` |
| `zhipu` | `base_url` | Optional Zhipu API host override | `https://api.z.ai/api/paas/v4` |

For example, to make the `zhihu` provider search the wider web, set `db` under its `account`:

```yaml
- id: zhihu
  account:
    db: global
```

Leave `account` empty or omit it to use the default shown above.
An explicit `site:zhihu` on a search request always selects the Zhihu site-search endpoint, even when `db` is `global`.

- A duplicate `id` or unknown top-level keys: startup is refused.
- A wrong entry inside one provider (unknown key, unknown credential name, bad value): only that provider is isolated; the rest keep working.
- Providers not listed join the pool with their defaults; the five default-off ones are `minimax`, `minimax_cn`, `zhipu`, `zhipu_cn`, `deepseek`.
- To use another config file: `--config <path>` (or the env var `FORAGIX_CONFIG`); the file must exist, otherwise startup fails.

## Where the counters live

Search counters are kept on this machine in `~/.foragix/`; upgrades and reinstalls keep them; `config.yaml` also lives there. Deleting the folder starts from zero, and another computer keeps another set of counters.

## Provider list

| id | credential variable | default |
| --- | --- | --- |
| `minimax_cn` | `MINIMAX_API_KEY` | false |
| `keenable` | `KEENABLE_API_KEY` | true |
| `searxng` | none | true |
| `minimax` | `MINIMAX_GLOBAL_API_KEY` | false |
| `tinyfish` | `TINYFISH_API_KEY` | true |
| `you` | `YDC_API_KEY` | true |
| `zhihu` | `ZHIHU_API_KEY` | true |
| `anysearch` | `ANYSEARCH_API_KEY` | true |
| `ollama` | `OLLAMA_API_KEY` | true |
| `parallel` | `PARALLEL_API_KEY` | true |
| `linkup` | `LINKUP_API_KEY` | true |
| `exa` | `EXA_API_KEY` | true |
| `metaso` | `METASO_API_KEY` | true |
| `firecrawl` | `FIRECRAWL_API_KEY` | true |
| `tavily` | `TAVILY_API_KEY` | true |
| `brave` | `BRAVE_API_KEY` | true |
| `doubao` | `DOUBAO_SEARCH_API_KEY` | true |
| `baidu` | `BAIDU_API_KEY` | true |
| `deepseek` | `DEEPSEEK_API_KEY` | false |
| `zhipu_cn` | `ZHIPU_API_KEY` | false |
| `zhipu` | `ZAI_API_KEY` | false |

- `keenable`: 100,000 free search/fetch requests per month; purchased-credit behavior follows the Keenable account. See the [REST API docs](https://docs.keenable.ai/api-reference).
- `parallel`: Search plus page extraction (the Extract API). Qualified organizations with a credit card receive a $5 credit each calendar month; it does not accumulate and unused balance expires at month end. At the fast-search and extract rates that is about 5,000 requests. `--site zhihu` is served through Parallel's native domain filter. See the [API docs](https://docs.parallel.ai).

## Known limitations
- Locally counted usage is an estimate; the provider's own refusal is the authority.
- Counters follow the machine: another computer or user directory keeps its own separate set.
- Search, page fetching, and information lookup only; no crawling or page interaction.
