```ini
[stepper_y]
step_pin: PC14
dir_pin: PC13
enable_pin: !PC15
microsteps: 16
rotation_distance: 39.94
full_steps_per_rotation: 200  #set to 400 for 0.9 degree stepper
endstop_pin: tmc2209_stepper_y:virtual_endstop
position_min: -9.5
position_endstop: -9.5
position_max: 325
homing_speed: 40
homing_retract_dist: 0
homing_positive_dir: False
step_pulse_duration: 0.000002

[tmc2209 stepper_y]
uart_pin: PB9
run_current: 1.07
interpolate: True
stealthchop_threshold: 0
diag_pin: ^PC0
driver_SGTHRS: 97
```
## [stepper_y] Abschnitt

### 1. Stepper Y-Konfiguration
- **`step_pin: PC14`**  
  Gibt den Pin an, über den der Steppermotor für die Y-Achse gesteuert wird, um Schritte auszuführen.

- **`dir_pin: PC13`**  
  Bestimmt den Pin, der die Drehrichtung des Steppermotors für die Y-Achse steuert.

- **`enable_pin: !PC15`**  
  Legt den Pin fest, über den der Steppermotor aktiviert oder deaktiviert wird.  
  Das **`!`** vor dem Pin bedeutet, dass der Motor aktiviert wird, wenn der Pin auf LOW (0 V) gesetzt wird.

- **`microsteps: 16`**  
  Gibt an, wie viele Mikro-Schritte der Motor pro vollen Schritt ausführt.

- **`rotation_distance: 39.94`**  
  Definiert die Entfernung (in mm), die die Y-Achse pro vollständiger Umdrehung des Motors bewegt.

- **`full_steps_per_rotation: 200`**  
  Gibt die Anzahl der vollen Schritte pro Umdrehung des Motors an. Bei einem Motor mit einem Winkel von 1,8 Grad sind es 200 Schritte pro Umdrehung. Für einen 0,9 Grad Motor wären es 400 Schritte pro Umdrehung.

- **`endstop_pin: tmc2209_stepper_y:virtual_endstop`**  
  Gibt den Endstopp-Pin für die Y-Achse an. Der virtuelle Endstopp wird über den Treiber definiert.

- **`position_min: -9.5`**  
  Definiert die minimale Position der Y-Achse, hier auf **-9.5 mm** gesetzt.

- **`position_endstop: -9.5`**  
  Setzt die Position des Endstops, hier ebenfalls auf **-9.5 mm**.

- **`position_max: 325`**  
  Definiert die maximale Position der Y-Achse, hier auf **325 mm** gesetzt.

- **`homing_speed: 40`**  
  Die Geschwindigkeit, mit der die Y-Achse bei der Referenzierung (Homing) bewegt wird, in mm/s.

- **`homing_retract_dist: 0`**  
  Die Rückzugsdistanz der Y-Achse nach der Homing-Prozedur, hier auf **0 mm** gesetzt.

- **`homing_positive_dir: False`**  
  Bestimmt die Richtung der Y-Achse während des Homing. **`False`** bedeutet, dass die Y-Achse in die negative Richtung fährt.

- **`step_pulse_duration: 0.000002`**  
  Die Dauer des Step-Pulses in Sekunden, hier auf **0.000002 Sekunden** gesetzt.

---

## [tmc2209 stepper_y] Abschnitt

### 1. TMC2209 Treiber-Konfiguration für Stepper Y
- **`uart_pin: PB9`**  
  Der UART-Pin, über den der TMC2209 Steppertreiber für die Y-Achse kommuniziert. In diesem Fall wird **`PB9`** verwendet.

- **`run_current: 1.07`**  
  Die Laufstromstärke, mit der der Steppermotor betrieben wird, hier auf **1.07 A** gesetzt.

- **`interpolate: True`**  
  Aktiviert die Interpolation von Mikroschritten, was bedeutet, dass der Treiber zusätzliche Schritte zwischen den regulären Mikroschritten erzeugen kann, um die Bewegung zu glätten.

- **`stealthchop_threshold: 0`**  
  Der Schwellenwert für den StealthChop-Modus, der verwendet wird, um den Motorbetrieb leiser zu machen. Ein Wert von **0** bedeutet, dass StealthChop immer aktiviert ist.

- **`diag_pin: ^PC0`**  
  Der Diagnosestecker, der für das Überwachen von Fehlern oder Ausfällen verwendet wird. Das **`^`** bedeutet, dass der Pin aktiv wird, wenn er auf HIGH (3.3 V) gesetzt wird.

- **`driver_SGTHRS: 97`**  
  Der Wert für den Spannungsschwellenwert des Treibers, hier auf **97** gesetzt, was die Empfindlichkeit für Überstromschutz und andere Schutzmechanismen festlegt.
