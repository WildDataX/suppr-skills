# suppr-skills

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](License)
[![Agent Skills](https://img.shields.io/badge/Agent_Skills-open_standard-6E56CF.svg)](https://agentskills.io)

**简体中文** · [English](readme/README.en.md)

[官网](https://suppr.wilddata.cn) · [定价](https://suppr.wilddata.cn/pricing/api-credits) · [接口文档](https://suppr.wilddata.cn/developers) · [API 密钥](https://suppr.wilddata.cn/api-keys)

> **关键词：** 中文搜 PubMed、学术文献检索、文献语义搜索、真实参考文献核验、PMID、DOI、影响因子、SCI 论文翻译、PDF 翻译保留排版、扫描版 PDF 翻译、数学公式翻译、Word 翻译、PPT 翻译、Excel 翻译、agent skill、claude code skill、codex skill、cursor skill

**自然语言搜真实 PubMed，整份翻译文档版式不变。** 这是 [超能文献（Suppr）](https://suppr.wilddata.cn) 的 [Agent Skills](https://agentskills.io) 技能包：无需安装任何第三方依赖，按需激活即可在编码与科研 Agent 中用中英文自然语言检索真实可溯源的 PubMed 文献（返回标题、摘要、PMID、DOI、期刊与影响因子），并整份翻译 PDF（含无文字层扫描件自动 OCR）、DOCX、PPTX、XLSX、HTML、TXT，双栏版式、表格、图片与数学公式均保留在原位。可用于 Claude Code、Codex、Cursor、Antigravity、CodeBuddy / WorkBuddy 等所有支持 `SKILL.md` 规范的客户端。

## 试试这样说

- “帮我检索近三年 GLP-1 受体激动剂治疗射血分数保留型心衰（HFpEF）的临床试验，返回标题、PMID、DOI、期刊、年份和影响因子。”
- “用深度模式（`deep`）全面检索二甲双胍调控肠道菌群 *Akkermansia muciniphila* 的分子机制文献，挑出最相关的 15 篇。”
- “核实我综述草稿里的这几条参考文献在 PubMed 上是否真实存在，补齐准确的 PMID 和 DOI。”
- “把 `~/Documents/nejm-paper.pdf` 翻译成简体中文，开启数学公式优化和全文专名一致性，翻完存到原文件旁边。”
- “把这份扫描版老文献 `./archive-1998.pdf` 翻译成中文。”
- “查一下翻译任务 `02a6c6d1-...` 的进度；如果还没跑完先帮我停止退费。”

## 核心特点

- **PubMed 语义与多视角深度检索（`suppr-search-articles`）**
  - **标准模式（`basic`，默认）**：快速自然语言语义检索 + AI 优选，消耗 `5 + 0.25 × topk` 积分（向上取整；`auto_select: false` 仅收 `5` 积分）。
  - **深度模式（`deep`）**：自动拆解多视角子查询并行召回与重排，适合复杂机制与综述选题，消耗 `15 + 0.5 × topk` 积分（向上取整，固定启用 AI 优选）。
  - **统一 `topk` 口径**：`topk`（`1`–`100`，默认 `20`）为候选检索条数上限，经 AI 优选后返回不超过 `topk` 条真实文献。
- **保版式文档翻译（`suppr-translate`，最高 300MB）**
  - **原格式输出**：PDF、DOCX、PPTX、XLSX、HTML、TXT 译完仍是原格式，不把整份长文档塞进对话上下文。
  - **扫描件自动 OCR 与空文件预检**：无文字层扫描版 PDF 自动识别后翻译（`30` 积分/页）；无可翻译文字的文件在扣费前直接拦截（业务码 `9331`）。
  - **公式优化与专名统一**：支持有文字层 PDF 的 `optimize_math_formula`（`+10` 积分/页，无页数上限）与全文术语统一的 `keep_entity_consistency`；支持 `auto` 源语言识别与最高 **152 种语言**互译。
  - **取消与异常自动退费**：任务异常或中途调用 `/stop` 停止，预冻结积分自动退回。

## 获取密钥

前往 <https://suppr.wilddata.cn/api-keys> 注册并创建 API 密钥（以 `sk-` 开头）。

将密钥保存到 `~/.config/suppr/.env`，一次配置即可在 Claude Code、Codex、Cursor、Antigravity、WorkBuddy 等所有会话中永久生效，升级或重装技能也不会丢失（[suppr-mcp](https://github.com/WildDataX/suppr-mcp) 读取同一文件）：

```bash
# 将 sk-your_key 替换为你的真实密钥
mkdir -p ~/.config/suppr && (umask 077 && echo 'SUPPR_API_KEY=sk-your_key' > ~/.config/suppr/.env)
```

优先读取当前环境的 `SUPPR_API_KEY`，未设置时再读取 `~/.config/suppr/.env`——若单个项目需要切换其他密钥，只需在该项目环境导出 `SUPPR_API_KEY` 即可。

## 安装

零第三方依赖，仅使用系统自带的 `curl`。最省事的方式——把这句话直接发给你的 Agent：

> 请按 https://suppr.wilddata.cn/install/skill-install.md 的说明，安装超能文献（Suppr）Skill。

<details open>
<summary><b>Claude Code</b>（插件市场）</summary>

```text
/plugin marketplace add WildDataX/suppr-skills
/plugin install suppr-skills@suppr-skills
```
</details>

<details>
<summary><b>Claude Code</b>（手动克隆）</summary>

```bash
git clone https://github.com/WildDataX/suppr-skills.git /tmp/suppr-skills
mkdir -p ~/.claude/skills
cp -R /tmp/suppr-skills/skills/suppr-search-articles /tmp/suppr-skills/skills/suppr-translate ~/.claude/skills/
rm -rf /tmp/suppr-skills
```

仅在单个项目内启用时，复制到项目根目录的 `.claude/skills/` 即可。
</details>

<details>
<summary><b>OpenAI Codex</b></summary>

```bash
git clone https://github.com/WildDataX/suppr-skills.git /tmp/suppr-skills
mkdir -p ~/.agents/skills
cp -R /tmp/suppr-skills/skills/suppr-search-articles /tmp/suppr-skills/skills/suppr-translate ~/.agents/skills/
rm -rf /tmp/suppr-skills
```
</details>

<details>
<summary><b>CodeBuddy / WorkBuddy</b></summary>

```bash
git clone https://github.com/WildDataX/suppr-skills.git /tmp/suppr-skills
mkdir -p ~/.codebuddy/skills
cp -R /tmp/suppr-skills/skills/suppr-search-articles /tmp/suppr-skills/skills/suppr-translate ~/.codebuddy/skills/
rm -rf /tmp/suppr-skills
```
</details>

<details>
<summary><b>Antigravity、Cursor、Gemini CLI、OpenCode 等支持 SKILL.md 的客户端</b></summary>

本仓库遵循开放 [Agent Skills](https://agentskills.io) 规范，只需将 `skills/suppr-search-articles` 与 `skills/suppr-translate` 两个目录放入对应客户端扫描的技能目录（如 `~/.gemini/antigravity/skills/`、`~/.cursor/skills/` 或项目级 `.agents/skills/`）即可自动加载。
</details>

更倾向使用 MCP 协议（如 Claude Desktop、Windsurf、Cherry Studio）？[suppr-mcp](https://github.com/WildDataX/suppr-mcp) 以标准 MCP 工具形式提供完全相同的能力。

## 技能一览

| 技能目录 | 触发命令 | 作用 |
| --- | --- | --- |
| [`skills/suppr-search-articles`](skills/suppr-search-articles/SKILL.md) | `/suppr-search-articles` | 中英文自然语言检索 PubMed 学术文献（支持 `basic` / `deep` 模式），返回 PMID、DOI、摘要、期刊与影响因子等真实溯源元数据。 |
| [`skills/suppr-translate`](skills/suppr-translate/SKILL.md) | `/suppr-translate` | 多格式保版式文档翻译（PDF 含扫描件 OCR、DOCX、XLSX、PPTX、TXT、HTML），支持数学公式优化、全文专名一致性、进度轮询与停止退费。 |

## 链接

- [超能文献官网](https://suppr.wilddata.cn) · [API 积分定价](https://suppr.wilddata.cn/pricing/api-credits) · [接口文档](https://suppr.wilddata.cn/developers)
- 面向 Agent 的机器可读文档：[llms.txt](https://suppr.wilddata.cn/llms.txt) · [docs.md](https://suppr.wilddata.cn/developers/docs.md) · [OpenAPI 3.0](https://api.suppr.wilddata.cn/v1/openapi.json)
- 配套生态：[suppr-mcp](https://github.com/WildDataX/suppr-mcp)（MCP 服务） · [suppr-zotero-plugin](https://github.com/WildDataX/suppr-zotero-plugin)（Zotero 插件）
- 技术支持与合作：`IT@wilddata.cn`

## 许可证

[MIT](License) © WildData
