# Pinout and Controller Settings

## Hardware pin assignments documented in Table 4.1

| Signal | Device | ESP32 connection | Notes |
|---|---|---|---|
| SDA / SCL | MPU6050 + OLED | GPIO 21 / GPIO 22 | Shared I²C bus |
| Left / right trigger | HC-SR04 × 2 | GPIO 18 / GPIO 19 | One sensor sampled per pass |
| Left / right echo | HC-SR04 × 2 | GPIO 34 / GPIO 35 | Through voltage divider or level shifter; never exceed 3.3 V at ESP32 |
| Hall inputs 1–4 | Wheel sensors | GPIO 32 / 33 / 25 / 26 | Two magnets per wheel assumed; calibrate PPR |
| PWM / direction | Two BTS7960 modules | Left: GPIO 16/17; right: GPIO 27/14 | Two grouped channels |
| Servo signal | MG996R | GPIO 23 | External servo supply; calibrate linkage |
| Drive enable | Control input | GPIO 4 | External pull-up |
| Brake input | Control input | GPIO 36 | Input-only pin; external pull-up |
| Status LED | LED | GPIO 2 | Use current-limiting resistor |
| Buzzer | Buzzer | GPIO 13 | Verify driver/current requirements |
| E-stop status | Auxiliary contact | GPIO 39 | Status only; physical E-stop must cut motor power independently |

## Controller settings in Table 3.1

| Parameter | Setting |
|---|---:|
| HRP incline threshold | 30° |
| Near-zero speed | ≤ 2 rpm (median wheel-speed estimate) |
| HRP persistence | 500 ms |
| BSD alert zone | ≤ 150 cm for a valid echo |
| TCS intervention | Maximum-wheel slip ≥ 0.15 for 100 ms |
| TCS reset | Maximum-wheel slip ≤ 0.08 for 300 ms |
| ABS lock suspicion | Wheel speed < 50% of median while brake input is held for 100 ms |
| Main control task | 5 ms loop-delay target; actual period varies |
| Ultrasonic update | Sequential; at least 60 ms between pings |

## Important source consistency warning

The code printed in Appendix A (report pages 26–27) uses a different pin map and simpler control logic than Tables 3.1 and 4.1. For example, Appendix A assigns motor and ultrasonic pins differently and uses a 5° hill condition and 30/70 cm BSD thresholds. The report's hardware specification instead documents the pin map and 30° / 150 cm settings above.

Therefore, **do not copy the Appendix A sketch into this repository as the final tested firmware without reconciling it with the actual build**. Use the team's latest working `.ino` file and verify every connection before upload or testing.
