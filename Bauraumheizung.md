```ini
[heater_generic baumraumheizung]
heater_pin: PB10
max_power: 1.0
sensor_type: NTC 100K MGB18-104F39050L32
sensor_pin: PA1
control: watermark
max_delta: 1.0
pid_kp: 63.418 
pid_ki: 1.342 
pid_kd: 749.125

min_temp: -100
max_temp: 65

[verify_heater bauraumheizung]
max_error: 300
check_gain_time: 480
hysteresis: 5
heating_gain: 1
```

## [heater_generic baumraumheizung] Abschnitt

### 1. Bauraumheizung-Konfiguration
- **`heater_pin: PB10`**  
  Gibt den Pin an, über den die Heizung des Bauraums gesteuert wird, um die Heizung zu aktivieren.

- **`max_power: 1.0`**  
  Definiert die maximale Heizleistung der Bauraumheizung. Ein Wert von **1.0** bedeutet, dass die Heizung mit voller Leistung betrieben wird.

- **`sensor_type: NTC 100K MGB18-104F39050L32`**  
  Definiert den Typ des Temperatursensors für die Bauraumheizung. Hier handelt es sich um einen **NTC 100K Thermistor** vom Typ **MGB18-104F39050L32**.

- **`sensor_pin: PA1`**  
  Der Pin, über den der Temperatursensor der Bauraumheizung angeschlossen ist.

- **`control: watermark`**  
  Der Steueralgorithmus für die Bauraumheizung. **`watermark`** bedeutet, dass eine Steuerung basierend auf dem Wasserstands-Modus verwendet wird.

- **`max_delta: 1.0`**  
  Die maximal erlaubte Temperaturabweichung (in Grad Celsius) zwischen dem Sollwert und dem gemessenen Wert. Wenn die Differenz größer als **1.0°C** wird, wird eine Warnung ausgelöst.

- **`pid_kp: 63.418`**  
  Der **Proportionalwert (Kp)** für den PID-Regler der Bauraumheizung. Dieser steuert, wie stark die Temperaturkorrektur basierend auf der Temperaturdifferenz durchgeführt wird.

- **`pid_ki: 1.342`**  
  Der **Integralwert (Ki)** für den PID-Regler. Dieser steuert, wie viel Korrektur auf Grundlage der kumulierten Temperaturabweichung über die Zeit durchgeführt wird.

- **`pid_kd: 749.125`**  
  Der **Differentialwert (Kd)** für den PID-Regler. Dieser steuert, wie stark auf plötzliche Änderungen der Temperaturabweichung reagiert wird.

- **`min_temp: -100`**  
  Die minimale Temperatur für die Bauraumheizung. Hier auf **-100°C** gesetzt, was bedeutet, dass theoretisch auch negative Temperaturen akzeptiert werden, jedoch wird diese Grenze in der Praxis nicht erreicht.

- **`max_temp: 65`**  
  Die maximale Temperatur für die Bauraumheizung. Hier auf **65°C** gesetzt, was eine häufige Obergrenze für Bauraumheizungen in 3D-Druckern darstellt.

---

## [verify_heater bauraumheizung] Abschnitt

### 1. Verifikation der Bauraumheizung
- **`max_error: 300`**  
  Der maximale erlaubte Fehler in der Temperaturmessung. Wenn der Fehler diesen Wert überschreitet, wird eine Warnung oder ein Fehler ausgelöst.

- **`check_gain_time: 480`**  
  Die Zeit, in Sekunden, die der Temperaturprüfmechanismus wartet, um die Änderung der Temperatur zu überprüfen. Hier auf **480 Sekunden** gesetzt.

- **`hysteresis: 5`**  
  Der **Hysterese-Wert**, der bestimmt, wie weit die Temperaturabweichung gehen darf, bevor der Regler eine Änderung vornimmt. Ein Wert von **5°C** bedeutet, dass der Regler erst nach einer Temperaturänderung von 5°C aktiv wird.

- **`heating_gain: 1`**  
  Der Verstärkungsfaktor für die Heizkontrolle der Bauraumheizung. Ein Wert von **1** bedeutet, dass die Heizleistung proportional zur Temperaturdifferenz eingestellt wird.
