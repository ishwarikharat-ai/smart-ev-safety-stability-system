# Project Details

## Problem addressed

The project explores how four EV safety functions can be integrated on one low-cost embedded controller and studied through subsystem modelling and bench-level testing.

## Objectives

1. Model the four safety functions and define their inputs and outputs.
2. Integrate an ESP32 DevKit V1 with the selected sensors, motor drivers, motors, servo and status indicators.
3. Implement BSD alerts, incline-based hill hold, slip-based torque reduction and servo-based braking modulation.
4. Establish repeatable sensor calibration and bench-test procedures.
5. Compare prototype behaviour with provisional controller targets.
6. Document limitations and the evidence needed for future verification.

## Functional description

### 1. Blind Spot Detection (BSD)
Two HC-SR04 sensors are placed to monitor left and right side zones. The controller schedules the sensors sequentially to reduce ultrasonic cross-talk. A valid echo at or below 150 cm requests an alert. Invalid/no-echo readings must not be interpreted as a nearby object.

### 2. Hill Rollback Prevention (HRP)
The MPU6050 provides an incline estimate. For the hardware build, the selected threshold is 30°. The hold request also depends on near-zero wheel speed (≤ 2 rpm) and 500 ms persistence. The servo's apply/release angles are starting values and require safe mechanical calibration.

### 3. Traction Control (TCS)
Wheel speed is estimated from Hall-sensor pulse timing. The median of the four wheel-speed estimates is used as the reference. Maximum-wheel slip ≥ 0.15 for 100 ms requests reduced shared motor PWM. The request clears after slip remains ≤ 0.08 for 300 ms.

### 4. Anti-lock Braking System (ABS)
While the brake input is active, a wheel speed below 50% of the median for 100 ms creates a wheel-lock suspicion state. The controller requests modulation using one shared servo. This is a simplified heuristic and cannot independently control each wheel brake.

## Prototype architecture

- Inputs: left/right ultrasonic distance, MPU6050 acceleration/orientation, four Hall pulse streams, brake/drive controls and emergency-stop status.
- Processing: ESP32 sensor acquisition, wheel-speed estimation, safety-condition checks and timing/persistence logic.
- Outputs: left/right motor-group requests, shared servo-brake request, OLED/status display, LED and buzzer.
- Independent safety: the physical emergency-stop switch must interrupt motor power separately from software control.

## Known limitations

- Two BTS7960 modules drive four motors as two groups (left and right).
- Two magnets per wheel provide limited low-speed pulse resolution.
- The MPU6050 static incline estimate requires axis and offset calibration and filtering.
- Ultrasonic range depends on target angle, beam pattern, timing and environment.
- Servo travel and actual brake force are not established until the linkage is calibrated and measured.
- The prototype is not automotive-grade, road-approved or certified.
- The report labels response curves as expected behaviour and worked examples as calculated illustrations, not recorded measurements.
