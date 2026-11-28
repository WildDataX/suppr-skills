---
name: suppr-translate
description: 超能文献（Suppr）保版式文档翻译技能。当用户需要翻译整份文档文件或公开文档 URL（PDF 含无文字层扫描件自动 OCR、DOCX、XLSX、PPTX、TXT、HTML）、开启 PDF 数学公式优化或全文专名一致性、查询翻译进度或停止任务退费时激活；不要用于单句短文本翻译。
license: MIT
---

# 超能文献（Suppr）保版式文档翻译

整份上传文档并异步返回原格式译文下载链接（PDF 进去 PDF 出来，双栏排版、三线表、图片与公式原位保留），**无需把整份长文档读进对话上下文**。

## 密钥读取与计费纪律

优先读取环境变量 `SUPPR_API_KEY`，未设置时读取 `${XDG_CONFIG_HOME:-$HOME/.config}/suppr/.env`（与 `suppr-mcp` 共用）：

```bash
dir="${XDG_CONFIG_HOME:-$HOME/.config}/suppr"
mkdir -p "$dir" && (umask 077 && echo 'SUPPR_API_KEY=sk-your_key' > "$dir/.env")
```

- 密钥获取地址：<https://suppr.wilddata.cn/api-keys>（严禁猜测密钥或将真实密钥明文打印到公开日志）。
- **计费说明**：
  - 常规有文字层文档：基础翻译每 `100` 源文 token 计 `2` 积分（向上取整，最低 `1` 积分）。
  - 无文字层扫描版 PDF：自动 OCR 识别翻译，基础 **30 积分/页**。
  - `optimize_math_formula=true`（可选，默认 `false`）：仅对有文字层的 PDF 按页加收 **10 积分/页**（无页数限制；扫描版 PDF 自动忽略且不收费；用户未要求公式优化时不要默认开启）。
  - `keep_entity_consistency=true`（可选，默认 `false`）：统一全文专有名词与术语译法，常规文档每 `150` 源文 token 加收 `1` 积分，扫描版 PDF 加收 **10 积分/页**。
  - **预检与退费保护**：不含可翻译文字的文件在扣费前直接拒绝（业务码 `9331`）；任务失败（`ERROR`）或调用 `/stop` 停止后，预扣积分自动原路退回。

## API 端点与命令范式

```bash
key="${SUPPR_API_KEY:-}"
if [ -z "$key" ] && [ -f "${XDG_CONFIG_HOME:-$HOME/.config}/suppr/.env" ]; then
  key=$(grep -E '^(export[[:space:]]+)?SUPPR_API_KEY=' "${XDG_CONFIG_HOME:-$HOME/.config}/suppr/.env" | tail -n 1 | cut -d= -f2- | sed -e 's/^[[:space:]"'\'']*//' -e 's/[[:space:]"'\'']*$//')
fi

# 1a. 上传本地文件创建翻译任务（multipart/form-data，单文件最高 300MB）
curl -sS -X POST https://api.suppr.wilddata.cn/v1/translations \
  -H "Authorization: Bearer $key" \
  -F "file=@./paper.pdf" \
  -F "from_lang=auto" \
  -F "to_lang=zh-cn" \
  -F "optimize_math_formula=true" \
  -F "keep_entity_consistency=true"

# 1b. 或传入公开文档 URL 创建任务（application/json）
curl -sS -X POST https://api.suppr.wilddata.cn/v1/translations \
  -H "Authorization: Bearer $key" \
  -H "Content-Type: application/json" \
  -d '{
    "file_url": "https://example.com/paper.pdf",
    "file_name": "paper.pdf",
    "from_lang": "en",
    "to_lang": "zh-cn",
    "optimize_math_formula": true,
    "keep_entity_consistency": true
  }'

# 2. 轮询任务进度（建议每 5–10 秒一次，直至 status 为 DONE / ERROR / STOPPED）
curl -sS "https://api.suppr.wilddata.cn/v1/translations/TASK_ID" \
  -H "Authorization: Bearer $key"

# 3. 停止任务并退回预扣积分
curl -sS -X POST "https://api.suppr.wilddata.cn/v1/translations/TASK_ID/stop?reason=user_cancelled" \
  -H "Authorization: Bearer $key"
```

## 结果处理与语言代码

- 当 `data.status === "DONE"` 时，告知用户消耗积分 `consumed_point` 与译文链接 `target_file_url`（若用户要求保存到本地，用 `curl -fsSL "$target_file_url" -o <输出路径>` 下载到原文件旁，避免覆盖原文件；**除非用户明确要求，不要把译后整份文档读回上下文做摘要**）。
- **语言代码（最高 152 种）**：`from_lang` 可传 `auto` 自动识别；`to_lang` 必填（如 `zh-cn`、`zh-tw`、`en`、`ja`、`ko`、`fr`、`de`、`es`、`ru`、`pt`、`it`、`ar`；多书写体系语言保留完整后缀如 `sr-latn` / `sr-cyrl`）。完整语种表见 <https://suppr.wilddata.cn/developers#languages>。
