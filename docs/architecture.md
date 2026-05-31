# Architecture — 家庭能源儀表板架構

<!-- 文件用途：說明系統組成、資料流與部署方式，供開發者與 AI Agent 參考 -->

## 1. 系統概覽

本專案為 **Home Assistant Lovelace** 儀表板，視覺化家庭能源子系統：

- 太陽能（Solar）
- 儲能電池（Battery）
- 熱泵（Heat Pump）
- 電網（Grid）
- 家庭負載（Home Load）

```mermaid
flowchart LR
    Solar[☀ Solar] --> Battery[🔋 Battery]
    Solar --> Load[🏠 Load]
    Solar --> Grid[⚡ Grid]
    Battery --> Load
    Grid --> Load
    HeatPump[🌡 Heat Pump] --> Load
```

---

## 2. 分層架構

| 層級 | 路徑 | 說明 |
|------|------|------|
| 展示層 | `dashboard/` | Lovelace 卡片與版面 |
| 主題層 | `themes/` | CSS 變數、War Room 視覺 |
| 資料層 | `entities/` | Template sensor、實體範本 |
| 資源層 | `assets/` | SVG、背景、圖示 |
| 文件層 | `docs/` | 對照表、架構、截圖 |
| 實驗層 | `experiments/` | 未穩定原型 |

---

## 3. 資料流

1. **硬體 / 整合** → Home Assistant entity（逆變器、電表、BMS…）
2. **entities/*.yaml** → 正規化為 `sensor.solar_power` 等統一命名
3. **docs/entity_mapping.md** → 記錄別名與真實 ID 對照
4. **dashboard/*.yaml** → 卡片引用統一 entity
5. **assets/svg/** → 流向圖視覺化數值 overlay

---

## 4. 儀表板版面

| 檔案 | 用途 | 建議裝置 |
|------|------|----------|
| `main.yaml` | War Room 主畫面 | 壁掛平板、桌機 |
| `energy_flow.yaml` | SVG 能源流向 | 嵌入主畫面 |
| `night_mode.yaml` | 低亮度精簡版 | 夜間平板 |
| `mobile.yaml` | 單欄行動版 | 手機 App |

---

## 5. 部署至 Home Assistant

### 5.1 主題

```text
/config/themes/warroom_light.yaml
/config/themes/warroom_dark.yaml
```

`configuration.yaml` 加入：

```yaml
frontend:
  themes: !include_dir_merge_named themes
```

### 5.2 靜態資源

將 `assets/` 複製至：

```text
/config/www/energy-dashboard/
```

Lovelace 引用路徑：`/local/energy-dashboard/svg/...`

### 5.3 實體範本

以 package 載入（擇一）：

```yaml
homeassistant:
  packages:
    energy_solar: !include_dir_merge_named ../path/to/entities/
```

### 5.4 儀表板

- **UI 模式**：設定 → 儀表板 → 匯出/匯入 YAML
- **YAML 模式**：編輯 `ui-lovelace.yaml` 或使用 `!include`

---

## 6. AI 協作邊界

- 修改 entity 時：**同步** `entities/` + `entity_mapping.md` + 受影響的 `dashboard/`
- 修改 SVG 時：先在 `experiments/`，通過後移入 `assets/svg/`
- 詳細規範見根目錄 [`AGENTS.md`](../AGENTS.md)

---

## 7. 後續擴充

<!-- 待實作項目，AI 修改時可更新此清單 -->

- [ ] SVG 動態箭頭（experiments/svg_flow_v2）
- [ ] Digital Twin 3D 預覽（experiments/digital_twin）
- [ ] 自動化：日落切換 night_mode 主題
- [ ] Energy Dashboard 官方統計整合
