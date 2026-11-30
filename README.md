# feishu-life-report

从飞书知识库的电子表格读取生活流水账 → 用 DeepSeek API 生成「微信读书年度报告」风格的周报/月报 → 部署到 GitHub Pages → 飞书群机器人发链接。

```
feishu-life-report/
├── scripts/
│   ├── fetch_sheet.py       # 飞书 wiki/sheet→token + 读数据 + 跨多表聚合
│   ├── sheet_store.py       # 数据源清单(sheets.json)的存取 + 链接解析
│   ├── manage_sheets.py     # 本地网页：粘贴链接增/删/验证飞书表格
│   ├── generate_report.py   # 调 AI API 生成结构化内容并渲染 HTML
│   └── send_feishu.py       # 群机器人 Webhook 发消息卡片
├── sheets.json              # 所有飞书表格数据源清单（被聚合读取，需入库）
├── reports/
│   ├── weekly/YYYY-MM-DD.html
│   ├── monthly/YYYY-MM.html
│   └── manifest.json        # 报告索引，index.html 据此自动列出
├── index.html               # 导航首页（读 manifest.json）
├── .github/workflows/weekly_report.yml
├── requirements.txt
└── .env.example
```

## 一、准备

### 1. 飞书自建应用
开放平台 https://open.feishu.cn 创建「企业自建应用」，拿到 **App ID / App Secret**，并：
- 开通权限：`wiki:wiki:readonly`（读知识库节点）、`sheets:spreadsheet:readonly`（读电子表格）。
- 把应用加为知识库的协作者（否则读不到内嵌表格）。

### 2. 群自定义机器人
目标飞书群 → 设置 → 群机器人 → 添加「自定义机器人」，拿到 **Webhook URL**。
若开启「签名校验」，把密钥填到 `FEISHU_WEBHOOK_SECRET`。

### 3. 配置环境变量
```bash
cp .env.example .env   # 然后填入各项值
```

DeepSeek 相关配置：

```bash
AI_PROVIDER=deepseek
DEEPSEEK_API_KEY=你的 DeepSeek API Key
DEEPSEEK_BASE_URL=https://api.deepseek.com
DEEPSEEK_MODEL=deepseek-v4-pro
DEEPSEEK_THINKING=disabled
```

### 4. 多个飞书表格（每月新建表也能用）

早期所有数据在一个知识库表里（多个周 Tab）。现在每月不定期新建独立飞书表格时，
不用改任何环境变量——所有表格统一登记在 **`sheets.json`** 里，报告脚本会**聚合读取全部表格**。

最省心的方式是开本地网页管理：

```bash
python scripts/manage_sheets.py        # 打开 http://127.0.0.1:8765，自动唤起浏览器
```

- 粘贴新表格链接（支持 `/wiki/…` 知识库节点 和 `/sheets/…` 独立电子表格）→「添加」。
- 列表里可「验证」（连飞书确认链接可用、显示 Tab 数）、可「删除」。
- 首次打开会把旧的 `FEISHU_WIKI_URL` 自动收进 `sheets.json`，所以历史数据不丢。
- 改完记得 `git add sheets.json && git commit && git push`，CI 才会用上新表。

> 同名 Tab（多个表里都有 `5.18-5.22`）聚合时只取第一次出现的，自动去重。
> 不开网页也行：直接编辑 `sheets.json`，或 `FEISHU_WIKI_URL` 单表模式仍向后兼容。

## 二、本地测试（第 7 步）

```bash
# 0) 装依赖（建议虚拟环境）
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

# 1) 验证飞书连通 + 列出所有 Tab（确认 wiki→sheet 链路通）
python scripts/fetch_sheet.py --list

# 2) 只读数据、不调用模型（先确认解析对不对）
python scripts/fetch_sheet.py --week 5.18-5.22 > week.json
cat week.json

# 3) 用上一步的本地 JSON 生成 HTML（省钱，不重复连飞书）
python scripts/generate_report.py --type weekly --data-file week.json
open reports/weekly/*.html          # macOS 直接打开看效果

# 4) 一步到位：连飞书 + 调 DeepSeek 生成周报（自动选最近一周也可不带 --target）
python scripts/generate_report.py --type weekly --target 5.18-5.22

# 5) 生成月报（合并当月所有 Tab）
python scripts/generate_report.py --type monthly --target 2026-05

# 6) 本地预览导航页（manifest 用相对路径，需起静态服务器）
python -m http.server 8000   # 浏览器打开 http://localhost:8000/

# 7) 手动发一条飞书测试卡片
python scripts/send_feishu.py --url "https://example.com" --title "测试卡片"
```

