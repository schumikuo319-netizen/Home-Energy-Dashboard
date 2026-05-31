# svg_flow_v2 — 能源流向圖實驗 v2

<!-- 實驗目錄：動態箭頭 + card_mod / template 聯動 -->

## 目的

第二版流向圖：依 `grid.power`、`battery.power` 正負值切換箭頭方向或 CSS class。

## 狀態

- [ ] SVG 內建 arrow path id
- [ ] card_mod 綁定 entity state
- [ ] 效能測試（平板刷新率）

## 設計要點

```text
solar  > 0  →  solar→load 箭頭高亮
battery < 0  →  battery→load 放電箭頭
grid   < 0  →  grid→export 售電箭頭
```

## 參考

- 正式部署路徑：`assets/svg/energy-flow-main.svg`
- Entity 對照：`docs/entity_mapping.md`
