---
name: suppr-translate
description: 超能文献（Suppr）文档翻译 API。当用户需要翻译文档（PDF 含扫描件、Word、Excel、PowerPoint、TXT、HTML）、开启公式优化或专名一致性、查询翻译进度、下载译文或停止任务时激活。
---

# 超能文献（Suppr）文档翻译 API

超能文献（Suppr）提供 AI 驱动的专业保版式文档翻译服务，支持 PDF（含无文字层扫描版 PDF 自动 OCR 翻译）、Word（`.docx`）、Excel（`.xlsx`）、PowerPoint（`.pptx`）、TXT、HTML 等格式。

- **API 基础地址**：`https://api.suppr.wilddata.cn`
- **开放 API 文档**：https://openapi.suppr.wilddata.cn/introduction.html
- **密钥管理地址**：https://suppr.wilddata.cn/api-keys
- **认证请求头**：`Authorization: Bearer <your_api_key>`（优先读取环境变量 `SUPPR_API_KEY`，严禁将用户密钥硬编码写入代码或输出到公开日志）

## 何时激活

- 用户需要翻译本地或在线文档（`.pdf`、`.docx`、`.xlsx`、`.pptx`、`.txt`、`.html`）
- 用户需要保留双栏排版、优化学术数学公式，或统一全文专业术语/专名译法
- 用户需要查询翻译任务进度、下载译文，或停止正在进行的任务并退回积分

## API 端点

### 1. 创建翻译任务（本地文件上传 `multipart/form-data`）

```http
POST https://api.suppr.wilddata.cn/v1/translations
Content-Type: multipart/form-data
Authorization: Bearer <your_api_key>
```

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `file` | File | 与 `file_url` 二选一 | 本地待翻译文档文件（单文件最大 **300MB**） |
| `file_url` | String | 与 `file` 二选一 | 公开可访问的文档 URL |
| `file_name` | String | 否 | 自定义源文件名（如 `paper.pdf`） |
| `from_lang` | String | 否 | 源语言代码，默认 `auto`（自动识别） |
| `to_lang` | String | 是 | 目标语言代码（不可为 `auto`，且不可与源语言相同） |
| `optimize_math_formula` | Boolean | 否 | 是否优化数学公式（仅支持有文字层的 PDF，额外每页 10 积分，无页数限制；扫描版 PDF 自动忽略且不收费），默认 `false` |
| `keep_entity_consistency` | Boolean | 否 | 是否尽量统一全文专有名词与术语译法（默认 `false`；文本类文件额外每 150 个源文 token 计 1 积分向上取整，扫描版 PDF 每页另加 10 积分） |

### 2. 创建翻译任务（远程链接 `application/json`）

仅在传入 `file_url` 时支持 JSON 请求体：

```http
POST https://api.suppr.wilddata.cn/v1/translations
Content-Type: application/json
Authorization: Bearer <your_api_key>

{
  "file_url": "https://example.com/paper.pdf",
  "file_name": "paper.pdf",
  "from_lang": "en",
  "to_lang": "zh-cn",
  "optimize_math_formula": true,
  "keep_entity_consistency": true
}
```

### 3. 获取单个翻译任务详情

```http
GET https://api.suppr.wilddata.cn/v1/translations/{task_id}
Authorization: Bearer <your_api_key>
```

### 4. 分页获取翻译任务列表

```http
GET https://api.suppr.wilddata.cn/v1/translations?offset=0&limit=20
Authorization: Bearer <your_api_key>
```

| 查询参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `offset` | Integer | `0` | 分页偏移量（`>= 0`） |
| `limit` | Integer | `20` | 每页数量（`1`–`100`） |
| `task_id` | String | - | 可选；提供时返回该单个任务详情 |

### 5. 停止翻译任务并退还积分

```http
POST https://api.suppr.wilddata.cn/v1/translations/{task_id}/stop?reason=用户取消
Authorization: Bearer <your_api_key>
```

## 计费、扫描件与预检规则

