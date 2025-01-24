```ini
## Seitlicher Lüfter (Umluft)
[fan_generic umluft]
pin: PA8
shutdown_speed: 0.0
cycle_time: 0.100
hardware_pwm: false
kick_start_time: 0.100
off_below: 0.0

## Abluft-Lüfter
[fan_generic abluft]
pin:PC9
shutdown_speed: 0.0
cycle_time: 0.100
hardware_pwm: false
kick_start_time: 0.100
off_below: 0.0

[temperature_fan baumraumabluft] #With this setting, the exhaust air fan can be activated automatically when a certain room temperature is reached.
pin: PC9
max_power: 1
hardware_pwm: false
off_below:.1
sensor_type: NTC 100K MGB18-104F39050L32
sensor_pin: PA1
control: pid
pid_kp: 60
pid_ki: 1
pid_kd: 900
pid_deriv_time: 120
min_temp: 0
max_temp: 90
target_temp: 50.0
max_speed: 1
min_speed: 0.0
gcode_id: chamber

## Hotend Lüfter
[heater_fan hotend_fan]
pin: MKS_THR:gpio1
max_power: 1.0
kick_start_time: 0.5
heater: extruder
heater_temp: 50.0
fan_speed: 1.0
off_below: 0

## Hotend Lüfter 2
[heater_fan hotend_fan2]
pin: MKS_THR:gpio20
max_power: 1.0
kick_start_time: 0.5
heater: extruder
heater_temp: 50.0
fan_speed: 1.0
off_below: 0

## Mainboard-Lüfter
[heater_fan Mainboardlüfter]
pin: PC4
max_power: 1.0
kick_start_time: 0.5
heater: extruder
heater_temp: 10.0
fan_speed: 1.0
off_below: 0

## Bauteil-Kühlung
[fan_generic bauteillüfter]
pin: MKS_THR:gpio2
shutdown_speed: 0.0
cycle_time: 0.100
hardware_pwm: false
kick_start_time: 0.100
off_below: 0.0
```

## [fan_generic umluft] Abschnitt

### 1. Seitlicher Umluft-Lüfter
- **`pin: PA8`**  
  Der Pin, über den der seitliche Umluft-Lüfter angeschlossen ist. In diesem Fall ist es **PA8**.

- **`shutdown_speed: 0.0`**  
  Gibt die Geschwindigkeit an, auf die der Lüfter heruntergefahren wird, wenn er abgeschaltet wird. Ein Wert von **0.0** bedeutet, dass der Lüfter sofort gestoppt wird.

- **`cycle_time: 0.100`**  
  Die Zeit (in Sekunden), die für einen vollständigen Betriebszyklus des Lüfters erforderlich ist. Hier beträgt die Zykluszeit **0.100 Sekunden**.

- **`hardware_pwm: false`**  
  Gibt an, ob der Lüfter die Hardware-PWM zur Steuerung der Geschwindigkeit verwendet. Da es auf **false** gesetzt ist, wird eine Software-PWM verwendet.

- **`kick_start_time: 0.100`**  
  Die Zeit, die benötigt wird, um den Lüfter zu starten. Hier auf **0.100 Sekunden** gesetzt.

- **`off_below: 0.0`**  
  Der Lüfter wird ausgeschaltet, wenn die Temperatur unter diesem Wert fällt. Hier auf **0.0°C** gesetzt.

---

## [fan_generic abluft] Abschnitt

### 2. Abluft-Lüfter
- **`pin: PC9`**  
  Der Pin, über den der Abluft-Lüfter angeschlossen ist. In diesem Fall ist es **PC9**.

- **`shutdown_speed: 0.0`**  
  Die Geschwindigkeit, mit der der Lüfter abgeschaltet wird. Ein Wert von **0.0** bedeutet sofortiges Ausschalten.

- **`cycle_time: 0.100`**  
  Die Zeit für einen vollständigen Lüfterzyklus. Hier auf **0.100 Sekunden** gesetzt.

- **`hardware_pwm: false`**  
  Das Steuerungssystem des Lüfters nutzt keine Hardware-PWM, sondern Software-PWM.

- **`kick_start_time: 0.100`**  
  Die Zeit, die benötigt wird, um den Lüfter zu starten. Hier **0.100 Sekunden**.

- **`off_below: 0.0`**  
  Der Lüfter wird ausgeschaltet, wenn die Temperatur unter diesem Wert fällt. In diesem Fall **0.0°C**.

---

## [temperature_fan baumraumabluft] Abschnitt

### 3. Temperaturgesteuerter Abluft-Lüfter
- **`pin: PC9`**  
  Der Pin, über den der Temperatur-gesteuerte Abluft-Lüfter angeschlossen ist.

- **`max_power: 1`**  
  Die maximale Heizleistung des Lüfters, in diesem Fall auf **1** gesetzt (volle Leistung).

- **`hardware_pwm: false`**  
  Der Lüfter verwendet keine Hardware-PWM zur Steuerung, sondern Software-PWM.

- **`off_below: .1`**  
  Der Lüfter wird ausgeschaltet, wenn die Temperatur unter **0.1°C** fällt.

