```ini
[temperature_sensor Mainboard]
sensor_type: temperature_host
min_temp: 5
max_temp: 80

[temperature_sensor STM32F402]
sensor_type: temperature_mcu

# RP2040 Kopf
[temperature_sensor Druckkopf]
sensor_type: temperature_mcu
sensor_mcu: MKS_THR
min_temp: 0
max_temp: 80
```

## [temperature_sensor Mainboard] Abschnitt

### 1. Mainboard-Temperatursensor-Konfiguration
- **`sensor_type: temperature_host`**  
  Definiert den Typ des Temperatursensors auf dem Mainboard. In diesem Fall handelt es sich um einen **Host-Temperatursensor**, der die Temperatur des Mainboards überwacht.

- **`min_temp: 5`**  
  Die minimale Temperatur, bei der der Sensor aktiv wird. Hier auf **5°C** gesetzt.

- **`max_temp: 80`**  
  Die maximale Temperatur, bei der der Sensor aktiv bleibt. Hier auf **80°C** gesetzt.

---

## [temperature_sensor STM32F402] Abschnitt

### 1. STM32F402-Temperatursensor-Konfiguration
- **`sensor_type: temperature_mcu`**  
  Definiert den Typ des Temperatursensors für den STM32F402-Mikrocontroller. **`temperature_mcu`** bedeutet, dass der Temperatursensor direkt auf dem Mikrocontroller überwacht wird.

---

## [temperature_sensor Druckkopf] Abschnitt

### 1. Druckkopf-Temperatursensor-Konfiguration
- **`sensor_type: temperature_mcu`**  
  Der Typ des Temperatursensors für den Druckkopf. Wie beim STM32F402 handelt es sich um einen Sensor direkt auf dem Mikrocontroller.

- **`sensor_mcu: MKS_THR`**  
  Gibt den Mikrocontroller an, der den Temperatursensor des Druckkopfes überwacht. Hier ist der Mikrocontroller **MKS_THR** angegeben.

- **`min_temp: 0`**  
  Die minimale Temperatur für den Druckkopf. Hier auf **0°C** gesetzt.

- **`max_temp: 80`**  
  Die maximale Temperatur für den Druckkopf. Hier auf **80°C** gesetzt.
