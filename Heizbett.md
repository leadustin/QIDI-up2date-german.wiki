```ini
[heater_bed]
heater_pin: PC8
sensor_type: NTC 100K MGB18-104F39050L32
sensor_pin: PA0
max_power: 1.0
control: pid
pid_kp: 71.039
pid_ki: 2.223
pid_kd: 567.421
min_temp: -100
max_temp: 125

[verify_heater heater_bed]
max_error: 200
check_gain_time: 60
hysteresis: 5
heating_gain: 1	
```

## [heater_bed] Abschnitt

### 1. Heizbett-Konfiguration
- **`heater_pin: PC8`**  
  Gibt den Pin an, über den das Heizbett gesteuert wird, um die Heizung zu aktivieren.

- **`sensor_type: NTC 100K MGB18-104F39050L32`**  
  Definiert den Typ des Temperatursensors, der für das Heizbett verwendet wird. In diesem Fall handelt es sich um einen NTC 100K Thermistor vom Typ **MGB18-104F39050L32**.

- **`sensor_pin: PA0`**  
  Der Pin, über den der Temperatursensor des Heizbetts angeschlossen ist.

- **`max_power: 1.0`**  
  Definiert die maximale Heizleistung des Heizbetts. Ein Wert von **1.0** bedeutet, dass das Heizbett mit voller Leistung betrieben wird.

- **`control: pid`**  
  Bestimmt den Steueralgorithmus, der zur Regelung der Heizbett-Temperatur verwendet wird. **`pid`** bedeutet, dass der PID-Regler verwendet wird.

- **`pid_kp: 71.039`**  
  Der **Proportionalwert (Kp)** für den PID-Regler. Er steuert, wie stark die Temperaturkorrektur basierend auf der Temperaturdifferenz durchgeführt wird.

- **`pid_ki: 2.223`**  
  Der **Integralwert (Ki)** für den PID-Regler. Er steuert, wie viel Korrektur auf Grundlage der kumulierten Temperaturabweichung über die Zeit durchgeführt wird.

- **`pid_kd: 567.421`**  
  Der **Differentialwert (Kd)** für den PID-Regler. Er steuert, wie stark auf plötzliche Änderungen der Temperaturabweichung reagiert wird.

- **`min_temp: -100`**  
  Die minimale Temperatur, die für das Heizbett zulässig ist, hier auf **-100°C** gesetzt.

- **`max_temp: 125`**  
  Die maximale Temperatur, die für das Heizbett zulässig ist, hier auf **125°C** gesetzt.

---

## [verify_heater heater_bed] Abschnitt

### 1. Verifikation des Heizbetts
- **`max_error: 200`**  
  Der maximale erlaubte Fehler in der Temperaturmessung. Wenn der Fehler diesen Wert überschreitet, wird eine Warnung oder ein Fehler ausgelöst.

- **`check_gain_time: 60`**  
  Die Zeit, in Sekunden, die der Temperaturprüfmechanismus wartet, um die Änderung der Temperatur zu überprüfen, hier auf **60 Sekunden** gesetzt.

- **`hysteresis: 5`**  
  Der **Hysterese-Wert**, der bestimmt, wie weit die Temperaturabweichung gehen darf, bevor der Regler eine Änderung vornimmt. Ein Wert von **5°C** bedeutet, dass der Regler erst nach einer Temperaturänderung von 5°C aktiv wird.

- **`heating_gain: 1`**  
  Der Verstärkungsfaktor für die Heizkontrolle. Ein Wert von **1** bedeutet, dass die Heizleistung proportional zur Temperaturdifferenz eingestellt wird.
