---
name: suppr-search-articles
description: 超能文献（Suppr）PubMed 学术文献语义检索技能。当用户需要用中文或英文自然语言检索学术论文、查找 PubMed 临床试验与综述、核查真实参考文献或获取 PMID/DOI/影响因子等可溯源元数据时激活。
license: MIT
---

# 超能文献（Suppr）学术文献检索

直接用中文或英文研究问题检索 PubMed 生物医学与跨学科文献，无需手写复杂布尔检索式或记忆 MeSH 词表，返回真实可核验的标题、摘要、PMID、DOI、期刊与影响因子——**严禁编造未经接口返回的参考文献**。

## 密钥读取与前置说明

API 密钥优先从环境变量 `SUPPR_API_KEY` 读取；若未设置，再读取用户本机配置文件 `${XDG_CONFIG_HOME:-$HOME/.config}/suppr/.env`（与 `suppr-mcp` 共用，重装或升级后持续有效）：

```bash
# 引导用户保存一次即可跨会话生效（将 sk-your_key 替换为真实密钥）
dir="${XDG_CONFIG_HOME:-$HOME/.config}/suppr"
mkdir -p "$dir" && (umask 077 && echo 'SUPPR_API_KEY=sk-your_key' > "$dir/.env")
```

- 用户创建密钥入口：<https://suppr.wilddata.cn/api-keys>
- 若环境变量与配置文件均无密钥，先告知用户前往上述页面创建并配置，**绝不猜测或虚构密钥**。
- **积分消耗说明**：标准模式（`basic`）消耗 `5 + ceil(0.25 * topk)` 积分（`auto_select=false` 时固定 `5` 积分）；深度模式（`deep`）消耗 `15 + ceil(0.5 * topk)` 积分。若用户要求大批量循环检索多个主题，先估算积分消耗并征得同意。

## API 调用规范

```http
POST https://api.suppr.wilddata.cn/v1/docs/semantic_search
Content-Type: application/json
Authorization: Bearer <SUPPR_API_KEY>
```

| 参数 | 类型 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| `query` | String | 是 | - | 中文或英文自然语言检索问题 |
| `topk` | Integer | 否 | `20` | 候选检索条数上限（`1`–`100`），经 AI 优选后返回不超过 `topk` 条相关文献 |
| `search_mode` | String | 否 | `"basic"` | `"basic"`（标准语义检索，默认）或 `"deep"`（多视角深度检索，适合复杂临床机制与综述课题；网页端专家模式同款规模对应 `topk: 40`） |
| `auto_select` | Boolean | 否 | `true` | 是否启用 AI 相关性优选（仅 `basic` 可设为 `false`，`deep` 固定启用） |
| `return_doc_keys` | String[] | 否 | `[]` | 按需指定返回字段（建议显式传入所需字段以节省上下文） |

## 推荐执行命令

```bash
key="${SUPPR_API_KEY:-}"
if [ -z "$key" ] && [ -f "${XDG_CONFIG_HOME:-$HOME/.config}/suppr/.env" ]; then
  key=$(grep -E '^(export[[:space:]]+)?SUPPR_API_KEY=' "${XDG_CONFIG_HOME:-$HOME/.config}/suppr/.env" | tail -n 1 | cut -d= -f2- | sed -e 's/^[[:space:]"'\'']*//' -e 's/[[:space:]"'\'']*$//')
fi

curl -sS -X POST https://api.suppr.wilddata.cn/v1/docs/semantic_search \
  -H "Authorization: Bearer $key" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "阿尔茨海默病血液生物标志物早期诊断临床研究",
    "topk": 10,
    "search_mode": "basic",
    "auto_select": true,
    "return_doc_keys": ["title", "abstract", "doi", "pmid", "publication", "pub_year", "impact_factor", "cited_by_num", "authors", "link"]
  }'
```

## `return_doc_keys` 可选字段

| 分类 | 可选字段 |
| --- | --- |
| 核心内容 | `title`、`abstract`、`snippet`、`link` |
| 唯一标识符 | `doi`、`pmid`、`pmcid`、`pii`、`elocation_doi`、`elocation_pii` |
| 期刊与影响力 | `publication`、`publication_abbr`、`publication_nlm_id`、`impact_factor`、`cited_by_num`、`publisher`、`p_issn`、`e_issn`、`l_issn` |
| 发表时间与卷期 | `pub_year`、`pub_month`、`pub_day`、`datetime`、`pub_volume`、`pub_issue`、`pub_page`、`pub_source_str` |
| 作者、语言与图表 | `authors`、`language`、`pub_language`、`figure_ids`、`figure_urls`、`table_ids` |

## 响应解析与引用纪律

```json
{
  "code": 0,
  "data": {
    "search_items": [
      {
        "doc": {
          "title": "论文标题",
          "abstract": "论文摘要...",
          "doi": "10.1007/xxxxx",
          "pmid": "35397038",
          "link": "https://pubmed.ncbi.nlm.nih.gov/35397038",
          "publication": "期刊名称",
          "pub_year": 2024,
          "impact_factor": 5.2
        },
        "search_gateway": "pubmed"
      }
    ]
  },
  "msg": ""
}
```

- `code === 0` 表示成功；非 `0` 时向用户说明 `msg`（如积分不足引导前往 <https://suppr.wilddata.cn/pricing/api-credits>）。
- 撰写综述或回答时，仅引用 `data.search_items[].doc` 中实际返回的 `title`、`doi`、`pmid` 与 `link`；正式投稿前提醒核对原文全文。
- 速率限制：`60` 次/分钟。完整机器可读说明见 <https://suppr.wilddata.cn/developers/docs.md>。
