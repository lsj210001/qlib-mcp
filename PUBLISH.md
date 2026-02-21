# 发布清单 - qlib-mcp

## 发布渠道总览

| 平台 | 状态 | URL（发布后填入） |
|------|------|----------------|
| GitHub | 待发布 | https://github.com/lsj210001/qlib-mcp |
| mcp.so | 待提交 | - |
| Smithery | 待提交 | - |

---

## 1. GitHub 发布

### 步骤
```bash
# 初始化 git 仓库
cd ~/workspace/business/qlib-mcp
git init
git add .
git commit -m "feat: initial release - Microsoft Qlib MCP Server v0.1.0"

# 在 GitHub 新建仓库：qlib-mcp
# 推送
git remote add origin https://github.com/lsj210001/qlib-mcp.git
git branch -M main
git push -u origin main
```

### 仓库描述（复制到 GitHub About 栏）
```
Microsoft Qlib MCP Server - 让 AI Agent 直接调用 Qlib 做量化研究。支持数据查询、因子分析、策略回测。
```

### Topics（GitHub 标签）
```
mcp, qlib, quantitative-finance, model-context-protocol, ai-agent, python, backtest, factor-analysis, a-shares, stock-market
```

---

## 2. mcp.so 提交

入口：https://mcp.so/submit

填写内容：
- **Type**: Server
- **Name**: qlib-mcp
- **URL**: https://github.com/lsj210001/qlib-mcp

**Server Config**（填入此 JSON）：
```json
{
  "mcpServers": {
    "qlib": {
      "command": "python",
      "args": ["/path/to/qlib-mcp/server.py"]
    }
  }
}
```

---

## 3. Smithery 提交

入口：https://smithery.ai/new

- 连接 GitHub 仓库，Smithery 会自动读取 `smithery.yaml`
- 无需额外配置

---

## 4. 发布物料（用于推广）

### 一句话介绍（中文）
> 全网首个 Microsoft Qlib MCP Server——让 Claude、Cursor 等 AI 直接调用 Qlib 做 A 股量化研究，支持数据查询、IC 因子分析和策略回测，7 个工具开箱即用。

### 一句话介绍（英文）
> The first MCP server for Microsoft Qlib - enables AI agents (Claude, Cursor) to query A-share data, run factor analysis (IC), and backtest quantitative strategies directly.

### 核心卖点
1. 全网首个 Qlib MCP Server
2. 7 个工具：数据 / 因子 / 回测 / 成分股
3. 支持 Qlib 表达式（MACD、布林带、价量相关…）
4. 内置 Alpha158 因子集说明
5. 661ms 冷启动，响应快

---

*发布完成后，将 GitHub URL 填写到上方表格中。*
