```ini
[adxl345]
cs_pin: MKS_THR:gpio13
spi_software_sclk_pin: MKS_THR:gpio14
spi_software_mosi_pin: MKS_THR:gpio15
spi_software_miso_pin: MKS_THR:gpio12
axes_map: -x, z, -y

[resonance_tester]
accel_chip: adxl345
probe_points:
    160, 160, 10  # an example
```
## [adxl345] Abschnitt

### 1. Beschleunigungssensor (ADXL345)
- **`cs_pin: MKS_THR:gpio13`**  
  Der Chip-Select-Pin (CS) für den ADXL345 Beschleunigungssensor. Dieser Pin wird verwendet, um den Sensor über SPI zu aktivieren.

- **`spi_software_sclk_pin: MKS_THR:gpio14`**  
  Der Pin für die SPI-Taktleitung (SCLK), die für die Kommunikation mit dem ADXL345 über SPI verwendet wird.

- **`spi_software_mosi_pin: MKS_THR:gpio15`**  
  Der Pin für die SPI-MOSI-Leitung (Master Out Slave In), die die Daten an den ADXL345 sendet.

- **`spi_software_miso_pin: MKS_THR:gpio12`**  
  Der Pin für die SPI-MISO-Leitung (Master In Slave Out), über die die Daten vom ADXL345 zurück an den Mikrocontroller gesendet werden.

- **`axes_map: -x, z, -y`**  
  Die Achsenbelegung für den ADXL345. Hier wird die **X-Achse** umgekehrt (negiert), während die **Z-Achse** normal bleibt und die **Y-Achse** ebenfalls umgekehrt (negiert) ist. Diese Belegung beeinflusst, wie die Beschleunigungswerte für jede Achse interpretiert werden.

---

## [resonance_tester] Abschnitt

### 2. Resonanztest (Mit ADXL345)
- **`accel_chip: adxl345`**  
  Der beschleunigungssensor, der für den Resonanztest verwendet wird. In diesem Fall ist es der **ADXL345**.

- **`probe_points:`**  
  Dies gibt die Positionen an, an denen der Resonanztest durchgeführt werden soll. Jede Zeile enthält die **X-, Y- und Z-Koordinaten** eines Messpunkts.  
    - Beispiel: **`160, 160, 10`** bedeutet, dass der Test an der Position **X = 160 mm**, **Y = 160 mm** und **Z = 10 mm** durchgeführt wird.

