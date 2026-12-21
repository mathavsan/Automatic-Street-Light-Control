# Experiment 1: Automatic Street Light Control System using LDR and Arduino (Proteus)
 
## Aim
To design and simulate an Automatic Street Light Control System using an LDR sensor and Arduino in Proteus, and to verify its functionality under varying light conditions.
 
## Apparatus Required
| S.No | Item | Specification / Quantity |
|---|---|---|
| 1 | Simulation software | Proteus Design Suite (ISIS) |
| 2 | Programming software | Arduino IDE |
| 3 | Microcontroller board | Arduino Uno (Proteus Arduino library) – 1 |
| 4 | Light sensor | LDR (Light Dependent Resistor) – 1 |
| 5 | Resistor | 10 kΩ – 1 (voltage divider) |
| 6 | Resistor | 220 Ω – 1 (LED current limit) |
| 7 | LED | 1 (acts as the street light) |
| 8 | Supply | +5 V and Ground (from Arduino) |
 
## Procedure
1. Open Arduino IDE, type the program given below and click **Verify/Compile**.
2. Export the hex file: **Sketch → Export Compiled Binary** (the `.hex` is saved in the sketch folder).
3. Open Proteus ISIS and create a new project.
4. Pick components (press **P**): `ARDUINO UNO`, `LDR`, `RES`, `LED-YELLOW` (or any LED), `GROUND`, `POWER`.
5. Connect the circuit as per the connection table below.
6. Double-click the Arduino, set **Program File** to the exported `.hex` file, click **OK**.
7. Click **Play** to start the simulation.
8. Change the light level on the LDR (use the LDR's light/intensity control in Proteus, or change its resistance value if your Proteus version has no slider).
9. Observe the LED for bright (daylight) and dark (night) conditions and record the readings in the Result table.
 
## Theory
- **LDR:** its resistance is low in bright light and high in darkness.
- **Voltage divider:** LDR (to +5 V) and 10 kΩ (to GND) form a divider. The mid-point voltage is read by Arduino pin A0.
  - Bright → LDR resistance low → A0 voltage high.
  - Dark → LDR resistance high → A0 voltage low.
- **ADC:** Arduino Uno has a 10-bit ADC, so `analogRead()` returns 0–1023 (0–5 V).
- **Control logic:** if the ADC value is below a threshold (dark), the LED (street light) is turned ON; otherwise it is turned OFF.
 
## Circuit Diagram
<img width="500" height="316" alt="image" src="https://github.com/user-attachments/assets/6ff72cf2-2fe2-4e97-a6b2-9aaacb0baadc" />
 
 
**Connections**
| From | To |
|---|---|
| LDR pin 1 | +5 V |
| LDR pin 2 | Arduino A0 and one end of 10 kΩ |
| 10 kΩ other end | GND |
| Arduino D9 | 220 Ω → LED anode |
| LED cathode | GND |
 
## Program
```cpp
// Automatic Street Light Control using LDR and Arduino Uno
 
const int LDR_PIN = A0;      // LDR voltage-divider output
const int LED_PIN = 9;       // Street light (LED)
const int THRESHOLD = 500;   // 0-1023; adjust after testing in simulation
 
void setup() {
  pinMode(LED_PIN, OUTPUT);
  Serial.begin(9600);
}
 
void loop() {
  int ldrValue = analogRead(LDR_PIN);
 
  if (ldrValue < THRESHOLD) {
    digitalWrite(LED_PIN, HIGH);   // Dark -> light ON
  } else {
    digitalWrite(LED_PIN, LOW);    // Bright -> light OFF
  }
 
  Serial.println(ldrValue);        // For Virtual Terminal / Serial Monitor
  delay(200);
}
```
> Note: this logic assumes the LDR is on the +5 V side, as wired above. If you swap the LDR and the 10 kΩ, reverse the `<` condition.
 
## Result
Expected behaviour (to be confirmed from your own simulation):
 
| Light condition | Expected ADC value | Expected LED | Observed (fill in) |
|---|---|---|---|
| Bright (day) | Above threshold (500) | OFF | |
| Dark (night) | Below threshold (500) | ON | |
 
The Automatic Street Light Control System was designed and simulated in Proteus. The LED switched ON in darkness and OFF in bright light, verifying the operation. *(Confirm after running your simulation.)*
 
## Viva Voce
1. **Why is a 10 kΩ resistor used with the LDR?** To form a voltage divider so the changing resistance is converted to a voltage.
2. **What happens to LDR resistance in darkness?** It increases (typically to hundreds of kΩ to MΩ).
3. **What is the resolution of the Arduino Uno ADC?** 10 bits (0–1023).
4. **Why use a 220 Ω resistor with the LED?** To limit the current and protect the LED and the pin.
5. **How can flickering near the threshold be avoided?** By using two thresholds (hysteresis) or a delay.
6. **Which Arduino function reads the sensor?** `analogRead()`.
 
