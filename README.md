# module_rgb

Опциональный модуль управления лентой/матрицей WS2812 (NeoPixelBus) для [EspModular-Core](https://github.com/Arcanum753/EspModular-Core): эффекты, яркость, анимация и сохранение конфига.
/ Optional WS2812 RGB strip/matrix control module (NeoPixelBus) for EspModular-Core: effects, brightness, animation and config persistence.

## Features

- Controls WS2812 strips/matrices via NeoPixelBus.
- Effects/modes: solid color, rainbow, static gradient, individual colors, equalizer.
- Brightness, animation speed, per-pixel color setting and deferred config apply.
- Limits: up to 100 LEDs (`RGB_MAX_LEDS`), default 10 (`RGB_DEFAULT_LEDS`).
- Default data pin comes from `config_rgb.json` (`dataPin`, default GPIO16).
- Platforms: ESP8266 (UART1 output) and ESP32 (RMT output).
- Environment examples: `esp32-rgb`, `esp8266-rgb`.

## Resources (`core_state`)

Does not publish `core_state` resources and is not available from `module_macros` scenarios.

## Configuration

`/config_rgb.json`:

| Field | Description |
|---|---|
| `dataPin` | WS2812 data GPIO |
| `numLeds` | Number of LEDs (1..100) |
| `brightness` | Brightness (0..255) |
| `mode` | Effect: `0` solid, `1` rainbow, `2` gradient, `3` individual, `4` equalizer |
| `effectSpeed` | Animation speed |
| `solidColor` | Solid color `#RRGGBB` |
| `gradStartColor`, `gradEndColor` | Gradient start/end colors `#RRGGBB` |
| `individualColors[]` | Individual LED colors `#RRGGBB` |
| `eqBands`, `eqLedsPerBand` | Equalizer layout |

Saving is performed by `/rgb/save`; pins/colors accept `#RRGGBB` (case-insensitive input, uppercase output).

## Web & Terminal

Web page: `rgb.html` (`web/_menu.html`).

HTTP endpoints:

- `GET /rgb/info` — configuration/status;
- `POST /rgb/save` — save configuration;
- `POST /rgb/setPixel` — set one pixel color;
- `GET /rgb/ver` — module version.

Terminal: no dedicated commands.

## Installation

1. Clone this repository into `src/module_rgb` (or run `python python/fetch_modules.py --env esp32-rgb`).
2. Add `+<module_rgb/>` to the target env `src_filter`.
3. Add `src/module_rgb/module_rgb.ini` to `extra_configs` in `platformio.ini`.
4. Build the env; the module is registered via `[registry]`.

```bash
pio run -e esp32-rgb
pio run -e esp8266-rgb
```

See [`AGENTS.md`](AGENTS.md) for details and limitations.

## License / Лицензия

[MIT License](LICENSE) — распространяется в виде **«как есть» (as-is)** без гарантий и ответственности автора. При использовании в производных проектах приветствуется ссылка на репозиторий и автора: **Фарсиев Ш. А. (псевдоним — Самуил Германович Арканум, [Arcanum753](https://github.com/Arcanum753))**.
