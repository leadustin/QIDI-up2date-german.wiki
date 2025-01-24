
```ini
[extruder]
step_pin: MKS_THR:gpio5
dir_pin: MKS_THR:gpio4
enable_pin: !MKS_THR:gpio10
rotation_distance: 53.5
gear_ratio: 1628:170
microsteps: 16
full_steps_per_rotation: 200    #200 for 1.8 Grad, 400 for 0.9 Grad
nozzle_diameter: 0.400
filament_diameter: 1.75
min_temp: 0
max_temp: 360
min_extrude_temp: 170
smooth_time: 0.000001
heater_pin: MKS_THR:gpio0
sensor_type: MAX6675
sensor_pin: MKS_THR:gpio17
spi_speed: 100000
spi_software_sclk_pin: MKS_THR:gpio18
spi_software_mosi_pin: MKS_THR:gpio19
spi_software_miso_pin: MKS_THR:gpio16
max_power: 1.0
control: pid  
pid_Kp: 14.734
pid_Ki: 6.549 
pid_Kd: 8.288
pressure_advance: 0.032
pressure_advance_smooth_time: 0.03
max_extrude_cross_section: 500
instantaneous_corner_velocity: 10.000
max_extrude_only_distance: 120.0
max_extrude_only_velocity: 5000
max_extrude_only_accel: 2000
step_pulse_duration: 0.000002

[tmc2209 extruder]
uart_pin: MKS_THR: gpio6
interpolate: True
run_current: 0.714
stealthchop_threshold: 0

[verify_heater extruder]
max_error: 120
check_gain_time: 20
hysteresis: 5
heating_gain: 1
```

## [extruder] Abschnitt

### 1. Extruder-Pins und Steuerung
- **`step_pin: MKS_THR:gpio5`**  
  Gibt den Pin an, über den der Steppermotor des Extruders Schritte ausführt.

- **`dir_pin: MKS_THR:gpio4`**  
  Bestimmt den Pin, der die Drehrichtung des Extruder-Motors steuert.

- **`enable_pin: !MKS_THR:gpio10`**  
  Legt den Pin fest, über den der Extruder aktiviert oder deaktiviert wird.  
  Das **`!`** vor dem Pin bedeutet, dass der Pin aktiv wird, wenn er auf LOW (0 V) gesetzt wird.

### 2. Bewegungs- und Filamentdaten
- **`rotation_distance: 53.5`**  
  Definiert die Entfernung (in mm), die der Extruder bei einer vollständigen Umdrehung des Motors bewegt.

- **`gear_ratio: 1628:170`**  
  Das Verhältnis von Zähnen auf den Zahnrädern im Extrudersystem, das bestimmt, wie viel der Extruder pro Umdrehung des Motors extrudiert.

- **`microsteps: 16`**  
  Gibt an, wie viele Mikro-Schritte der Motor pro vollen Schritt ausführt.

- **`full_steps_per_rotation: 200`**  
  Die Anzahl der vollen Schritte des Motors, die für eine vollständige Umdrehung erforderlich sind.

- **`nozzle_diameter: 0.400`**  
  Der Durchmesser der Düse in mm. In diesem Fall ist die Düse 0.4 mm groß.

- **`filament_diameter: 1.75`**  
  Der Durchmesser des verwendeten Filaments in mm.

### 3. Temperatur und Steuerung
- **`min_temp: 0`**  
  Minimale Temperatur für den Extruder. Hier auf 0 °C gesetzt.

- **`max_temp: 360`**  
  Maximale Temperatur, die der Extruder erreichen kann.

- **`min_extrude_temp: 170`**  
  Minimale Temperatur für das Extrudieren von Filament. Wenn die Temperatur unter diesem Wert liegt, wird das Extrudieren gestoppt.

### 4. Heizung und Sensor
- **`smooth_time: 0.000001`**  
  Glättungszeit für Temperaturveränderungen. Ein sehr kleiner Wert für schnellstmögliche Reaktion.

- **`heater_pin: MKS_THR:gpio0`**  
  Der Pin, über den die Heizpatrone des Extruders gesteuert wird.

- **`sensor_type: MAX6675`**  
  Der verwendete Temperatursensor für den Extruder.