- **`sensor_type: NTC 100K MGB18-104F39050L32`**  
  Der Temperatursensor, der zur Steuerung des Lüfters verwendet wird, ein **NTC 100K MGB18-104F39050L32** Thermistor.

- **`sensor_pin: PA1`**  
  Der Pin, an dem der Temperatursensor angeschlossen ist.

- **`control: pid`**  
  Der Lüfter wird mit einem PID-Regler gesteuert.

- **`pid_kp: 60`**  
  Der Proportionalwert (Kp) für den PID-Regler.

- **`pid_ki: 1`**  
  Der Integralwert (Ki) für den PID-Regler.

- **`pid_kd: 900`**  
  Der Differentialwert (Kd) für den PID-Regler.

- **`pid_deriv_time: 120`**  
  Die Zeit, die für die Berechnung des PID-Differentialterms verwendet wird.

- **`min_temp: 0`**  
  Die minimale Temperatur, bei der der Lüfter aktiv wird. Hier auf **0°C** gesetzt.

- **`max_temp: 90`**  
  Die maximale Temperatur, bei der der Lüfter aktiv bleibt. Hier auf **90°C** gesetzt.

- **`target_temp: 50.0`**  
  Die Zieltemperatur, bei der der Lüfter aktiviert wird, wenn sie erreicht wird.

- **`max_speed: 1`**  
  Die maximale Geschwindigkeit des Lüfters, die hier auf **1** gesetzt ist (volle Geschwindigkeit).

- **`min_speed: 0.0`**  
  Die minimale Geschwindigkeit des Lüfters, hier auf **0.0** (gestoppt) gesetzt.

- **`gcode_id: chamber`**  
  Ein ID-Tag, das in G-Code verwendet werden kann, um diesen Lüfter zu identifizieren.

---

## [heater_fan hotend_fan] Abschnitt

### 4. Hotend-Lüfter
- **`pin: MKS_THR:gpio1`**  
  Der Pin, über den der Hotend-Lüfter gesteuert wird.

- **`max_power: 1.0`**  
  Die maximale Heizleistung des Lüfters.

- **`kick_start_time: 0.5`**  
  Die Startzeit des Lüfters. Hier auf **0.5 Sekunden** gesetzt.

- **`heater: extruder`**  
  Der Lüfter ist an den Extruder-Heizer gekoppelt.

- **`heater_temp: 50.0`**  
  Der Lüfter wird aktiviert, wenn der Extruder eine Temperatur von **50°C** erreicht.

- **`fan_speed: 1.0`**  
  Die Lüftergeschwindigkeit, auf **100%** gesetzt.

- **`off_below: 0`**  
  Der Lüfter wird ausgeschaltet, wenn der Extruder unter **0°C** fällt.

---

## [heater_fan hotend_fan2] Abschnitt

### 5. Hotend-Lüfter 2
- **`pin: MKS_THR:gpio20`**  
  Der Pin für den zweiten Hotend-Lüfter.

- **`max_power: 1.0`**  
  Maximale Leistung des Lüfters.

- **`kick_start_time: 0.5`**  
  Die Startzeit des Lüfters.

- **`heater: extruder`**  
  Der Lüfter wird durch den Extruder-Heizer gesteuert.

- **`heater_temp: 50.0`**  
  Der Lüfter wird bei einer Extrudertemperatur von **50°C** aktiviert.

- **`fan_speed: 1.0`**  
  Lüftergeschwindigkeit auf **100%** gesetzt.

- **`off_below: 0`**  
  Der Lüfter wird bei Temperaturen unter **0°C** abgeschaltet.

---

## [heater_fan Mainboardlüfter] Abschnitt

### 6. Mainboard-Lüfter
- **`pin: PC4`**  
  Der Pin für den Mainboard-Lüfter.

- **`max_power: 1.0`**  
  Maximale Heizleistung des Lüfters.

- **`kick_start_time: 0.5`**  
  Startzeit des Lüfters.

- **`heater: extruder`**  
  Der Lüfter wird durch den Extruder-Heizer gesteuert.

- **`heater_temp: 10.0`**  
  Der Lüfter wird bei einer Extrudertemperatur von **10°C** aktiviert.

- **`fan_speed: 1.0`**  
  Die Lüftergeschwindigkeit ist auf **100%** gesetzt.

- **`off_below: 0`**  
  Der Lüfter wird bei Temperaturen unter **0°C** abgeschaltet.

---

## [fan_generic bauteillüfter] Abschnitt

### 7. Bauteil-Kühlung
- **`pin: MKS_THR:gpio2`**  
  Der Pin, über den der Bauteil-Kühl-Lüfter angeschlossen ist.

- **`shutdown_speed: 0.0`**  
  Geschwindigkeit des Lüfters beim Abschalten.

- **`cycle_time: 0.100`**  
  Zykluszeit des Lüfters.

- **`hardware_pwm: false`**  
  Der Lüfter verwendet Software-PWM statt Hardware-PWM.

- **`kick_start_time: 0.100`**  
  Startzeit des Lüfters.

- **`off_below: 0.0`**  
  Der Lüfter wird ausgeschaltet, wenn die Temperatur unter **0.0°C** fällt.
