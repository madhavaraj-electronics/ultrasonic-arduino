# Ultrasonic Arduino

An Arduino project for measuring distance using an ultrasonic sensor (such as the HC-SR04) and printing the measured distance in centimeters over the Serial Monitor.

## Features
- Measures round-trip ultrasonic echo pulse duration using `pulseIn()`
- Converts pulse duration to distance in centimeters (`0.0343 cm/µs`)
- Streams readings continuously over Serial at `9600` baud every `100 ms`
- Minimal, single-file implementation (`main.cpp`)

## Pin Configuration

| Sensor Pin | Arduino Pin | Mode |
|------------|-------------|------|
| `TRIG` | `D9` (`trigPin = 9`) | `OUTPUT` |
| `ECHO` | `D10` (`echoPin = 10`) | `INPUT` |
| `VCC` | `5V` | Power |
| `GND` | `GND` | Ground |

## How It Works
1. Sets `trigPin` (`9`) `LOW` for `2 µs`, pulses it `HIGH` for `10 µs`, then returns it `LOW` to trigger an ultrasonic burst.
2. Reads the `HIGH` pulse width on `echoPin` (`10`) in microseconds using `pulseIn(echoPin, HIGH)`.
3. Computes the distance in centimeters:
   ```cpp
   distance = (duration * 0.0343) / 2;
   ```
   Here, `0.0343 cm/µs` is the approximate speed of sound in air (`343 m/s`), divided by `2` to account for the round trip.
4. Prints `Distance: <value>` to the Serial Monitor and waits `100 ms` before the next measurement.

## Requirements
- Arduino board (e.g., Arduino Uno)
- HC-SR04 (or compatible) ultrasonic distance sensor
- Jumper wires
- PlatformIO or Arduino IDE

## Usage
1. Connect the ultrasonic sensor to the Arduino according to the pin table above.
2. Open and upload `main.cpp` using PlatformIO (or rename/copy its contents into an `.ino` sketch for Arduino IDE).
3. Open the Serial Monitor at **`9600` baud**.

### Expected Serial Output
```text
Distance: 24.53
Distance: 24.49
Distance: 24.56
```

*(Note: `distance` is printed in centimeters without a unit suffix. If no echo is received, `pulseIn()` times out and returns `0`, which prints `Distance: 0.00`.)*

## Files
- `main.cpp` — Arduino ultrasonic distance measurement source code
