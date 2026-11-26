# 超能文献（Suppr）Agent Skills 使用指南

超能文献 Skills（`suppr-skills`）基于开放的 `SKILL.md` 规范构建，让你可以在 **Claude Code、Codex、Cursor、Antigravity** 等主流 AI 编程与科研 Agent 中直接调用 [超能文献（Suppr）](https://suppr.wilddata.cn) 的 **保版式文档翻译** 与 **PubMed 学术文献语义检索** API。

> 如果你的客户端优先使用 MCP 协议（如 Claude Desktop、Cherry Studio、Windsurf），也可以直接使用官方 MCP 服务 [`suppr-mcp`](https://github.com/WildDataX/suppr-mcp)（`npx -y suppr-mcp`）。

---

## 安装方式

### 方式一：Claude Code 插件市场安装

在 Claude Code 中依次执行：

```bash
# 添加插件源
/plugin marketplace add WildDataX/suppr-skills

# 安装插件
/plugin install suppr-skills@WildDataX-suppr-skills
```

### 方式二：通用 Agent Skills 目录安装（Codex / Cursor / Antigravity 等）

将本仓库中的 `skills/suppr-translate` 与 `skills/suppr-search-articles` 复制或软链接到对应 Agent 的技能目录即可自动发现：

```bash
git clone https://github.com/WildDataX/suppr-skills.git
mkdir -p ~/.agents/skills
cp -R suppr-skills/skills/suppr-translate suppr-skills/skills/suppr-search-articles ~/.agents/skills/
```

（也可按客户端习惯放入项目级 `.claude/skills/`、`.agents/skills/` 或用户级 `~/.claude/skills/`、`~/.codex/skills/`、`~/.gemini/antigravity/skills/`。）

---

## 前置准备：配置 API Key

1. 前往 [超能文献 API 密钥管理页](https://suppr.wilddata.cn/api-keys) 注册并创建 API Key。
2. 在运行环境中设置环境变量：

```bash
export SUPPR_API_KEY="your_api_key_here"
```

---

## 技能一览

| 技能名称 | 触发命令 | 核心能力 |
| --- | --- | --- |
| `suppr-translate` | `/suppr-translate` | 多格式保版式文档翻译（PDF 含扫描件 OCR、DOCX、XLSX、PPTX、TXT、HTML），支持数学公式优化、全文专名一致性、进度轮询与取消退费 |
| `suppr-search-articles` | `/suppr-search-articles` | 基于 PubMed 的中英文自然语言学术文献语义检索，返回 DOI、PMID、摘要、影响因子、被引次数等真实溯源元数据 |

---

## 1. 文档翻译（`suppr-translate`）

### 支持格式与文件上限

- **支持格式**：PDF（`.pdf`，含无文字层扫描版 PDF 自动 OCR 识别翻译）、Word（`.docx`）、Excel（`.xlsx`）、PowerPoint（`.pptx`）、纯文本（`.txt`）、网页（`.html`）。
- **单文件上限**：开放 API 与会员用户最高支持 **300MB**（网页端免费用户上限为 5MB）。
- **特色开关**：
  - `optimize_math_formula`：针对有文字层的学术 PDF 优化数学与化学公式排版（无页数上限；扫描版 PDF 自动忽略且不收费）。
  - `keep_entity_consistency`：尽量统一全文专业术语与专有名词译法。
  - **预检与退费保护**：不含可翻译文字的文件在扣费前直接拒绝（业务码 `9331`）；中途调用 `stop` 停止或任务异常时预扣积分自动退回。
- **支持语种**：默认覆盖中、英、日、韩、法、德、西、俄、葡、意、波兰语等常用语种，服务端扩展目录启用后支持最高 **152 种文档语言**（`auto` 自动检测源语言）。

### 对话示例

```text
请帮我把 ./paper.pdf 翻译成简体中文，开启数学公式优化和全文专名一致性
```

```text
查一下翻译任务 02a6c6d1-3f70-4a5a-80bc-971d53a37bb1 的进度，完成后把下载链接给我
```

```text
停止翻译任务 02a6c6d1-3f70-4a5a-80bc-971d53a37bb1
```

---

## 2. 学术文献检索（`suppr-search-articles`）

### 核心特点

- 支持直接用**中文或英文自然语言**描述临床问题或跨学科研究方向，无需手写布尔表达式。
- 单次请求最多返回 `100` 篇文献（`topk` 默认 `20`），支持 `auto_select` 智能筛选高相关文献。
- 支持 `search_mode` 切换 `"basic"`（标准语义检索，默认）与 `"deep"`（多轮深度检索，适合复杂临床机制与综述课题）。
- 按需指定 `return_doc_keys` 获取 `title`、`abstract`、`doi`、`pmid`、`pmcid`、`publication`、`pub_year`、`impact_factor`、`cited_by_num`、`authors`、`link` 等结构化字段。

### 对话示例

```text
帮我检索近三年 GLP-1 受体激动剂在心衰患者中的临床试验论文，返回标题、DOI、PMID、期刊、年份和影响因子
```

---

## 相关链接

- [超能文献官网](https://suppr.wilddata.cn)
- [开发者与 API 文档中心](https://suppr.wilddata.cn/developers)
- [官方 MCP 服务（suppr-mcp）](https://github.com/WildDataX/suppr-mcp)
- [官方 Zotero 插件（suppr-zotero-plugin）](https://github.com/WildDataX/suppr-zotero-plugin)
- 技术支持：`IT@wilddata.cn`
