# jianfang-wang-perspective

![Visitors](https://visitor-badge.laobi.icu/badge?page_id=EchoJonhson.WJF_skills)

王建方（Jianfang Wang）教授思维框架 Skill。纯 Markdown + JSON，无脚本、无依赖。

安装后在对话中说「用王建方老师的视角」「王建方会怎么看」「按AMSC5738王老师思路」即可触发。

---

## Claude Code

```bash
# macOS / Linux
git clone https://github.com/EchoJonhson/WJF_skills.git ~/.claude/skills/jianfang-wang-perspective
```

```powershell
# Windows PowerShell
git clone https://github.com/EchoJonhson/WJF_skills.git "$HOME\.claude\skills\jianfang-wang-perspective"
```

仅对某个项目生效：clone 到项目根目录的 `.claude/skills/jianfang-wang-perspective/`。重启 `claude` 后自动加载，也可输入 `/jianfang-wang-perspective` 手动调用。

---

## Gemini

### Gemini CLI

```bash
# macOS / Linux
git clone https://github.com/EchoJonhson/WJF_skills.git ~/.gemini/skills/jianfang-wang-perspective
```

```powershell
# Windows PowerShell
git clone https://github.com/EchoJonhson/WJF_skills.git "$HOME\.gemini\skills\jianfang-wang-perspective"
```

或直接：`gemini skills install https://github.com/EchoJonhson/WJF_skills`

在会话中运行 `/skills reload`，再用 `/skills list` 确认已加载。首次触发时 CLI 会请求授权，同意即可。

### Antigravity

```powershell
git clone https://github.com/EchoJonhson/WJF_skills.git "$HOME\.gemini\config\skills\jianfang-wang-perspective"
```

---

## Codex

```bash
# macOS / Linux
git clone https://github.com/EchoJonhson/WJF_skills.git ~/.agents/skills/jianfang-wang-perspective
```

```powershell
# Windows PowerShell
git clone https://github.com/EchoJonhson/WJF_skills.git "$HOME\.agents\skills\jianfang-wang-perspective"
```

仅对某个项目生效：clone 到仓库内的 `.agents/skills/jianfang-wang-perspective/`。重启 `codex` 后自动加载，也可输入 `$jianfang-wang-perspective` 或 `/skills` 显式调用。

---

## DeepSeek

DeepSeek 本身不加载 Skill，通过它的 Anthropic 兼容接口驱动 Claude Code 使用：

1. 按上面 **Claude Code** 一节把本仓库 clone 到 `~/.claude/skills/jianfang-wang-perspective`。
2. 编辑 `~/.claude/settings.json`（Windows：`%USERPROFILE%\.claude\settings.json`）：

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://api.deepseek.com/anthropic",
    "ANTHROPIC_AUTH_TOKEN": "<你的 DeepSeek API Key>",
    "ANTHROPIC_MODEL": "<DeepSeek 模型名>",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "<DeepSeek 轻量模型名>",
    "CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC": "1"
  }
}
```

模型名以 DeepSeek 官方文档（https://api-docs.deepseek.com/）当前列出的为准；不要同时设置 `ANTHROPIC_API_KEY`。

3. 运行 `claude`，即由 DeepSeek 模型调用本 Skill。

---

## 更新

在安装目录内执行 `git pull`。

---

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=EchoJonhson/WJF_skills&type=Date)](https://star-history.com/#EchoJonhson/WJF_skills&Date)
