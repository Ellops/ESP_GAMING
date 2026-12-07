# ESP_GAMING — ESP32 Handheld Game Engine Framework (ESP-IDF / FreeRTOS)

A modular **ESP32 handheld gaming framework** written in **C** on **ESP-IDF** and **FreeRTOS**, combining an SPI TFT display driver (`ST7735S`), SPIFFS-backed fonts and image decoders, interrupt-driven button input, and mutex-synchronized rendering.

---

## Architecture

```mermaid
flowchart LR
    BTN["3 User Buttons (GPIO 15, 5, 17)"] -->|"ISR + xQueueSendFromISR"| INPUT["User_Input_Task (150 ms Debounce)"]
    INPUT -->|"xMutexSemaphore_Game"| STATE["Game Callbacks (input1/2/3)"]
    VIDEO["Video_Output_Task"] -->|"xMutexSemaphore_Game"| DRAW["Game Callback (video)"]
    SPIFFS["/spiffs Fontx, BMP, JPEG, PNG"] --> DRAW
    DRAW -->|"SPI Master"| TFT["ST7735S 128x160 TFT"]
```

---

## Key Features

- **Modular `Game` Abstraction (`main/Game.h`, `main/Game.c`):** Each game registers `video`, `input1`, `input2`, and `input3` function pointers along with a `states[50]` array, allowing clean swapping between games and a shared HUD (`create_HUD`).
- **Thread-Safe FreeRTOS Tasks (`main/ESP_GAMING.c`):**
  - `IRAM_ATTR gpio_interrupt_handler` queues button events via `xQueueSendFromISR` with per-pin interrupt disable and `150 ms` debounce inside `User_Input_Task`.
  - `Video_Output_Task` and `User_Input_Task` synchronize shared game state and SPI display access using `xMutexSemaphore_Game`.
- **Graphics & Asset Pipeline (`components/st7735s/`):**
  - ST7735S 128x160 SPI TFT controller, Fontx bitmap font loader (`/spiffs/ILGH16XB.FNT`, `ILGH24XB.FNT`, `ILGH32XB.FNT`), JPEG/PNG decoders (`decode_jpeg`, `decode_png`, `pngle`), and AXP192 PMIC support.

---

## Hardware Pinout (`main/ESP_GAMING.c`)

| Signal | GPIO | Direction / Role |
| :--- | :--- | :--- |
| `GPIO_MOSI` | `22` | SPI MOSI (ST7735S) |
| `GPIO_SCLK` | `23` | SPI Clock (ST7735S) |
| `GPIO_CS` | `18` | SPI Chip Select |
| `GPIO_DC` | `19` | Display Data / Command |
| `GPIO_RESET` | `21` | Display Reset |
| `GPIO_USER1` | `15` | User Button 1 (Pull-up, Rising-Edge ISR) |
| `GPIO_USER2` | `5` | User Button 2 (Pull-up, Rising-Edge ISR) |
| `GPIO_USER3` | `17` | User Button 3 (Pull-up, Rising-Edge ISR) |

---

## Build & Flash (ESP-IDF)

```bash
idf.py set-target esp32
idf.py build
idf.py -p <PORT> flash monitor
```

Partition layout is configured in `partitions.csv` (including the `/spiffs` partition for font and image assets).