## 三、部署到 GitHub Pages + 定时

1. 推到 GitHub 仓库（即 `GITHUB_REPO`，如 `username/feishu-weekly-report`）。
2. 仓库 **Settings → Pages**：Source 选 `Deploy from a branch`，分支选 `main`，目录 `/ (root)`。
   发布地址：`https://<username>.github.io/<repo>/`
3. 仓库 **Settings → Secrets and variables → Actions**：
   - **Secrets**：`FEISHU_APP_ID`、`FEISHU_APP_SECRET`、`DEEPSEEK_API_KEY`、`FEISHU_WEBHOOK_URL`、（可选）`FEISHU_WEBHOOK_SECRET`
   - **Variables**：`FEISHU_WIKI_URL`（知识库链接）、（可选）`FEISHU_BASE_URL`、（可选）`AI_PROVIDER=deepseek`
4. 触发方式：
   - 自动：每周五 18:00（北京）出周报；每月 1 号 09:00（北京）出**上月**月报。
   - 手动：Actions → 选 workflow → Run workflow，可填 `report_type` 和 `target`。
   - 跑完会自动 commit 报告 + 更新 `index.html` 列表 + 飞书群发链接。

> 部署细节、Secrets/Variables 清单、排错速查见 [DEPLOY.md](./DEPLOY.md)。

## 四、Sheet 结构约定

每个 Tab 是一周，命名如 `5.18-5.22`。列固定：

| 列 | A | B | C | D | E | F | G | H |
|---|---|---|---|---|---|---|---|---|
| 含义 | 日期 | 时段 | 图片(跳过) | 黄欣迪 | 图片(跳过) | 刘嘉晨 | 图片(跳过) | 王江楠(不纳入) |

第 1 行表头、第 2 行人名，第 3 行起为数据。A 列是合并单元格（一天多行），脚本会向下填充。
当前只读 **A/B/D/F**（H 列王江楠已停止纳入报告，表格里该列仍可保留）。
改人名或列位置：编辑 `scripts/fetch_sheet.py` 里的 `PERSON_COLUMNS`；若同时涉及评论归属，
还要同步 `scripts/fetch_comments.py` 里的 `COL_PERSON`。

## 五、周报与月报的差异

两者走**各自独立**的数据模型、风格指南和渲染器，定位不同，不是同一份报告的长短版：

| | 周报 | 月报 |
|---|---|---|
| 视角 | 这一周发生了什么（切片） | 这一个月怎么走过来的（弧线） |
| 专属板块 | 人格标签、行为分类条形图、评论区、最常时段 | 按天情绪曲线、坚持与消失 |
| 共有板块 | 关键词云、本期之最（维度由模型自拟）、名场面 3 条、叙事、收尾 | 同左 |
| 叙事结构 | 3 段：干了什么 → 情绪与想法 → 建议与回应 | 2-4 段：月初 → 中途位移 → 月末 |

防重复的核心约定：**数据板块只给数字，原文只在名场面出现，叙事只做串联与洞察**。
行为分类不再附原文片段，就是为了避免和名场面看两遍同样的内容。

改动入口：

- 文案风格 → `STYLE_GUIDE_WEEKLY` / `STYLE_GUIDE_MONTHLY`（通用底线在 `_COMMON_RULES`）
- 板块增减 → `PersonReport` / `MonthlyPersonReport` 模型 + 对应渲染函数
  （`_render_person_section` / `_render_monthly_section`）
- 配色 → `THEMES`

## 六、关于 DeepSeek 调用与成本

- 默认模型 `deepseek-v4-pro`，通过 OpenAI 兼容接口调用。
- 默认关闭 thinking（`DEEPSEEK_THINKING=disabled`），主要是为了让 JSON 结构化输出更稳定。
- 旧的 Claude 调用仍保留为可选回退：设置 `AI_PROVIDER=anthropic` 并提供 `ANTHROPIC_API_KEY` 即可。
