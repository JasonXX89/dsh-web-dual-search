---
name: web-dual-search
description: "网络检索与抓取双后端插件（Tavily & TinyFish）。提供网页搜索（search）与网页正文抓取（fetch/extract）能力，双后端可独立配置、按需混搭。"
---

# Web 双后端搜索与抓取插件 (web-dual-search)

为网络能力接缝（`ctx.web`）提供 Tavily 与 TinyFish 双后端支持。搜索与抓取可独立配置、按需混搭。

## 架构与 Provider ID

| Provider ID | 搜索接口 (`search`) | 页面抓取 (`fetch`) | 凭证名称 |
| --- | --- | --- | --- |
| `tavily` | `POST {baseURL}/search` | `POST {baseURL}/extract` | `TAVILY_API_KEY` |
| `tinyfish` | `GET api.search.tinyfish.ai` | `POST api.fetch.tinyfish.ai` | `TINYFISH_API_KEY` |

- **单一插件规避歧义**：web 接缝的默认兜底规则是选取“恰好一个可用 provider”。双后端集中在单一插件注册显式 id，彻底避免两把 key 同时存在时抛出 `WEB_PROVIDER_AMBIGUOUS`。
- **字段适配**：
  - Tavily：映射 `content` -> `snippet`，`raw_content` -> `summary`，页面抽取走 `/extract` 路由（支持失败页结构化返回 502，不中断调用链路）。
  - TinyFish：直映射 `snippet`，空结果自动进行一次有界重试。

## 配置与切换方式

在对应 Profile 或 Agent Home 的 `cordis.patch.yml` 中指定 provider（搜索与抓取相互独立）：

```yaml
- id: web
  config:
    searchProvider: tavily      # 可选 tavily 或 tinyfish
    fetchProvider: tavily       # 可选 tavily 或 tinyfish
```

### 插件自身参数微调

```yaml
- id: web-dual-search
  config:
    attempts: 2
    retryDelayMs: 500
    tavily:
      count: 10
      depth: basic              # basic 或 advanced
      includeAnswer: true
      includeRawContent: false
    tinyfish:
      maxResults: 10
```

## 凭证配置顺序

插件支持 4 级凭证查找：
1. 插件配置项字面值 `apiKey`；
2. 凭证服务中配置的 `refs.TAVILY_API_KEY` / `refs.TINYFISH_API_KEY`；
3. Provider 本地配置存储（`~/.tavily/.env`、`~/.tinyfish/config.json`）；
4. 环境变量（`process.env.TAVILY_API_KEY`、`process.env.TINYFISH_API_KEY`）。

## 自检与验证

1. **测试用例验证**：
   ```bash
   node test/providers.test.mjs
   ```
2. **配置挂载验证**：
   ```bash
   node -e 'import("./lib/index.js").then(m => console.log(m.name))'
   ```