- **扫描版 PDF 自动识别**：无文字层的扫描版 PDF 会自动先识别文字再翻译，基础计费为 **30 积分/页**（若开启 `keep_entity_consistency` 另加 **10 积分/页**；`optimize_math_formula` 对扫描件自动忽略且不收费）。
- **空文本扣费前拦截**：若上传文件不含可翻译文字，服务端会在**扣费前直接拒绝**（返回业务码 `9331`，`msg` 写明具体原因），不消耗积分。
- **单文件体积限制**：开放 API 默认上限 **300MB**（网页端免费用户为 5MB、会员为 300MB）。
- **异常与取消退费**：异步任务采用积分预冻结机制；任务异常（`ERROR`）或调用 `/stop` 停止后，未消耗的预冻结积分自动退回账户。

## 语言代码

代码按字符串透传，默认支持 12 种常用语言，服务端扩展语言目录启用后最高支持 **152 种文档语言**（完整目录以 [开放 API 文档](https://openapi.suppr.wilddata.cn/introduction.html) 与服务端配置为准）。

- `auto` 仅可作为 `from_lang`；`to_lang` 必须显式指定。
- 多文字变体语言必须保留完整后缀，不可截断：例如塞尔维亚语 `sr-latn`（拉丁字母）/ `sr-cyrl`（西里尔字母），土库曼语 `tk-latn` / `tk-cyrl`，藏语 `bo`。
- 兼容历史 `zh` 代码，新请求建议显式传 `zh-cn` 或 `zh-tw`。

| 常用代码 | 语言 | 常用代码 | 语言 |
| --- | --- | --- | --- |
| `auto` | 自动检测（仅 `from_lang`） | `fr` | 法语 |
| `zh-cn` | 简体中文 | `de` | 德语 |
| `zh-tw` | 繁体中文 | `es` | 西班牙语 |
| `en` | 英语 | `pt` | 葡萄牙语 |
| `ja` | 日语 | `ru` | 俄语 |
| `ko` | 韩语 | `it` / `pl` | 意大利语 / 波兰语 |

## 任务状态与标准工作流

| 状态 | 含义与 Agent 处理方式 |
| --- | --- |
| `INIT` | 已创建，等待队列调度；继续轮询 |
| `PROGRESS` | 翻译进行中（`progress` 为 `0`–`1` 浮点数）；建议每 5–10 秒轮询一次 |
| `DONE` | 翻译完成；读取 `target_file_url` 下载译文或交给用户 |
| `STOPPING` / `STOPPED` | 正在停止或已停止；停止轮询并告知退费状态 |
| `ERROR` | 任务失败；停止轮询并向用户报告 `error_msg` |

### 标准执行示例

```bash
# 1. 上传本地 PDF 并开启数学公式优化与全文专名统一
curl -sS -X POST https://api.suppr.wilddata.cn/v1/translations \
  -H "Authorization: Bearer $SUPPR_API_KEY" \
  -F "file=@./paper.pdf" \
  -F "from_lang=en" \
  -F "to_lang=zh-cn" \
  -F "optimize_math_formula=true" \
  -F "keep_entity_consistency=true"

# 2. 轮询任务详情（将 TASK_ID 替换为上一步返回的 data.task_id）
curl -sS https://api.suppr.wilddata.cn/v1/translations/TASK_ID \
  -H "Authorization: Bearer $SUPPR_API_KEY"
```

### 响应示例

```json
{
  "code": 0,
  "data": {
    "task_id": "02a6c6d1-3f70-4a5a-80bc-971d53a37bb1",
    "status": "DONE",
    "progress": 1,
    "consumed_point": 453,
    "source_file_name": "paper.pdf",
    "source_file_url": "https://example.com/source.pdf",
    "target_file_url": "https://example.com/target.pdf",
    "source_lang": "en",
    "target_lang": "zh-cn",
    "error_msg": null,
    "optimize_math_formula": true,
    "keep_entity_consistency": true
  },
  "msg": ""
}
```
