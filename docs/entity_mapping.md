# Entity Mapping — 實體對照表

<!-- 文件用途：集中管理邏輯別名與 Home Assistant entity ID，避免 dashboard 硬編碼 -->
<!-- 修改 entity 時請同步更新 entities/*.yaml 與 dashboard/*.yaml -->

## 使用方式

1. 在 **你的 HA 實體 ID** 欄填入實際 entity
2. **Dashboard 引用** 欄為儀表板應使用的標準名稱（template 產生）
3. AI Agent 修改 YAML 時以 **邏輯別名** 為準，再對照此表

---

## 太陽能 (Solar)

| 邏輯別名 | 說明 | Dashboard 引用 | 你的 HA 實體 ID | 單位 | 備註 |
|----------|------|----------------|-----------------|------|------|
| `solar.power` | 即時發電功率 | `sensor.solar_power` | `sensor.____________` | W | 範本見 entities/solar.yaml |
| `solar.energy_today` | 今日發電量 | `sensor.solar_energy_today` | `sensor.____________` | kWh | |
| `solar.status` | 逆變器狀態 | — | `sensor.____________` | — | 選填 |

---

## 電池 (Battery)

| 邏輯別名 | 說明 | Dashboard 引用 | 你的 HA 實體 ID | 單位 | 備註 |
|----------|------|----------------|-----------------|------|------|
| `battery.soc` | 電荷狀態 | `sensor.battery_soc` | `sensor.____________` | % | |
| `battery.power` | 充放電功率 | `sensor.battery_power` | `sensor.____________` | W | 正=充電 |
| `battery.available_kwh` | 可用能量 | `sensor.battery_available_energy` | `sensor.____________` | kWh | 選填 |

---

## 熱泵 (Heat Pump)

| 邏輯別名 | 說明 | Dashboard 引用 | 你的 HA 實體 ID | 單位 | 備註 |
|----------|------|----------------|-----------------|------|------|
| `heatpump.power` | 電功耗 | `sensor.heatpump_power` | `sensor.____________` | W | |
| `heatpump.cop` | 能效比 | `sensor.heatpump_cop` | `sensor.____________` | — | 選填 |
| `heatpump.running` | 是否運轉 | `binary_sensor.heatpump_running` | `binary_sensor.____________` | — | |

---

## 電網 (Grid)

| 邏輯別名 | 說明 | Dashboard 引用 | 你的 HA 實體 ID | 單位 | 備註 |
|----------|------|----------------|-----------------|------|------|
| `grid.power` | 電網功率 | `sensor.grid_power` | `sensor.____________` | W | 正=買電 |
| `grid.import_today` | 今日買電 | `sensor.grid_import_today` | `sensor.____________` | kWh | |
| `grid.exporting` | 是否售電 | `binary_sensor.grid_exporting` | `binary_sensor.____________` | — | |

---

## 家庭負載 (Load)

| 邏輯別名 | 說明 | Dashboard 引用 | 你的 HA 實體 ID | 單位 | 備註 |
|----------|------|----------------|-----------------|------|------|
| `load.power` | 總負載功率 | `sensor.home_load_power` | `sensor.____________` | W | 可由 template 計算 |

---

## 整合來源（選填）

<!-- 記錄 HA integration 名稱，方便日後維護 -->

| 子系統 | Integration / 裝置 | 備註 |
|--------|-------------------|------|
| 太陽能 | 例：Huawei Solar / Modbus | |
| 電池 | 例：Pylontech / Victron | |
| 熱泵 | 例：Shelly EM / MQTT | |
| 電網 | 例：IAMMETER / Smart Meter | |

---

## 變更紀錄

| 日期 | 變更 | 作者 |
|------|------|------|
| YYYY-MM-DD | 初版範本 | — |
