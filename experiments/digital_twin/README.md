# digital_twin — 能源數位孪生實驗

<!-- 實驗目錄：3D / 進階視覺化原型，非 Lovelace 正式部署 -->

## 目的

探索 Three.js、HACS 自訂卡片或外部網頁 iframe，呈現立體能源拓扑。

## 狀態

- [ ] 拓扑資料模型（JSON schema）
- [ ] Web 原型頁面
- [ ] HA iframe 整合評估

## 可能技術棧

| 方案 | 優點 | 缺點 |
|------|------|------|
| iframe + 靜態頁 | 開發自由 | 需處理 HA auth |
| HACS 自訂卡片 | 原生整合 | 維護成本高 |
| ApexCharts Sankey | 實作快 | 視覺客製有限 |

## 資料來源

所有節點功率讀取 `docs/entity_mapping.md` 中定義的 entity。

## 注意

**勿**將本目錄未完成程式直接複製到 `dashboard/`，見 `AGENTS.md`。
