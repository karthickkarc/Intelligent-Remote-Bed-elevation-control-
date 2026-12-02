Intelligent Remote Bed Elevation Control
ESP32 + Wokwi + MQTT simulation of a smart hospital bed with smooth servo movement, safety constraints, preset positions, and automatic adjustment from a simulated patient condition. Not a medical device; simulation only. No physical hardware has been tested.
1. Overview & problem statement
Manually cranking or abruptly motorising a hospital bed is slow and unsafe. This project simulates a remotely controlled bed whose backrest (0–90°) moves gradually, obeys safety limits, and can be commanded from a web dashboard, local buttons, a potentiometer, or an automatic mode.
2. Objectives
Remote control over MQTT · smooth, rate-limited motion · presets (10° / 45° / 90°) · automatic response to simulated conditions · emergency priority · local control that survives network loss · clear OLED/LED/buzzer feedback.
3. System architecture
Browser dashboard ⇄ MQTT broker (HiveMQ public) ⇄ ESP32 (Wokwi) → SG90 servo
                                                    ↑ buttons, pot     → OLED, LEDs, buzzer
Dashboard → cmd/* topics; ESP32 → status (JSON) and online (last-will). See dashboard/README.md.
4. Hardware
ESP32 DevKit V1, SG90 servo, SSD1306 0.96" I2C OLED, 3 push buttons, potentiometer, buzzer, green LED, red LED, 2×220 Ω resistors.
Component
GPIO
Servo signal
18
OLED SDA / SCL
21 / 22
Sleeping / Breathing / Emergency buttons
25 / 26 / 27 (to GND, internal pull-up)
Green LED / Red LED (via 220 Ω)
14 / 13
Buzzer
12
Potentiometer
34
Servo V+ on VIN, OLED and pot on 3V3. Power limitation: see docs/working_principle.md (use a separate 5 V supply on real hardware).
�
5. Control modes & safety
Mode
Angle
Notes
Manual (slider / pot)
0–90
invalid values rejected
Sleeping
10°
button or dashboard
Breathing support
45°
button or dashboard
Emergency
90°
red LED + buzzer; overrides all
Auto
by condition
Normal: hold · Breathing difficulty: 45° · Emergency: 90° + alert
Safety: angle limits 0–90, max step per move (MAX_STEP_DEG), configurable speed, input validation, emergency priority, blocked conflicting commands, repeated commands ignored, buzzer silent during ordinary movement. Details: docs/working_principle.md.
6. Installation & running the simulation
Open https://wokwi.com, create a new ESP32 project.
Replace the contents of diagram.json with wokwi/diagram.json; add/replace bed_elevation.ino (copy as the main sketch) and config.h; paste libraries.txt.
Edit BED_ID in config.h to something unique.
Click ▶. The ESP32 joins the simulated Wokwi-GUEST WiFi and connects to broker.hivemq.com:1883.
Open dashboard/index.html, enter the same Bed ID, click Apply. Badges should show Broker: connected and ESP32: online.
(wokwi.toml is only for the VS Code extension/CLI after building with arduino-cli. For Arduino IDE, put the sketch in a folder named bed_elevation.)
7. Configuring MQTT credentials
The default public broker needs no credentials. To use a broker with a login, create wokwi/config_private.h containing #define MQTT_USER "…" and #define MQTT_KEY "…" (git-ignored) and change MQTT_HOST in config.h. Adafruit IO needs different topic names (see dashboard/README.md). Never commit keys.
8. Test cases (expected behaviour; run them yourself and record results)
#
Action
Expected
1
Start
bed 0°, green LED on, OLED shows status
2
Sleeping
gradual move to 10°
3
Breathing
gradual move to 45°
4
Emergency
gradual move to 90°, red LED + buzzer
5
Slider / pot
servo follows without jumps
6
Auto ON, condition → Breathing / Emergency
45° / 90° (+ alert) automatically
7
Publish 120, -5, abc to cmd/angle; press presets during emergency
rejected, short beep, OLED message; emergency keeps priority
8
Set invalid MQTT_HOST (or block the broker)
OLED NO MQTT; buttons/pot/servo/LEDs still work; dashboard shows device offline
Test 7 invalid values can't be typed into the dashboard slider (it is bounded); use any MQTT client (e.g. HiveMQ web client) on bedctl/<id>/cmd/angle.
9. Screenshots
Add your own captures to docs/ (not included because they must come from a real run):
docs/wokwi_simulation.png – running Wokwi project with servo visible
docs/dashboard_preview.png – dashboard connected to the running simulation
10. Limitations
Simulation only; simulated patient values; public broker is unauthenticated and shared; MQTT connect attempts can block ~2 s; no persistent state; no real sensors; not certified for medical use.
11. Future improvements
Authenticated TLS MQTT, real sensors (SpO₂/heart rate with proper validation), limit switches and current sensing, dual-actuator bed with footrest, OTA updates, data logging, user roles.
