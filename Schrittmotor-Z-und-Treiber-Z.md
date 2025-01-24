```ini
[stepper_z]
step_pin: PC10
dir_pin: PA15
enable_pin: !PC11
microsteps: 16
rotation_distance: 8
full_steps_per_rotation: 200
endstop_pin: probe:z_virtual_endstop#!PC3 #for Z-max; endstop have'!' is NO
position_max: 315
position_min: -6
homing_speed: 8
homing_retract_dist: 8.0
second_homing_speed: 8
homing_positive_dir: false
step_pulse_duration: 0.000002

[tmc2209 stepper_z]
uart_pin: PC5
run_current: 0.95
interpolate: True
stealthchop_threshold: 1200
```

## [stepper_z] Abschnitt

### 1. Stepper Z-Konfiguration
- **`step_pin: PC10`**  
  Gibt den Pin an, über den der Steppermotor für die Z-Achse gesteuert wird, um Schritte auszuführen.

- **`dir_pin: PA15`**  
  Bestimmt den Pin, der die Drehrichtung des Steppermotors für die Z-Achse steuert.

- **`enable_pin: !PC11`**  
  Legt den Pin fest, über den der Steppermotor aktiviert oder deaktiviert wird.  
  Das **`!`** vor dem Pin bedeutet, dass der Motor aktiviert wird, wenn der Pin auf LOW (0 V) gesetzt wird.

- **`microsteps: 16`**  
  Gibt an, wie viele Mikro-Schritte der Motor pro vollen Schritt ausführt.

- **`rotation_distance: 8`**  
  Definiert die Entfernung (in mm), die die Z-Achse pro vollständiger Umdrehung des Motors bewegt.

- **`full_steps_per_rotation: 200`**  
  Gibt die Anzahl der vollen Schritte pro Umdrehung des Motors an. Hier auf **200 Schritte** gesetzt (für einen 1,8-Grad-Motor).

- **`endstop_pin: probe:z_virtual_endstop#!PC3`**  
  Der Pin für den Endstopp, der die Position der Z-Achse beim Homing definiert. In diesem Fall handelt es sich um einen virtuellen Endstopp.  
  Das **`!`** bedeutet, dass der Endstopp bei LOW (0 V) aktiviert wird, was einen **Z-max-Endstopp** für das Hochfahren des Druckkopfes festlegt.

- **`position_max: 315`**  
  Definiert die maximale Position der Z-Achse, hier auf **315 mm** gesetzt.

- **`position_min: -6`**  
  Definiert die minimale Position der Z-Achse, hier auf **-6 mm** gesetzt.

- **`homing_speed: 8`**  
  Die Geschwindigkeit, mit der die Z-Achse bei der Referenzierung (Homing) bewegt wird, in mm/s.

- **`homing_retract_dist: 8.0`**  
  Die Rückzugsdistanz der Z-Achse nach der Homing-Prozedur, hier auf **8 mm** gesetzt.

- **`second_homing_speed: 8`**  
  Die Geschwindigkeit für das zweite Homing (nach dem ersten Rückzug) in mm/s. Hier ebenfalls auf **8 mm/s** gesetzt.

- **`homing_positive_dir: false`**  
  Bestimmt die Richtung der Z-Achse während des Homing. **`false`** bedeutet, dass die Z-Achse in die negative Richtung fährt.

- **`step_pulse_duration: 0.000002`**  
  Die Dauer des Step-Pulses in Sekunden, hier auf **0.000002 Sekunden** gesetzt.

---

## [tmc2209 stepper_z] Abschnitt

### 1. TMC2209 Treiber-Konfiguration für Stepper Z
- **`uart_pin: PC5`**  
  Der UART-Pin, über den der TMC2209 Steppertreiber für die Z-Achse kommuniziert. In diesem Fall wird **`PC5`** verwendet.

- **`run_current: 0.95`**  
  Die Laufstromstärke, mit der der Steppermotor betrieben wird, hier auf **0.95 A** gesetzt.

- **`interpolate: True`**  
  Aktiviert die Interpolation von Mikroschritten, was bedeutet, dass der Treiber zusätzliche Schritte zwischen den regulären Mikroschritten erzeugen kann, um die Bewegung zu glätten.

- **`stealthchop_threshold: 1200`**  
  Der Schwellenwert für den StealthChop-Modus, der verwendet wird, um den Motorbetrieb leiser zu machen. Ein Wert von **1200** bedeutet, dass StealthChop ab dieser Geschwindigkeit aktiviert wird.
