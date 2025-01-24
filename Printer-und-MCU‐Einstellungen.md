
```ini
[mcu]
serial: /dev/ttyS0
restart_method: command

[mcu MKS_THR]
serial:/dev/serial/by-id/usb-Klipper_rp2040_55DA4D9503AF5658-if00

[printer]
kinematics:corexy
max_velocity: 600
max_accel: 20000
minimum_cruise_ratio: 0.5
max_z_velocity: 8
max_z_accel: 500
square_corner_velocity: 8
```

## [mcu] Abschnitt

### 1. MCU-Konfiguration
- **`serial: /dev/ttyS0`**  
  Gibt den seriellen Port an, über den der Mikrocontroller des Druckers mit dem Host-Computer kommuniziert. In diesem Fall ist es **`/dev/ttyS0`**.

- **`restart_method: command`**  
  Bestimmt, wie der Mikrocontroller neu gestartet wird. In diesem Fall wird der Neustart über einen **`command`**-Befehl ausgelöst.

---

## [mcu MKS_THR] Abschnitt

### 1. MCU-Konfiguration für MKS-Treiber
- **`serial:/dev/serial/by-id/usb-Klipper_rp2040_55DA4D9503AF5658-if00`**  
  Gibt den seriellen Port des MKS-Treiber-Boards an, das über USB mit dem Host-Computer verbunden ist. Der spezifische USB-Port wird durch den Pfad **`/dev/serial/by-id/...`** angegeben.

---

## [printer] Abschnitt

### 1. Kinematik und Bewegungseinstellungen
- **`kinematics: corexy`**  
  Der Kinematik-Typ des Druckers. **CoreXY** wird verwendet, um die X- und Y-Achsen mit zwei Motoren für präzise und schnelle Bewegungen zu steuern.

- **`max_velocity: 600`**  
  Die maximale Geschwindigkeit, mit der sich der Druckkopf oder die Achsen bewegen können, in **mm/s**. Hier auf **600 mm/s** gesetzt.

- **`max_accel: 20000`**  
  Die maximale Beschleunigung des Druckkopfes, in **mm/s²**. In diesem Fall auf **20000 mm/s²** gesetzt.

- **`minimum_cruise_ratio: 0.5`**  
  Das Mindestverhältnis der Reisegeschwindigkeit zur maximalen Geschwindigkeit. Ein Wert von **0.5** bedeutet, dass die Reisegeschwindigkeit mindestens 50% der maximalen Geschwindigkeit beträgt.

- **`max_z_velocity: 8`**  
  Die maximale Geschwindigkeit der Z-Achse, hier auf **8 mm/s** gesetzt.

- **`max_z_accel: 500`**  
  Die maximale Beschleunigung der Z-Achse, hier auf **500 mm/s²** gesetzt.

- **`square_corner_velocity: 8`**  
  Die Geschwindigkeit, mit der der Druckkopf Ecken durchläuft, ohne die Präzision zu verlieren. Der Wert ist auf **8 mm/s** gesetzt.

