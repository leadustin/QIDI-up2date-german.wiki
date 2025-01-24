```ini
[stepper_x]
step_pin: PB4
dir_pin: PB3
enable_pin: !PB5
microsteps: 16
rotation_distance: 39.94
full_steps_per_rotation: 200  #set to 400 for 0.9 degree stepper
endstop_pin: tmc2209_stepper_x:virtual_endstop
position_min: -7
position_endstop: -7
position_max: 325
homing_speed: 40
homing_retract_dist: 0
homing_positive_dir: False
step_pulse_duration: 0.000002

[tmc2209 stepper_x]
uart_pin: PD2
run_current: 1.07
interpolate: True
stealthchop_threshold: 0
diag_pin: ^PB8
driver_SGTHRS: 85
```

## [stepper_x] Abschnitt

### 1. Stepper X-Konfiguration
- **`step_pin: PB4`**  
  Gibt den Pin an, über den der Steppermotor für die X-Achse gesteuert wird, um Schritte auszuführen.

- **`dir_pin: PB3`**  
  Bestimmt den Pin, der die Drehrichtung des Steppermotors für die X-Achse steuert.

- **`enable_pin: !PB5`**  
  Legt den Pin fest, über den der Steppermotor aktiviert oder deaktiviert wird.  
  Das **`!`** vor dem Pin bedeutet, dass der Motor aktiviert wird, wenn der Pin auf LOW (0 V) gesetzt wird.

- **`microsteps: 16`**  
  Gibt an, wie viele Mikro-Schritte der Motor pro vollen Schritt ausführt.

- **`rotation_distance: 39.94`**  
  Definiert die Entfernung (in mm), die die X-Achse pro vollständiger Umdrehung des Motors bewegt.

- **`full_steps_per_rotation: 200`**  
  Gibt die Anzahl der vollen Schritte pro Umdrehung des Motors an. Bei einem Motor mit einem Winkel von 1,8 Grad sind es 200 Schritte pro Umdrehung. Für einen 0,9 Grad Motor wären es 400 Schritte pro Umdrehung.

- **`endstop_pin: tmc2209_stepper_x:virtual_endstop`**  
  Gibt den Endstopp-Pin für die X-Achse an. Der virtuelle Endstopp wird über den Treiber definiert.

- **`position_min: -7`**  
  Definiert die minimale Position der X-Achse, hier auf **-7 mm** gesetzt.

- **`position_endstop: -7`**  
  Setzt die Position des Endstops, hier ebenfalls auf **-7 mm**.

- **`position_max: 325`**  
  Definiert die maximale Position der X-Achse, hier auf **325 mm** gesetzt.

- **`homing_speed: 40`**  
  Die Geschwindigkeit, mit der die X-Achse bei der Referenzierung (Homing) bewegt wird, in mm/s.

- **`homing_retract_dist: 0`**  
  Die Rückzugsdistanz der X-Achse nach der Homing-Prozedur, hier auf **0 mm** gesetzt.

- **`homing_positive_dir: False`**  
  Bestimmt die Richtung der X-Achse während des Homing. **`False`** bedeutet, dass die X-Achse in die negative Richtung fährt.

- **`step_pulse_duration: 0.000002`**  
  Die Dauer des Step-Pulses in Sekunden, hier auf **0.000002 Sekunden** gesetzt.

---

## [tmc2209 stepper_x] Abschnitt

### 1. TMC2209 Treiber-Konfiguration für Stepper X
- **`uart_pin: PD2`**  
  Der UART-Pin, über den der TMC2209 Steppertreiber kommuniziert. In diesem Fall wird **`PD2`** verwendet.

- **`run_current: 1.07`**  
  Die Laufstromstärke, mit der der Steppermotor betrieben wird, hier auf **1.07 A** gesetzt.

- **`interpolate: True`**  
  Aktiviert die Interpolation von Mikroschritten, was bedeutet, dass der Treiber zusätzliche Schritte zwischen den regulären Mikroschritten erzeugen kann, um die Bewegung zu glätten.

- **`stealthchop_threshold: 0`**  
  Der Schwellenwert für den StealthChop-Modus, der verwendet wird, um den Motorbetrieb leiser zu machen. Ein Wert von **0** bedeutet, dass StealthChop immer aktiviert ist.

- **`diag_pin: ^PB8`**  
  Der Diagnosestecker, der für das Überwachen von Fehlern oder Ausfällen verwendet wird. Das **`^`** bedeutet, dass der Pin aktiv wird, wenn er auf HIGH (3.3 V) gesetzt wird.

- **`driver_SGTHRS: 85`**  
  Der Wert für den Spannungsschwellenwert des Treibers, hier auf **85** gesetzt, was die Empfindlichkeit für Überstromschutz und andere Schutzmechanismen festlegt.
