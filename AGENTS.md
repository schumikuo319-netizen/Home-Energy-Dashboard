# AGENTS.md — AI Agent 工作規範

<!-- 本檔供 Cursor、Codex、Claude Code 等 AI 工具讀取，作為協作準則 -->

## 專案目的

建立並維護 Home Assistant **家庭能源儀表板**，包含 Lovelace 版面、War Room 主題、SVG 能源流向圖與實體對應文件。

---

## 目錄職責（請勿混淆）

| 路徑 | 用途 | AI 可否直接修改 |
|------|------|----------------|
| `dashboard/` | 可部署的 Lovelace YAML | ✅ 是 |
| `themes/` | HA 主題 YAML | ✅ 是 |
| `entities/` | 感測器 / template 範本 | ✅ 是（需對照 mapping） |
| `assets/` | 靜態資源 | ✅ 是 |
| `docs/` | 架構與對照文件 | ✅ 是 |
| `experiments/` | 實驗原型 | ✅ 是（不可直接部署） |

**規則：** `experiments/` 內容不可未經審查就複製到 `dashboard/` 或 `themes/`。

---

## 修改前必讀

1. [`docs/architecture.md`](docs/architecture.md) — 系統架構
2. [`docs/entity_mapping.md`](docs/entity_mapping.md) — entity ID 對照表
3. 相關 `dashboard/*.yaml` — 了解現有卡片結構

---

## 編碼規範

### YAML（Home Assistant）

- 使用 **2 空格** 縮排，不用 Tab
- 每個檔案頂部保留 `#` 註解說明用途
- entity ID 一律引用 `docs/entity_mapping.md` 中定義的別名，避免硬編碼真實 ID
- 範例：`entity: "{{ solar_power }}"` 或於註解標明 `# entity: sensor.solar_power`

### Markdown

- 使用繁體中文撰寫使用者文件
- 技術識別符（entity ID、檔名）保持英文
- 新增章節時更新目錄（若檔案較長）

### SVG / 靜態資源

- SVG 放 `assets/svg/`，實驗版本放 `experiments/svg_flow_v*/`
- 檔名：`kebab-case.svg`（例：`energy-flow-main.svg`）
- 優化 SVG：移除編輯器 metadata、合併 path

---

## 常見任務指引

### 新增能源卡片

1. 確認 entity 已在 `entities/` 與 `entity_mapping.md` 定義
2. 在 `dashboard/energy_flow.yaml` 或 `main.yaml` 新增卡片
3. 更新 `docs/architecture.md` 若架構有變

### 新增主題色彩

1. 同時更新 `warroom_light.yaml` 與 `warroom_dark.yaml` 的對應 token
2. 在 YAML 註解標明色彩用途（例：`# 太陽能高亮：#FFB300`）

### 實驗 SVG 流向圖

1. 在 `experiments/svg_flow_vN/` 開發
2. README 說明與上一版差異
3. 穩定後移至 `assets/svg/` 並更新 dashboard 引用

---

## 禁止事項

- ❌ 勿提交 `.env`、HA token、內網 URL、密碼
- ❌ 勿在 `dashboard/` 硬編碼未記錄的 entity ID
- ❌ 勿刪除 `docs/entity_mapping.md` 中的對照欄位
- ❌ 勿將 `experiments/` 內容當正式部署檔

---

## Git 提交建議

```
feat(dashboard): 新增電池 SOC 卡片
fix(themes): 修正 dark 模式對比度
docs: 更新 entity_mapping 熱泵欄位
assets(svg): 優化能源流向動畫 path
experiment: svg_flow_v2 初版
```

---

## 協作工具設定

### Cursor

- 將本檔設為專案規則參考（`.cursor/rules` 可指向 AGENTS.md）
- Agent 模式修改 YAML 前先讀 `entity_mapping.md`

### Codex / Claude Code

- 以 repo root 為工作目錄
- 跨檔修改時一次列出所有受影響檔案
- 完成後摘要：改了什麼、如何測試、待填的 entity 欄位

---

## 測試檢查清單

- [ ] YAML 語法有效（無 Tab、縮排一致）
- [ ] 所有 entity 引用可在 `entity_mapping.md` 找到
- [ ] 主題在 light / dark 下皆可讀
- [ ] mobile.yaml 在窄螢幕版面合理
- [ ] 新增資源路徑正確指向 `assets/`
