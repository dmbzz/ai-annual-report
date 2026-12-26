# 年度AI使用报告 (`ai-annual-report`)

一个 **100% 本地离线、零外部依赖** 的跨平台 AI 编程助手年度/月度算力报告生成 Skill。

自动扫描你本机的 **Antigravity**、**Codex**、**WorkBuddy** 和 **Claude Code** 日志，生成单文件交互式 HTML 年度报告——支持默认翻页模式、完整长卷总览、最耗算力项目深度拆解，以及仅在分享弹窗内开启的隐私脱敏长图 PNG 导出。

## 一键安装（各大生态）

### 1. `skills.sh`（通用 CLI，推荐）
```bash
npx skills add dmbzz/ai-annual-report
```

### 2. Claude Code 插件市场
```text
/plugin marketplace add dmbzz/ai-annual-report
/plugin install ai-annual-report@dmbzz-ai-annual-report
```

### 3. WorkBuddy 客户端
前往 [GitHub Releases](https://github.com/dmbzz/ai-annual-report/releases/latest) 下载 `ai-annual-report-v1.0.2-workbuddy.zip`，然后在 WorkBuddy 客户端进入 **设置 / 技能管理 → 上传技能** 导入即可。

### 4. Antigravity / Codex 手动安装
```bash
git clone https://github.com/dmbzz/ai-annual-report.git
# Antigravity
cp -r ai-annual-report/skills/ai-annual-report ~/.gemini/config/skills/
# Codex
cp -r ai-annual-report/skills/ai-annual-report ~/.codex/skills/
```
安装完成后，直接对 AI 说 **「帮我生成我的 2026 AI 年度报告」** 即可自动触发。

### 5. ClawHub（OpenClaw）
```bash
openclaw skills install ai-annual-report
```
*(若尚未在 ClawHub 索引，也可直接通过仓库目录发布或使用上方 `npx skills add` 安装。)*

---

## 核心特性

- **多平台自动汇聚**：支持 Antigravity、Codex（含 `.jsonl.zst` 原生解压）、WorkBuddy（含 `workbuddy.db` 元数据与定时任务归并）、Claude Code，可在报告顶部一键切换「全平台 / 单平台」视角。
- **13 幕交互叙事**：
  1. 纯主题封面（零数据）
  2. 全年总吞吐与跨平台分布（总吞吐 / 净消耗双口径）
  3. 全年标准 API 花费（人民币 `¥`）与内嵌单价实时计算器（内置 15+ 厂商 76 条官方定价规则，含 OpenAI、Anthropic、Google、DeepSeek、通义千问 Qwen、MiniMax、豆包、Kimi、智谱 GLM、混元、文心、MiMo、Grok、Mistral、Llama 等）
  4. 最烧钱模型占比（人民币 `¥` 环形图 + 花费/用量反差提示）
  5. 最扛量模型占比（Token 环形图 + 反差提示 + Prompt 缓存账本）
  6. 最花钱 Top 5 项目及内部花销详情（支持按花费 / 按吞吐 / 按领域，可展开 Top 10）
  7. **最耗算力项目深度拆解**（消耗板块、主线程 vs 子 Agent 分工、高频工具动作、攻坚峰值 5 天）
  8. 月度趋势、巅峰日与活跃热力图
  9. 1 分钟 / 5 分钟瞬时吞吐峰值
  10. 24 小时生物钟与按星期分布
  11. 工具调用与并行协作里程碑
  12. 领域六维雷达与月度迁徙轴
  13. 年度身份卡与小红书分享长图入口（离线导出 `1200×3260` 高清长卷 PNG）
- **克制低疲劳视觉 (`P2-Editorial`)**：黑曜石板岩底色 `#13191b` + 陶土橙 `#d77f70` & 拉丝黄铜 `#bb9558` 点缀，无霓虹光晕与星空粒子，每页聚焦一个核心视觉点。
- **隐私脱敏仅在分享弹窗出现**：正常阅读界面不摆放任何脱敏/模糊开关；点击「查看我的分享图 / 晒出我的年度账单」后，可在弹窗内勾选隐私脱敏（默认开启）、强力模糊项目名、隐藏精确日期，并离线导出 `1200×3260` 长卷 PNG 与同步脱敏的小红书配文。
- **100% 离线 & 零依赖**：仅使用 Node.js 内置模块（推荐 Node.js 22.15+ / 26+ 以支持 `.zst` 与 `node:sqlite`），生成的 HTML 不包含任何外部 CDN、字体或脚本请求。

## 目录结构

```text
.
├── .claude-plugin/
│   ├── marketplace.json            # Claude Code 插件市场目录
│   └── plugin.json                 # Claude Code 插件清单
├── assets/
│   └── logo.svg                    # 插件图标 (P2-Editorial)
├── plugin.json                     # Antigravity 插件清单
├── examples/
│   └── project_map.example.json    # 可选：跨会话/跨平台项目合并映射示例
└── skills/
    └── ai-annual-report/
        ├── SKILL.md                # Skill 规范与内容契约 (v1.0.2)
        ├── resources/
        │   ├── template.html       # P2-Editorial 单文件离线 HTML 模板（13 幕）
        │   └── billing-template.html # 独立人民币实时单价计算器模板
        └── scripts/
            ├── collect.mjs         # 多平台数据采集与汇总 CLI
            ├── render.mjs          # 数据 + 洞察文案 -> 单文件 HTML 渲染器
            ├── render-billing.mjs  # 独立标准 API 账单计算器渲染器
            ├── serve-billing.mjs   # 可选本地实时刷新计费服务
            ├── model-pricing.mjs   # 15+ 厂商通用官方定价库（76 条规则）
            ├── sanitizer.mjs       # 通用路径/标题脱敏、工具归类与价格估算
            └── adapters/
                ├── antigravity.mjs
                ├── codex.mjs
                ├── workbuddy.mjs
                └── claude-code.mjs
```

## 命令行直接使用

```bash
# 1. 采集本机全平台 2026 年日志
node skills/ai-annual-report/scripts/collect.mjs --year 2026 --out ./output/report_data.json

# （可选）通过本地 project_map.json 合并同一项目的多个会话/平台
node skills/ai-annual-report/scripts/collect.mjs \
  --year 2026 \
  --project-map ./examples/project_map.example.json \
  --out ./output/report_data.json

# 2. 渲染 100% 离线单文件交互式 HTML 报告
node skills/ai-annual-report/scripts/render.mjs \
  --data ./output/report_data.json \
  --out ./output/ai-annual-report-2026.html

# 3. （可选）生成独立人民币标准 API 单价计算器
node skills/ai-annual-report/scripts/render-billing.mjs \
  --data ./output/report_data.json \
  --out ./output/ai-cost-calculator-2026.html
```

也可以传入 `--insights ./output/insights.json` 覆盖年度身份、各板块总结与零套话脱敏替换文案。

## 隐私说明

- 所有日志解析、统计计算、脱敏替换与 PNG 导出均在你的本地计算机上完成，**不会上传任何数据**。
- 本仓库默认通过 `.gitignore` 忽略 `output/` 与 `*.local.json`，避免误提交个人报告与会话数据。

## License

[MIT](./LICENSE)
