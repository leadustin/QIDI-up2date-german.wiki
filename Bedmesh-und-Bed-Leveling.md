```ini
[bed_mesh]
speed: 150               #Geschwindigkeit
horizontal_move_z: 10    #Hoehe Z-Achse
mesh_min: 25,10          #Minimale Position des Erfassungspunktes
mesh_max: 315,315        #Maximale Position des Erfassungspunktes
probe_count: 9,9         #Anzahl Messpunkte - 6x6 - 7x7 etc.
algorithm: bicubic
bicubic_tension: 0.2
mesh_pps: 5, 5

[probe] #Nur mit Anäherungssensor
pin: ^!MKS_THR:gpio21
x_offset: 28
y_offset: 4.4
#z_offset: 0.0
speed: 5
samples: 2
samples_result: average
sample_retract_dist: 3.0
samples_tolerance: 0.08
samples_tolerance_retries:3

#Auskommentieren wenn ein BL-Touch benutzt wird. Die Sektion [probe] dann auskommentieren.
#[bltouch]
#sensor_pin:^MKS_THR:gpio21
#control_pin:MKS_THR:gpio11
#stow_on_each_sample: False
#x_offset: 28
#y_offset: 4.4
#z_offset: 0.0
#speed: 5
#samples: 2
#samples_result: average
#sample_retract_dist: 3.0
#samples_tolerance: 0.08
#samples_tolerance_retries:3

[screws_tilt_adjust]
screw1: 37, 37
screw1_name: Schraube vorne links
screw2: 293, 37
screw2_name: Schraube vorne rechts
screw3: 293, 293
screw3_name: Schraube hinten rechts
screw4: 37, 293
screw4_name: Schraube hinten links
horizontal_move_z: 8
speed: 300
screw_thread: CCW-M4
```
## [bed_mesh] Abschnitt

### 1. Bett-Mesh (Automatische Bett-Nivellierung)
- **`speed: 150`**  
  Die Geschwindigkeit, mit der das Bett vermessen wird. Der Wert ist in mm/min angegeben.

- **`horizontal_move_z: 10`**  
  Die Höhe (in mm) der Z-Achse während der horizontalen Bewegung zwischen den Messpunkten.

- **`mesh_min: 25,10`**  
  Die minimale Position des ersten Erfassungspunktes des Meshs. Hier bei **X = 25 mm** und **Y = 10 mm**.

- **`mesh_max: 315,315`**  
  Die maximale Position des letzten Erfassungspunktes des Meshs. Hier bei **X = 315 mm** und **Y = 315 mm**.

- **`probe_count: 9,9`**  
  Die Anzahl der Messpunkte, die für das Mesh verwendet werden. Hier wird ein **9x9** Raster verwendet.

- **`algorithm: bicubic`**  
  Der verwendete Algorithmus zur Berechnung der Mesh-Daten. In diesem Fall wird der **bicubic** Algorithmus verwendet, um die Daten zu glätten und eine genauere Anpassung zu erzielen.

- **`bicubic_tension: 0.2`**  
  Ein Parameter, der die Spannung (Glättung) des bicubic-Algorithmus steuert. Ein niedrigerer Wert ergibt eine glattere Anpassung.

- **`mesh_pps: 5, 5`**  
  Die Anzahl der Proben pro Seite, die zur Messung verwendet wird. In diesem Fall wird für jede Achse eine **5x5** Auflösung verwendet.

---

## [probe] Abschnitt

### 2. Probe (Filamentsensor / Z-Sensor)
- **`pin: ^!MKS_THR:gpio21`**  
  Der Pin, über den der Annäherungssensor für die Z-Nivellierung angeschlossen ist. Das **`!`** bedeutet, dass der Pin bei LOW (0 V) aktiv ist. Hier ist es der Pin **MKS_THR:gpio21**.

- **`x_offset: 28`**  
  Der Offset des Sensors in der X-Richtung relativ zur Düse. Hier beträgt der Wert **28 mm**.

- **`y_offset: 4.4`**  
  Der Offset des Sensors in der Y-Richtung relativ zur Düse. Hier beträgt der Wert **4.4 mm**.

- **`speed: 5`**  
  Die Geschwindigkeit (in mm/s), mit der der Sensor während der Messtechnik fährt.

- **`samples: 2`**  
  Die Anzahl der Messungen, die während der Z-Nivellierung durchgeführt werden, um einen Durchschnittswert zu ermitteln.

- **`samples_result: average`**  
  Das Ergebnis der Messung wird als Durchschnitt der **2** Proben berechnet.

- **`sample_retract_dist: 3.0`**  
  Die Distanz (in mm), um die der Extruder nach der Probe zurückgezogen wird, bevor der nächste Messpunkt durchgeführt wird.

- **`samples_tolerance: 0.08`**  
  Die Toleranzgrenze (in mm) für die zulässige Abweichung der Proben. Wenn eine Probe diesen Wert überschreitet, wird sie verworfen und eine neue Probe wird durchgeführt.

- **`samples_tolerance_retries: 3`**  
  Die maximale Anzahl an Versuchen, um eine Probe zu wiederholen, wenn die Toleranz überschritten wird.

---

## [bltouch] Abschnitt (Auskommentiert)

### 3. BL-Touch (Alternativer Z-Sensor)
- Dieser Abschnitt ist auskommentiert, da er nur verwendet werden sollte, wenn ein **BL-Touch**-Sensor anstelle eines Annäherungssensors verwendet wird. Alle Parameter sind vergleichbar mit denen im **[probe]** Abschnitt, werden aber durch den BL-Touch ersetzt.

---

## [screws_tilt_adjust] Abschnitt

### 4. Schraubeneinstellung (Bett-Nivellierung durch Schraubeneinstellung)
- **`screw1: 37, 37`**  
  Die Position der ersten Schraube für die Bett-Nivellierung. In diesem Fall **X = 37 mm** und **Y = 37 mm** (vorne links).

- **`screw1_name: Schraube vorne links`**  
  Der Name der ersten Schraube.

- **`screw2: 293, 37`**  
  Die Position der zweiten Schraube für die Bett-Nivellierung. In diesem Fall **X = 293 mm** und **Y = 37 mm** (vorne rechts).

- **`screw2_name: Schraube vorne rechts`**  
  Der Name der zweiten Schraube.

- **`screw3: 293, 293`**  
  Die Position der dritten Schraube für die Bett-Nivellierung. In diesem Fall **X = 293 mm** und **Y = 293 mm** (hinten rechts).

- **`screw3_name: Schraube hinten rechts`**  
  Der Name der dritten Schraube.

- **`screw4: 37, 293`**  
  Die Position der vierten Schraube für die Bett-Nivellierung. In diesem Fall **X = 37 mm** und **Y = 293 mm** (hinten links).

- **`screw4_name: Schraube hinten links`**  
  Der Name der vierten Schraube.

- **`horizontal_move_z: 8`**  
  Die Höhe (in mm), auf die die Z-Achse während der horizontalen Bewegung für die Schraubeneinstellung angehoben wird.

- **`speed: 300`**  
  Die Geschwindigkeit (in mm/min) der Z-Achse, wenn sie zwischen den Schrauben bewegt wird.

- **`screw_thread: CCW-M4`**  
  Die Art des Gewindes der Schrauben. In diesem Fall handelt es sich um **CCW-M4** (linksgewindete M4-Schrauben).
