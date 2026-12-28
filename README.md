# TinyML Temperature Trend Detector on Raspberry Pi Pico W

A small TinyML project that runs a machine learning model directly on a **Raspberry Pi Pico W**.
The model was trained in [Edge Impulse](https://edgeimpulse.com/) and recognises whether the
temperature of the chip is **heating**, **cooling** or **steady**. It uses only the Pico's built-in
temperature sensor, so no extra wiring is needed.

## How it works

1. Every second the firmware reads the temperature from the RP2040's internal sensor (`analogReadTemp()`).
2. The readings are kept in a sliding window of the last **10 samples** (10 seconds at 1 Hz).
3. Once the window is full, it is passed to the Edge Impulse classifier (`run_classifier`).
4. The class with the highest score is chosen and printed over serial.
5. The on-board LED shows the result:

| Class     | LED behaviour                      |
| --------- | ---------------------------------- |
| `heating` | 5 fast blinks (100 ms)             |
| `cooling` | 1 slow blink (500 ms on, 500 ms off) |
| `steady`  | LED off                            |

At startup the LED blinks 3 times to signal that the board is running.

## Project structure

```
.
├── platformio.ini                         # PlatformIO config (Pico W, Arduino, earlephilhower core)
├── src/
│   └── main.cpp                           # Inference firmware
├── lib/
│   └── pico_temperature_trend_inferencing/ # Arduino library exported from Edge Impulse
│                                           # (model, DSP code, Edge Impulse SDK)
├── include/                               # PlatformIO default folder
└── test/                                  # PlatformIO default folder
```

## Requirements

- Raspberry Pi Pico W (the regular Pico works too after changing the `board` in `platformio.ini`)
- USB cable
- [PlatformIO](https://platformio.org/) (VS Code extension or CLI)

## Build and flash

```bash
# Build the firmware
pio run

# Upload to the board (hold BOOTSEL while plugging in the Pico the first time)
pio run -t upload

# Open the serial monitor (115200 baud)
pio device monitor
```

You should see a stream of `steady`, `heating` or `cooling` labels in the serial monitor.
Try warming the chip with your finger or a hair dryer, or cooling it with something cold,
and watch the LED react.

## Collecting your own data

To train your own model, flash a simple sketch that prints one temperature reading per second:

```cpp
#include <Arduino.h>

void setup() {
  Serial.begin(115200);
}

void loop() {
  Serial.println(analogReadTemp());
  delay(1000);
}
```

Then stream the data to Edge Impulse with the
[data forwarder](https://docs.edgeimpulse.com/docs/tools/edge-impulse-cli/cli-data-forwarder):

```bash
edge-impulse-data-forwarder --frequency 1
```

Record and label samples of the `heating`, `cooling` and `steady` classes, design an impulse
(window of 10 samples, raw data processing block, classification block), train the model and
export it as an **Arduino library** from the *Deployment* page. Replace the folder in `lib/` with the
newly exported library.

## Model details

| Parameter       | Value                          |
| --------------- | ------------------------------ |
| Input           | 10 raw temperature readings    |
| Sampling rate   | 1 Hz (1000 ms interval)        |
| Classes         | `cooling`, `heating`, `steady` |
| Framework       | Edge Impulse (TensorFlow Lite Micro) |

## Video tutorial

A full tutorial film about this project was made and published on **YouTube**. It covers
what machine learning and TinyML are, how models are optimised and quantised for
microcontrollers, setting up Edge Impulse, collecting data, training and deploying the model
to the Pico, and a comparison with a hand-written model.

▶️ **Watch it on YouTube:** [TinyML Tutorial – Temperature Trend Detector on Raspberry Pi Pico](https://www.youtube.com/watch?v=Xj3gs4k7yqc)

## Video Authors

- Filip Sobieraj
- Paweł Wdowik
- Wiktor Kiec