- **`sensor_pin: MKS_THR:gpio17`**  
  Der Pin, an dem der Temperatursensor angeschlossen ist.

- **`spi_speed: 100000`**  
  Die Kommunikationsgeschwindigkeit des SPI-Busses für den Sensor.

- **`spi_software_sclk_pin: MKS_THR:gpio18`**  
  Der Pin, der für das SCK-Signal (Clock) bei der SPI-Kommunikation genutzt wird.

- **`spi_software_mosi_pin: MKS_THR:gpio19`**  
  Der Pin für das MOSI-Signal (Master Out Slave In) bei der SPI-Kommunikation.

- **`spi_software_miso_pin: MKS_THR:gpio16`**  
  Der Pin für das MISO-Signal (Master In Slave Out) bei der SPI-Kommunikation.

### 5. PID-Regelung
- **`max_power: 1.0`**  
  Der maximale Heizungsstrom, der an den Extruder geschickt wird.

- **`control: pid`**  
  Der Extruder verwendet eine PID-Regelung (Proportional, Integral, Derivative), um die Temperatur konstant zu halten.

- **`pid_Kp: 14.734`**  
  Der Proportionalwert für den PID-Regler.

- **`pid_Ki: 6.549`**  
  Der Integrationswert für den PID-Regler.

- **`pid_Kd: 8.288`**  
  Der Derivative-Wert für den PID-Regler.

### 6. Druckparameter
- **`pressure_advance: 0.032`**  
  Der Wert für den "Pressure Advance" (Druck-Vorschub). Dieser Parameter hilft, den Extruder so zu steuern, dass beim schnellen Bewegen des Druckkopfes weniger überschüssiges Material extrudiert wird.

- **`pressure_advance_smooth_time: 0.03`**  
  Die Glättungszeit für den "Pressure Advance". Bestimmt, wie schnell der Druck-Vorschub auf Änderungen reagiert.

- **`max_extrude_cross_section: 500`**  
  Der maximale Querschnitt der extrudierten Menge an Material (in mm²).

- **`instantaneous_corner_velocity: 10.000`**  
  Gibt an, mit welcher Geschwindigkeit Ecken während der Extrusion bezogen werden können.

- **`max_extrude_only_distance: 120.0`**  
  Der maximal zulässige Extrusionsabstand (in mm).

- **`max_extrude_only_velocity: 5000`**  
  Die maximale Extrusionsgeschwindigkeit (in mm/min).

- **`max_extrude_only_accel: 2000`**  
  Die maximale Extrusionsbeschleunigung (in mm/s²).

### 7. Schrittimpulsdauer
- **`step_pulse_duration: 0.000002`**  
  Die Dauer eines einzelnen Schrittimpulses für den Extrudermotor. Ein sehr kleiner Wert, um eine präzise Steuerung der Schritte zu gewährleisten.

---

## [tmc2209 extruder] Abschnitt

### 1. Treiber-Einstellungen
- **`uart_pin: MKS_THR:gpio6`**  
  Der Pin, über den der TMC2209 Treiber für den Extruder kommuniziert.

- **`interpolate: True`**  
  Aktiviert die Interpolation für den Stepper-Motor, was die Genauigkeit bei niedrigeren Geschwindigkeiten verbessert.

- **`run_current: 0.714`**  
  Der Stromwert, den der Treiber für den Extruder-Motor verwenden soll. Ein Wert von 0.714 A.

- **`stealthchop_threshold: 0`**  
  Der Schwellenwert für den StealthChop-Modus. Hier auf 0 gesetzt, was bedeutet, dass StealthChop deaktiviert ist.

---

## [verify_heater extruder] Abschnitt

### 1. Heater-Überprüfung
- **`max_error: 120`**  
  Der maximal zulässige Fehlerwert für die Temperaturmessung des Extruders.

- **`check_gain_time: 20`**  
  Die Zeit (in Sekunden), die für die Überprüfung der Temperaturmessung verwendet wird.

- **`hysteresis: 5`**  
  Der Hysterese-Wert für die Temperaturregelung, der den Unterschied zwischen den Grenzwerten für Ein- und Ausschalten angibt.

- **`heating_gain: 1`**  
  Der Verstärkungswert für die Heizungsregelung.
