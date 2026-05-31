# svg_flow_v1 — 能源流向圖實驗 v1

<!-- 實驗目錄：靜態 SVG + picture-elements overlay -->

## 目的

第一版能源流向圖：靜態 SVG 底圖，以 Lovelace `state-label` 顯示數值。

## 狀態

- [x] 概念驗證
- [ ] 動態箭頭
- [ ] 合併至 assets/svg/

## 檔案

| 檔案 | 說明 |
|------|------|
| `energy-flow.svg` | 待新增：v1 底圖 |
| `notes.md` | 設計筆記 |

## 與正式版差異

- 無 CSS / SMIL 動畫
- 箭頭方向固定，不隨功率正負改變

## 測試方式

1. 將 SVG 放至 HA `www/energy-dashboard/svg/`
2. 使用 `dashboard/energy_flow.yaml` 預覽
