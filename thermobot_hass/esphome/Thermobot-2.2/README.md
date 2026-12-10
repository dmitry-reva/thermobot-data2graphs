# Boiler Monitor (Thermobot-2.2)

Мониторинг твердотопливного автоматического котла на ESP8266 (плата
[Thermobot-2.2](https://www.42unita.ru), 42unita.ru).

5 датчиков DS18B20, 3-разрядный 7-сегментный индикатор, зуммер, LED,
Wi-Fi + Home Assistant + Web UI + OTA. Локальная сигнализация по температуре
с повторяющимся звуковым сигналом.


![Устройство для мониторинга твердотопливного автоматического котла на ESP8266, плата
Thermobot-2.2](images/boiler-monitor-5pin.jpg)


[![ESPHome](https://img.shields.io/badge/ESPHome-2026.9.1%2B-blue)](https://esphome.io)
[![Home Assistant](https://img.shields.io/badge/Home%20Assistant-2024.10%2B-41BDF5)](https://www.home-assistant.io)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](#лицензия)

---

## Содержание

1. [Что это и зачем](#что-это-и-зачем)
2. [Возможности](#возможности)
3. [Аппаратная часть](#аппаратная-часть)
4. [Размещение датчиков на котле](#размещение-датчиков-на-котле)
5. [Быстрый старт](#быстрый-старт)
6. [Сущности Home Assistant](#сущности-home-assistant)
7. [Дисплей](#дисплей)
8. [Логика аварий](#логика-аварий)
9. [Калибровка датчиков](#калибровка-датчиков)
10. [Диагностические дельты](#диагностические-дельты)
11. [Настройки (substitutions)](#настройки-substitutions)
12. [Уведомления на телефон](#уведомления-на-телефон)
13. [Файлы проекта](#файлы-проекта)
14. [Траблшутинг](#траблшутинг)
15. [История версий](#история-версий)
16. [Лицензия](#лицензия)

---

## Что это и зачем

Прошивка для платы **Thermobot-2.2** (ESP8266, 4 MB flash), которая
превращает её в полноценный монитор твердотопливного котла. Заменяет
штатную прошивку (Arduino, один датчик, Telegram-бот) на ESPHome-конфиг с
интеграцией в Home Assistant.

**Типичные сценарии использования:**

- **Защита от обратного горения.** Датчик на шнеке + порог 60 °C → звуковая
  и push-тревога задолго до возгорания бункера.
- **Защита от конденсата.** Датчик обратки + порог 55–60 °C → сигнал, если
  ТТ-котёл «застудили» холодной обраткой.
- **Ручное управление байпасом.** Три датчика (BSU / RET / HFL) на дисплее и
  в HA → видно, как кран байпаса влияет на подачу в контур и обратку котла.
- **Мониторинг улицы.** Уличный датчик → HA-погода/графики/автоматизации.

---

## Возможности

- **5 × DS18B20** на одной шине 1-Wire (GPIO0), индивидуальная калибровка.
- **Автоматическая карусель** на 3-разрядном индикаторе: метка (3 символа) → значение.
- **Режимы индикации:** Auto / Outdoor / Supply / Return / Auger / Heating flow.
- **Приоритет аварии на дисплее:** если датчик в аварии — показываются только
  аварийные, значение мигает.
- **Отдельные пороги low/high** для каждого датчика, настраиваются из HA / Web UI.
- **Сводная авария** «Temperature alarm» + локальный сигнал (LED + зуммер с
  регулируемым интервалом).
- **Регулировка зуммера:** громкость (0–100 %), частота (500–5000 Гц),
  длительность (20–2000 мс).
- **Сброс настроек** физической кнопкой (3–10 с) с подтверждением (beep + blink).
- **Три диагностические дельты:** boiler / bypass / circuit.
- **Восстановление значений** после потери питания (`restore_from_flash`).
- **Web UI** (digest auth) + **native API** (encryption) + **OTA**.

---

## Аппаратная часть

### Распиновка

| GPIO | Назначение | Примечание |
|------|------------|------------|
| GPIO0 | 1-Wire (DS18B20) | Strapping-pin. Обязателен pull-up **4.7 кОм** к 3.3 В. |
| GPIO2 | LED | Strapping-pin, инверсная логика, при загрузке должен быть HIGH. |
| GPIO4 | TM1637 CLK | — |
| GPIO5 | TM1637 DIO | — |
| GPIO12 | Зуммер (passive) | Управление через software PWM. |
| GPIO14 | Кнопка «Reset» | INPUT_PULLUP, active low, подтверждена по дампу стоковой прошивки. |

> ⚠️ **Пины GPIO0, 2, 4, 5, 12 подтверждены** по стоковой прошивке платы
> Thermobot-2.2.

### Аппаратные требования

- Плата Thermobot-2.2 (или Thermobot-2 Mini) — ESP8266, 4 MB flash.
- 5 × DS18B20 (герметичные, желательно в гильзе).
- Опционально: USB-UART 3.3 В — только для первой прошивки.

Полная спецификация — в [INSTALL.md, раздел 1](INSTALL.md#1-что-понадобится).

---

## Размещение датчиков на котле

Схема гидравлики: **котёл → байпас (с краном) → кран на подаче за байпасом
→ единственный контур отопления**.

| Метка | Цвет провода | ROM-адрес (пример) | Где физически | Роль |
|-------|--------------|--------------------|---------------|------|
| **OUT** | белый | `0x6d…0428` | Улица | Наружная температура |
| **BSU** | оранжевый | `0x58…e128` | Подача **после котла, до врезки байпаса** | «Чистая» температура котловой воды |
| **RET** | жёлтый | `0xde…9528` | Обратка **перед входом в котёл** | Защита от конденсата (≥ 55–60 °C) |
| **AUG** | зелёный | `0xf8…9f28` | Корпус шнека | Защита от обратного горения |
| **HFL** | синий | `0xcc…bf28` | Подача **в контур после смешения (после байпаса)** | Фактическая температура в радиаторах / тёплом полу |

> **Логика ручной регулировки байпаса:** смешивать BSU с RET так, чтобы HFL
> была комфортной для контура, **при этом RET не опускалась ниже 40–45 °C**.

### Монтаж DS18B20

1. **Идеально:** погружная гильза в бобышке на трубе.
2. **Допустимо:** накладной монтаж с **термопастой** и теплоизоляцией поверх.
3. Все 5 датчиков сидят на одной шине — **ROM-адрес обязателен** у каждого.

---

## Быстрый старт

Полная пошаговая инструкция — в [**INSTALL.md**](INSTALL.md). Здесь — только
краткая шпаргалка.

```bash
# 1. Стереть стоковую flash (обязательно!)
esptool.py --port /dev/ttyUSB0 erase_flash

# 2. Создать secrets.yaml рядом с boiler-monitor.yaml
#    (wifi_0f, wifi_password, web_server_pass, api_key)

# 3. Первая прошивка по UART
esphome run boiler-monitor.yaml --device /dev/ttyUSB0

# 4. Дальнейшие обновления — по OTA
esphome run boiler-monitor.yaml --device 192.168.1.XXX
```


### После первой прошивки

1. Убедитесь, что устройство появилось в Home Assistant автоматически.
2. Проверьте, что видны все 5 датчиков.
3. Выполните [калибровку](#калибровка-датчиков).
4. Настройте пороги аварий.
5. Импортируйте `lovelace.yaml` — дашборд.
6. Импортируйте `boiler-monitor-automation.yaml` — уведомления.

---

## Сущности Home Assistant

Префикс `boiler_monitor` соответствует `devicename` в YAML-файле.

### Датчики температуры

| Entity ID | Описание | Ед. |
|-----------|----------|-----|
| `sensor.boiler_monitor_outdoor_temperature` | Уличная температура | °C |
| `sensor.boiler_monitor_boiler_supply_temperature` | Подача после котла (до байпаса) | °C |
| `sensor.boiler_monitor_return_temperature` | Обратка перед котлом | °C |
| `sensor.boiler_monitor_auger_temperature` | Температура шнека | °C |
| `sensor.boiler_monitor_heating_flow_temperature` | Подача в контур (после смешения) | °C |

### Диагностические датчики

| Entity ID | Описание |
|-----------|----------|
| `sensor.boiler_monitor_boiler_delta_temperature` | BSU − RET — эффективность котла |
| `sensor.boiler_monitor_bypass_delta_temperature` | BSU − HFL — работа байпаса |
| `sensor.boiler_monitor_circuit_delta_temperature` | HFL − RET — теплоотдача контура |
| `sensor.boiler_monitor_wifi_signal` | RSSI Wi-Fi, dBm |
| `sensor.boiler_monitor_uptime` | Время работы |
| `sensor.boiler_monitor_ip_address` | IP-адрес |
| `sensor.boiler_monitor_ssid` | SSID |
| `sensor.boiler_monitor_bssid` | BSSID |
| `sensor.boiler_monitor_esphome_version` | Версия ESPHome (отключена по умолчанию) |

### Аварийные бинарные датчики

| Entity ID | Условие |
|-----------|---------|
| `binary_sensor.boiler_monitor_outdoor_alarm` | OUT вне `[low, high]` |
| `binary_sensor.boiler_monitor_supply_alarm` | BSU вне `[low, high]` |
| `binary_sensor.boiler_monitor_return_alarm` | RET вне `[low, high]` |
| `binary_sensor.boiler_monitor_auger_alarm` | AUG вне `[low, high]` |
| `binary_sensor.boiler_monitor_heating_flow_alarm` | HFL вне `[low, high]` |
| `binary_sensor.boiler_monitor_temperature_alarm` | Любая из 5 аварий (сводная) |
| `binary_sensor.boiler_monitor_temperature_sensor_fault` | Хотя бы один датчик отдаёт `NaN` |
| `binary_sensor.boiler_monitor_status` | Online/Offline (диагностический) |
| `binary_sensor.boiler_monitor_reset_button` | Кнопка Reset на GPIO14 |

### Настройки (`number`)

Калибровка имеет диапазон `-10…+10 °C`, шаг `0.1 °C`, а значение вычисляется по формуле `raw + calibration`:

- `number.boiler_monitor_outdoor_calibration`
- `number.boiler_monitor_supply_calibration`
- `number.boiler_monitor_return_calibration`
- `number.boiler_monitor_auger_calibration`
- `number.boiler_monitor_heating_flow_calibration`

Пороги аварий для каждого датчика задаются двумя сущностями:

```text
number.boiler_monitor_<sensor>_alarm_low
number.boiler_monitor_<sensor>_alarm_high
```

`<sensor>` принимает значения: `outdoor`, `supply`, `return`, `auger`, `heating_flow`.

Прочие настройки:

| Entity ID | Назначение |
|-----------|------------|
| `number.boiler_monitor_alarm_repeat_interval` | Интервал повтора сигнала, секунды (по умолчанию 60) |
| `number.boiler_monitor_display_page_time` | Время страницы карусели, секунды (1–30) |
| `number.boiler_monitor_display_brightness` | Яркость (1–8) |
| `number.boiler_monitor_sound_volume` | Громкость (0–100 %) |
| `number.boiler_monitor_sound_frequency` | Частота (500–5000 Гц) |
| `number.boiler_monitor_sound_duration` | Длительность (20–2000 мс) |

### Прочие сущности

| Тип | Entity ID | Назначение |
|-----|-----------|------------|
| `select` | `select.boiler_monitor_display_mode` | Режим индикации: `Auto` / `Outdoor` / `Supply` / `Return` / `Auger` / `Heating flow` |
| `switch` | `switch.boiler_monitor_led` | Ручное управление LED |
| `switch` | `switch.boiler_monitor_sound` | Общий mute для beep-сигналов загрузки, подключения и аварий |
| `button` | `button.boiler_monitor_beep_test` | Тестовый бип (игнорирует mute) |
| `button` | `button.boiler_monitor_acknowledge_alarm` | Заглушить текущую аварию |
| `button` | `button.boiler_monitor_restart` | Перезагрузка |
| `button` | `button.boiler_monitor_safe_mode` | Загрузка в safe mode |

---

## Дисплей

Дисплей имеет 3 разряда и использует TM1637.

### Метки датчиков

| Датчик | Метка | Пример значения |
|--------|-------|-----------------|
| Outdoor | `OUT` | `-5.2` |
| Boiler supply | `BSU` | `68.4` |
| Return | `RET` | `61.0` |
| Auger | `AUG` | `42.7` |
| Heating flow | `HFL` | `55.0` |

### Поведение

- Lamp test: `888` в течение первых 1.5 с после включения.
- Карусель: метка в течение 1 с, затем значение в течение N с, заданных параметром `Display page time`.
- Режим: `Auto` или фиксированный датчик.
- Авария: отображаются только аварийные датчики, а значения мигают с периодом 250 мс.
- Не читается: `---` в первые 20 с после запуска, затем `Err`.
- Формат: `-9.9…99.9` с одним десятичным знаком; для остальных значений используется округление до целого.

---

## Логика аварий

### Условия

Для каждого датчика авария определяется независимо:

```text
alarm = NOT NaN AND (value < low OR value > high)
```

Отсутствующий датчик (`NaN`) не вызывает аварию — он сигнализируется отдельно через `Temperature sensor fault`.

### Пороги по умолчанию

| Датчик | Low, °C | High, °C | Комментарий |
|--------|---------|----------|-------------|
| Outdoor | −55 | 125 | Никогда не срабатывает (весь диапазон DS18B20) |
| Boiler supply | 20 | 70 | Как в стоковой прошивке Thermobot |
| Return | 5 | 90 | Защита от замерзания / перегрева |
| Auger | −55 | 60 | Защита от обратного горения |
| Heating flow | 10 | 80 | Типовой безопасный диапазон |

> ⚠️ Настройте пороги под вашу систему: тёплый пол — не выше 55 °C, радиаторы — не выше 80 °C,
> защита от замерзания — примерно `+5…+10 °C`. Пороги шнека задавайте по инструкции котла.

### Задержки

- `delayed_on: 5 s` — авария подтверждается за 5 с (защита от шума).
- `delayed_off: 30 s` — снятие аварии с задержкой.
- `Temperature sensor fault: delayed_on: 90 s` — пропускаются первые 90 с загрузки, пока датчики инициализируются.

### Сигнализация

Сводная сущность `Temperature alarm` запускает `alarm_loop`:

- мигание LED с включением на 200 мс;
- зуммер при включённом `Sound`;
- повтор каждые `Alarm repeat interval` секунд.

Действие `Acknowledge alarm` вызывает `stop_alarm`: глушит локальный сигнал, но бинарный датчик в HA остаётся включённым, а дисплей продолжает мигать.

При отключении `Sound` текущий тон прерывается немедленно.

---

## Калибровка датчиков

Все 5 датчиков имеют независимый offset с диапазоном `−10…+10 °C` и шагом `0.1 °C`:

```text
value = raw + calibration
```

Изменение калибровки применяется со следующего цикла измерения длительностью 10 с.

### Порядок калибровки

1. Погрузите все датчики в тающий лёд при 0 °C на 5–10 минут.
2. Запишите сырые показания `raw` в HA без калибровки.
3. Установите `cal_<sensor> = −raw`.
4. Проверьте показания при комнатной температуре `+22…+25 °C`.

Пример: датчик показывает `+0.4 °C`, значит калибровка должна быть `−0.4 °C`.

---

## Диагностические дельты

Три дополнительных template-датчика используются для оценки гидравлики:

| Датчик | Формула | Что показывает |
|--------|---------|----------------|
| Boiler delta | BSU − RET | Эффективность котла (`10–25 °C` — норма) |
| Bypass delta | BSU − HFL | Работа байпаса. `≈0` означает, что байпас полностью открыт и смешения нет |
| Circuit delta | HFL − RET | Фактическая теплоотдача контура (`5–15 °C`) |

Тождество для самопроверки:

```text
boiler_delta = bypass_delta + circuit_delta
```

Если тождество не выполняется, один из датчиков может быть перепутан или калибровка задана неверно.

Все три датчика возвращают `NaN`, если хотя бы один исходный датчик имеет значение `NaN`.

---

## Настройки (`substitutions`)

Все ключевые параметры собраны в секции `substitutions` файла `boiler-monitor.yaml`. Их можно менять перед сборкой прошивки:

| Параметр | По умолчанию | Назначение |
|----------|--------------|------------|
| `devicename` | `boiler-monitor` | Имя в HA, префикс `entity_id` |
| `upper_devicename` | `Boiler` | Friendly name |
| `model` | `Monitor` | Friendly name |
| `pin_onewire` | `GPIO0` | 1-Wire |
| `pin_led` | `GPIO2` | LED |
| `pin_buzzer` | `GPIO12` | Зуммер |
| `pin_tm_clk` | `GPIO4` | TM1637 CLK |
| `pin_tm_dio` | `GPIO5` | TM1637 DIO |
| `pin_button` | `GPIO14` | Кнопка Reset |
| `addr_outdoor … addr_flow` | См. YAML | ROM-адреса DS18B20 |
| `temp_update_interval` | `10s` | Период опроса датчиков |
| `cal_*_default` | `0` | Калибровка по умолчанию |
| `alarm_*_low_default` | См. YAML | Порог low по умолчанию |
| `alarm_*_high_default` | См. YAML | Порог high по умолчанию |
| `alarm_interval_default` | `60` | Интервал повтора сигнала, секунды |
| `sound_*_default` | `100 / 3000 / 100` | Громкость / частота / длительность |
| `display_page_time_default` | `3` | Время страницы карусели, секунды |
| `display_brightness_default` | `6` | Яркость дисплея |
| `display_inverted` | `false` | Признак перевёрнутого дисплея |
| `label_*` | `OUT, BSU, …` | Метки на дисплее |

> ⚠️ Если изменить `devicename`, выполните Find & Replace в `lovelace.yaml` и `boiler-monitor-automation.yaml`.
> Иначе дашборд и автоматизации не найдут нужные сущности.

---

## Уведомления на телефон

Файл `boiler-monitor-automation.yaml` содержит готовую автоматизацию для HA 2024.10+:

- push при аварии со списком датчиков, стрелкой `↑/↓` и порогами;
- отдельный push при потере датчика: «Потеряна связь: …»;
- persistent notification в HA — дублирует push и остаётся доступным при offline-телефоне;
- push при снятии аварии: «Все датчики вернулись в норму» и автоматическое удаление persistent notification.

### Настройка

1. Замените `notify.notify` на ваш сервис уведомлений, например `notify.mobile_app_<устройство>`.
2. Импортируйте YAML в HA: **Settings → Automations → Create automation → три точки → Edit in YAML**.
3. Подробности доступны в [INSTALL.md](INSTALL.md), раздел 9.

---

## Файлы проекта

```text
boiler-monitor.yaml              # основной конфиг ESPHome
boiler-monitor-automation.yaml   # автоматизация уведомлений для HA
lovelace.yaml                    # дашборд для HA
secrets.yaml                     # Wi-Fi, пароль Web UI, API key (создать)
README.md                        # этот файл
INSTALL.md                       # пошаговая установка
CHANGELOG.md                     # история версий
```

### Не коммитить в публичный репозиторий

- `secrets.yaml` содержит пароль Wi-Fi, пароль Web UI и API key.
- `.esphome/` содержит артефакты сборки.
- `dump-*.bin` содержит дамп стоковой прошивки; EEPROM может хранить пароль Wi-Fi и Telegram-токен в открытом виде.

---

## Траблшутинг

| Симптом | Вероятная причина | Что делать |
|---------|-------------------|------------|
| `Err` на дисплее для датчика | Датчик не отвечает | Проверить pull-up 4.7 кОм, пайку и ROM-адрес в YAML |
| Все датчики имеют значение `NaN` после запуска | Шина 1-Wire не инициализирована | Проверить GPIO0 и питание 3.3 В |
| Кнопка Reset перезагружает плату | GPIO14 не подключён или кнопка подключена к аппаратному RST | Норма для стоковой платы; GPIO14 нужно подключить физически |
| Дисплей не загорается | Неверные пины CLK/DIO или `display_inverted: true` при обычном монтаже | Проверить GPIO4/GPIO5, попробовать `display_inverted: true` |
| Зуммер еле слышен | Резонансная частота не совпадает | Изменять `Sound frequency`, подобрать пик (обычно 2–4 кГц) |
| Дельты имеют значение `NaN` | Один из исходных датчиков имеет значение `NaN` | Проверить `Temperature sensor fault` и лог |
| Ложные аварии | Слишком узкие пороги или шум DS18B20 | Расширить пороги и проверить калибровку |
| Уведомления не приходят | Сервис `notify.mobile_app_*` не настроен | Проверить в **Developer Tools → Actions** |

Полный список доступен в [INSTALL.md](INSTALL.md), раздел 11.

---

## История версий

| Версия | Изменения |
|--------|-----------|
| `1.0.0` | Первая версия: 5 × DS18B20 (Outdoor / Supply / Return / Auger / Hopper air), TM1637, buzzer, отдельные пороги для датчиков |
| `1.1.0` | `hopper` переименован в `heating flow` (`HFL`). Метки приведены к `OUT / BSU / RET / AUG / HFL`. Добавлена защита от `NaN` для интервала аварий и громкости |
| `1.2.0` | `Supply temperature` переименован в `Boiler supply temperature`. `Delta temperature` переименован в `Boiler delta temperature`. Добавлены `Bypass delta temperature` и `Circuit delta temperature` |

Подробности доступны в [CHANGELOG.md](CHANGELOG.md).

---

## Лицензия

[MIT LICENSE](../../../LICENSE). 

---

## Благодарности

- Аппаратная платформа: [42unita.ru](https://42unita.ru) — Thermobot-2.2.
- Прошивка: ESPHome.
- Конфигурация: Dmitry Reva (`dmitry-reva.thermobot_boiler_monitor`) :).
- Дашборд: Mushroom cards ([piitaya/lovelace-mushroom](https://github.com/piitaya/lovelace-mushroom)).

---

## 📌 Замечания по файлу

1. **Самодостаточен** — открыв только README.md, читатель скорее всего понимает:
   - что это за проект и зачем;
   - какие компоненты нужны;
   - как датчики физически размещаются;
   - какие сущности появятся в HA;
   - как работают аварии и дисплей;
   - как настраивать и где искать проблемы.

2. **Таблицы сущностей** — полный справочник, чтобы можно было использовать
   README как reference при написании автоматизаций без лазания в код.

3. **Бейджи** (ESPHome / HA / MIT) — опционально; если публикуете на GitHub,
   они сразу дадут представление о стеке.

4. **Секция «Настройки (substitutions)»** — важна для тех, кто хочет
   кастомизировать YAML без чтения всего кода. Все ключевые параметры в одной
   таблице + предупреждение про Find & Replace.

5. **История версий** — короткая таблица; подробности — в [CHANGELOG.md](./CHANGELOG.md).