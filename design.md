# DeskShelf AI — 桌面级模块化书架智能规划与规则校验系统

## 1. 项目定位与技术栈
- 目标：面向宿舍/居家书桌的模块化收纳架参数化设计与规则校验 Web 工具（纯电脑端，无需后端和数据库）。
- 技术栈：纯前端单页应用（HTML + CSS + Vanilla JS 或 React + Vite），数据与留痕记录保存在浏览器 `localStorage`，通过 GitHub Pages / Vercel 发布在线地址。
- 交付范围（首版只做这些）：参数输入、3个一键预设、5条规则实时校验、2D 正立面 SVG 示意图、一键采纳建议、操作/校验留痕日志、导出 JSON/Markdown 报告。
- 首版不做：3D 渲染、用户登录注册、后端数据库、真实力学有限元仿真。

## 2. 目录与分工边界（禁止越界修改）
- `design.md`：契约文件（由成员 A 维护，变更需 3 人确认）
- `src/engine.js`：成员 A 负责（预设参数、推荐算法、5条规则校验纯函数）
- `src/app.js` / `src/ui.css` / `index.html`：成员 B 负责（表单、SVG 示意图、校验卡片、导出按钮）
- `src/storage.js` / `README.md` / `docs/evidence/`：成员 C 负责（localStorage 日志持久化、部署配置、仓库文档与测试截图）

## 3. 数据契约（JSON 结构，严禁擅自改名）

### 3.1 输入参数 `DesignInput`
{
  "deskWidth": 120,
  "deskDepth": 35,
  "maxHeight": 60,
  "tiers": 2,
  "panelThickness": 2,
  "hasMonitorSlot": true,
  "monitorWidth": 60,
  "budget": 200,
  "preset": "dorm-study"
}
- `preset` 可选值：`"dorm-study"`（宿舍学习桌）| `"monitor-riser"`（显示器增高架）| `"book-collector"`（书籍收纳架）
- 建议滑块范围：
  - `deskWidth`: 60 ~ 240 (cm)
  - `deskDepth`: 20 ~ 80 (cm)
  - `maxHeight`: 25 ~ 120 (cm)
  - `tiers`: 1 ~ 5 (层)
  - `panelThickness`: 1.5 | 2 | 2.5 (cm)
  - `monitorWidth`: 40 ~ 80 (cm)
  - `budget`: 50 ~ 1000 (元)

### 3.2 校验与推荐输出 `DesignOutput`
{
  "recommended": {
    "shelfWidth": 110,
    "shelfDepth": 30,
    "shelfHeight": 52,
    "tierClearHeight": 23,
    "estimatedAreaM2": 1.45,
    "estimatedCost": 116
  },
  "checks": [
    {
      "id": "R1_WIDTH_FIT",
      "name": "宽度适配",
      "status": "pass",
      "message": "书架宽度 110cm 未超出桌面宽度 120cm。",
      "suggestion": "无需调整"
    }
  ]
}
- `status` 仅允许三个值：`"pass"` | `"warn"` | `"fail"`

### 3.3 留痕日志项 `LogEntry`
{
  "timestamp": "2026-12-17 14:30:05",
  "action": "修改参数 / 切换预设 / 采纳建议",
  "passCount": 4,
  "warnCount": 1,
  "failCount": 0,
  "summary": "高度偏高触发防倾倒预警"
}

## 4. 五条核心校验规则（`src/engine.js` 必须实现）
- 估算公式：板材面积约 `(shelfWidth * shelfDepth * (tiers + 1) + shelfHeight * shelfDepth * 2) / 10000` (平方米)，估算价格 = `area * 80` (元，保留整数)。
- `R1_WIDTH_FIT`：若 `shelfWidth > deskWidth`，`fail`；否则 `pass`。
- `R2_DEPTH_FIT`：若 `shelfDepth > deskDepth`，`fail`；否则 `pass`。
- `R3_STABILITY_RATIO`：若 `shelfHeight / shelfDepth > 4.5`，`warn`（重心偏高有倾倒风险）；否则 `pass`。
- `R4_MONITOR_SLOT`：若 `hasMonitorSlot` 为 `true` 且 `shelfWidth < monitorWidth + 6`，`fail`（放不下显示器及两侧余量）；否则 `pass`。
- `R5_BUDGET`：若 `estimatedCost > budget`，`warn`（超出预算）；否则 `pass`。