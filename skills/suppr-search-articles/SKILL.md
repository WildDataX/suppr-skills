---
name: suppr-search-articles
description: 超能文献（Suppr）学术文献检索 API。当用户需要用中文或英文自然语言检索学术论文、查找 PubMed 文献、核查真实参考文献或获取 DOI/PMID/影响因子等元数据时激活。
---

# 超能文献（Suppr）学术文献检索 API

超能文献（Suppr）提供基于 PubMed 的 AI 语义文献检索服务，支持直接用中文或英文自然语言提问，无需手写复杂的布尔检索式或 MeSH 词表，返回可溯源的真实文献元数据。

- **API 基础地址**：`https://api.suppr.wilddata.cn`
- **开发者与 API 文档**：https://suppr.wilddata.cn/developers
- **密钥管理地址**：https://suppr.wilddata.cn/api-keys
- **认证请求头**：`Authorization: Bearer <your_api_key>`（优先读取环境变量 `SUPPR_API_KEY`）

## 何时激活

- 用户需要按研究问题检索生物医学或跨学科学术论文
- 用户希望用中文直接搜索 PubMed 文献
- 用户需要获取真实存在的论文标题、摘要、DOI、PMID、影响因子、被引次数与作者单位，避免大模型编造参考文献

## API 端点

### 语义文献检索

```http
POST https://api.suppr.wilddata.cn/v1/docs/semantic_search
Content-Type: application/json
Authorization: Bearer <your_api_key>
```

| 参数 | 类型 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| `query` | String | 是 | - | 中文或英文自然语言检索问题 |
| `topk` | Integer | 否 | `20` | 最大返回条数，范围 `1`–`100` |
| `return_doc_keys` | String[] | 否 | `[]` | 按需指定返回的文献字段列表（建议显式传入所需字段以节省上下文） |
| `auto_select` | Boolean | 否 | `true` | 是否由 AI 自动筛选与问题相关性更高的文献 |
| `search_mode` | String | 否 | `"basic"` | 检索模式：`"basic"`（标准语义检索，默认）或 `"deep"`（多轮深度检索，适合复杂临床问题与跨学科综述） |

## `return_doc_keys` 支持字段一览

| 分类 | 可选字段 |
| --- | --- |
| 核心内容 | `title`（标题）、`abstract`（摘要）、`snippet`（命中片段）、`link`（PubMed 链接） |
| 唯一标识符 | `doi`、`pmid`、`pmcid`、`pii`、`elocation_doi`、`elocation_pii` |
| 期刊与影响力 | `publication`（期刊全称）、`publication_abbr`（期刊缩写）、`publication_nlm_id`、`impact_factor`（影响因子）、`cited_by_num`（被引次数）、`publisher`、`publisher_abbr`、`publisher_location`、`p_issn`、`e_issn`、`l_issn` |
| 发表时间与卷期 | `pub_year`、`pub_month`、`pub_day`、`pub_season`、`article_pub_year`、`article_pub_month`、`article_pub_day`、`issue_pub_year`、`issue_pub_month`、`issue_pub_day`、`datetime`、`pub_volume`、`pub_issue`、`pub_page`、`pub_start_page`、`pub_end_page`、`pub_model`、`pub_source_str` |
| 作者、语言与图表 | `authors`（姓名与机构）、`language`、`pub_language`、`i18n_infos`、`figure_ids`、`figure_urls`、`table_ids` |

## 推荐调用范式

```bash
curl -sS -X POST https://api.suppr.wilddata.cn/v1/docs/semantic_search \
  -H "Authorization: Bearer $SUPPR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "阿尔茨海默病血液生物标志物早期诊断临床研究",
    "topk": 10,
    "search_mode": "basic",
    "return_doc_keys": ["title", "abstract", "doi", "pmid", "publication", "pub_year", "impact_factor", "cited_by_num", "authors", "link"],
    "auto_select": true
  }'
```

## 响应格式与引用纪律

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
    ],
    "consumed_points": 20
  },
  "msg": ""
}
```

- `code` 为 `0` 表示成功；非 `0` 时查看 `msg`。
- 整理综述或回复用户时，仅引用 `search_items[].doc` 中实际返回的 `title`、`doi`、`pmid` 与 `link`，并在正式学术投稿场景提示核对原始文献全文。
- 接口速率限制：60 次/分钟。
