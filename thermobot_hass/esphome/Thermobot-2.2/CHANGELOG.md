# Changelog

Все значимые изменения проекта Boiler Monitor документируются в этом файле.

Формат основан на [Keep a Changelog](https://keepachangelog.com/ru/1.1.0/),
версионирование — [SemVer](https://semver.org/lang/ru/).

## [Unreleased]

### Планируется
- Опциональный вывод дельт на 3-разрядный дисплей (метки `bdl` / `byp` / `crc`).
- Диагностика качества связи 1-Wire (счётчик CRC-ошибок).
- Экспорт истории аварий в HA через `text_sensor` (последняя авария + время).

---

## [1.2.0] — 2026-12-09

### Изменено (BREAKING)
- `sensor.boiler_monitor_supply_temperature` → `sensor.boiler_monitor_boiler_supply_temperature`.
  Причина: после перехода с «hopper» на «heating flow» в системе стало два «подающих»
  датчика, и старое имя стало двусмысленным.
- `sensor.boiler_monitor_delta_temperature` → `sensor.boiler_monitor_boiler_delta_temperature`.
  Причина: единый префикс для всех дельт.
- **После прошивки обновите автоматизации и дашборд**, ссылающиеся на старые
  `entity_id`. Старые сущности останутся в состоянии `unavailable`, их нужно
  удалить вручную (Settings → Devices & Services → Entities).

### Добавлено
- `sensor.boiler_monitor_bypass_delta_temperature` — `supply − flow`. Показывает,
  насколько байпас разбавляет подачу (≈0 = байпас полностью открыт).
- `sensor.boiler_monitor_circuit_delta_temperature` — `flow − return`.
  Фактическая теплоотдача контура.
- Тождество для самопроверки: `boiler_delta = bypass_delta + circuit_delta`.

### Изменено
- Версия проекта `esphome.project.version` → `1.2.0`.
- Комментарии в шапке YAML обновлены под новую гидравлику (BSU/RET/AUG/HFL).
- У всех дельт `accuracy_decimals` = `1` (для ΔT точнее не нужно, DS18B20 шумит ±0.1).

### Не менялось
- Логика аварий, дисплей, зуммер, кнопка сброса.

---

## [1.1.0] — 2026-12-09

### Изменено (BREAKING)
- Датчик `hopper` переименован в `heating flow` (`HFL`). Причина: датчик
  физически переставлен с бункера на трубу подачи в контур после байпаса.
- Переименованы все связанные сущности:
  - `sensor.boiler_monitor_hopper_air_temperature` → `sensor.boiler_monitor_heating_flow_temperature`
  - `binary_sensor.boiler_monitor_hopper_alarm` → `binary_sensor.boiler_monitor_heating_flow_alarm`
  - `number.boiler_monitor_hopper_calibration` → `number.boiler_monitor_heating_flow_calibration`
  - `number.boiler_monitor_hopper_alarm_low/_high` → `number.boiler_monitor_heating_flow_alarm_low/_high`
- Метки на 7-сегментном индикаторе приведены к трёхсимвольной схеме:
  `Out` → **`OUT`**, `SUP` → **`BSU`**, `rEt` → **`RET`**, `Aug` → **`AUG`**, `Hop` → **`HFL`**.
  Все символы нормально рисуются на 7-сегментнике.
- Опция `select.boiler_monitor_display_mode`: `Hopper` → `Heating flow`.

### Изменено
- Пороги аварии для нового датчика потока: было `−55 / 50 °C` (защита от
  обратного горения бункера), стало **`10 / 80 °C`** — типовой безопасный
  диапазон для смешанного контура.

### Добавлено
- Защита от `NaN` в `script.alarm_loop`: `alarm_interval` клампится в `≥ 1 с`
  (иначе `(uint32_t)(NaN * 1000)` — UB).
- Защита от `NaN` и `±∞` в `script.buzzer_tone`: `sound_volume` клампится в
  `0…100` перед `asin()` (иначе «тихий» зуммер при переполнении).

### Не менялось
- Адреса DS18B20, пины, логика аварий.

---

## [1.0.0] — 2026-12-09

Первая публичная версия. Переписана с нуля на базе анализа стоковой прошивки
Thermobot-2.2 (`dump-3s-4mb.bin`, ESP8266, 4 MB, DIO 40 MHz).

### Добавлено
- **5 × DS18B20** на одной шине 1-Wire (GPIO0): Outdoor / Supply / Return /
  Auger / Hopper air.
- **TM1637 3-разрядный индикатор** (GPIO4 CLK / GPIO5 DIO):
  - автоматическая карусель: метка (1 с) → значение (N с);
  - режимы Auto / Outdoor / Supply / Return / Auger / Hopper;
  - приоритет аварии: показываются только датчики в аварии, значение мигает;
  - `---` первые 20 с после старта, далее `Err` при отсутствии датчика;
  - lamp test «888» 1.5 с при включении;
  - регулируемая яркость 1–8.
- **Зуммер** на GPIO12 (software PWM):
  - регулируемая громкость (0–100 %), частота (500–5000 Гц), длительность (20–2000 мс);
  - boot / Wi-Fi connect / alarm сигналы;
  - общий mute через `switch.boiler_monitor_sound`.
- **LED** на GPIO2 (инверсная логика) — статус и подтверждение действий.
- **Кнопка Reset** на GPIO14 (INPUT_PULLUP, active low):
  - удержание 3–10 с → factory reset сохранённых настроек с подтверждением
    (beep + blink).
- **Аварии по температуре** — отдельные low/high пороги для каждого датчика:
  - `delayed_on: 5 s`, `delayed_off: 30 s`;
  - сводная `binary_sensor.boiler_monitor_temperature_alarm` запускает
    локальную сигнализацию (LED blink + зуммер с интервалом);
  - `button.boiler_monitor_acknowledge_alarm` — заглушить локально (в HA авария
    остаётся ON, дисплей продолжает мигать).
- **`binary_sensor.boiler_monitor_temperature_sensor_fault`** — хотя бы один
  датчик отдаёт `NaN` (задержка включения 90 с, чтобы не срабатывать при старте).
- **Калибровка** — независимый offset `−10…+10 °C` (шаг 0.1) для каждого датчика.
- **Wi-Fi:** native API с encryption, Web UI (digest auth), OTA (без пароля —
  только через API channel), AP channel 11 (как в стоковой прошивке).
- **`restore_from_flash: true`** — сохранение настроек при потере питания.
- **`api.reboot_timeout: 0s`** — не перезагружаться при временной недоступности HA.

### Наследовано от стоковой прошивки
- Пороги по умолчанию для `Supply`: `low = 20 °C`, `high = 70 °C`.
- AP channel 11.
- MAC-адрес (не меняется после прошивки — сохраните DHCP-резервацию).
- GPIO14 подтверждён по дампу; GPIO0/2/4/5/12 — **не подтверждены**, требуют
  сверки со схемой платы.

### Отличия от стоковой прошивки (сознательные)
- Интервал сигнализации: **60 с** вместо 1000 с (важно для защиты от обратного
  горения шнека/бункера).
- Звук при старте: **ON** (в стоке было OFF).
- Reload Wi-Fi каждые 360 мин не унаследован.

### Известные ограничения
- Пины GPIO0/2/4/5/12 подтверждены, соотвествуют  Thermobot-2.2.
- Первая прошивка **только через UART** с обязательным `erase_flash`.