# Home Energy Dashboard

<!-- 專案簡介：Home Assistant 家庭能源視覺化儀表板 -->

Home Assistant 家庭能源儀表板專案，以 **War Room** 風格呈現太陽能、電池、熱泵與電網的即時能源流向。

本 repo 將儀表板、主題、實體對應與靜態資源分離管理，方便版本控制與 AI 協作開發。

---

## 功能概覽

| 功能 | 說明 |
|------|------|
| 能源流向圖 | SVG 動態顯示太陽能 → 電池 / 負載 / 電網 |
| 多版面 | 主畫面、夜間模式、行動裝置 |
| War Room 主題 | 淺色 / 深色兩套主題 |
| 實體對應 | 集中管理 HA entity ID，避免硬編碼 |

---

## 目錄結構

```
Home-Energy-Dashboard/
│
├── README.md              # 專案說明（本檔）
├── AGENTS.md              # AI Agent 工作規範
├── .gitignore
│
├── assets/                # 靜態資源（不進 HA config）
│   ├── backgrounds/       # 儀表板背景圖
│   ├── icons/             # PNG / WebP 圖示
│   ├── svg/               # SVG 圖形與流向圖
│   └── animations/        # Lottie / CSS 動畫資源
│
├── dashboard/             # Lovelace 儀表板 YAML
│   ├── main.yaml          # 主畫面
│   ├── energy_flow.yaml   # 能源流向卡片
│   ├── night_mode.yaml    # 夜間模式版面
│   └── mobile.yaml        # 手機版面
│
├── themes/                # HA 主題
│   ├── warroom_light.yaml
│   └── warroom_dark.yaml
│
├── entities/              # 實體與感測器範本
│   ├── solar.yaml
│   ├── battery.yaml
│   ├── heatpump.yaml
│   └── grid.yaml
│
├── docs/                  # 設計與對照文件
│   ├── architecture.md
│   ├── entity_mapping.md
│   └── screenshots/
│
└── experiments/           # 實驗性原型（不直接部署）
    ├── svg_flow_v1/
    ├── svg_flow_v2/
    └── digital_twin/
```

---

## 快速開始

### 1. 複製到 Home Assistant

<!-- 依你的 HA 安裝方式調整路徑 -->

```bash
# 主題
cp themes/*.yaml /config/themes/

# 儀表板（透過 UI 匯入或放入 .storage）
# 實體範本需合併至 configuration.yaml 或 packages/
```

### 2. 設定實體對應

編輯 [`docs/entity_mapping.md`](docs/entity_mapping.md)，填入你環境中的 entity ID，再更新 `entities/` 與 `dashboard/` 中的引用。

### 3. 套用主題

在 Home Assistant：**設定 → 外觀 → 主題**，選擇 `Warroom Light` 或 `Warroom Dark`。

---

## AI 協作

本專案支援 **Cursor**、**Codex**、**Claude Code** 等 AI 工具協作。

- 開始前請閱讀 [`AGENTS.md`](AGENTS.md)
- 架構說明見 [`docs/architecture.md`](docs/architecture.md)
- 實體對照見 [`docs/entity_mapping.md`](docs/entity_mapping.md)

---

## 授權

<!-- 依需求修改授權條款 -->

MIT License（或依專案需求調整）
