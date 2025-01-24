```ini
[filament_switch_sensor fila]
pause_on_runout: True
runout_gcode:
            PAUSE
            SET_FILAMENT_SENSOR SENSOR=fila ENABLE=1
event_delay: 3.0
pause_delay: 0.5
switch_pin: !PC1
```
## [filament_switch_sensor fila] Abschnitt

### 1. Filament-Sensor für den Filamentwechsel
- **`pause_on_runout: True`**  
  Wenn das Filament ausgeht, wird der Druck automatisch pausiert.

- **`runout_gcode:`**  
  GCode, der ausgeführt wird, wenn der Filamentsensor ein Auslaufen des Filaments erkennt.  
  - **`PAUSE`**: Pausiert den Druck.
  - **`SET_FILAMENT_SENSOR SENSOR=fila ENABLE=1`**: Aktiviert den Filamentsensor erneut.

- **`event_delay: 3.0`**  
  Verzögerung in Sekunden, bevor das Ereignis nach dem Erkennen eines Filament-Fehlens ausgeführt wird.

- **`pause_delay: 0.5`**  
  Verzögerung in Sekunden, bevor der Druck tatsächlich pausiert wird, nachdem das Filament-Fehlen erkannt wurde.

- **`switch_pin: !PC1`**  
  Der Pin, über den der Filament-Sensor angeschlossen ist. Das **`!`** vor dem Pin bedeutet, dass der Pin bei LOW (0 V) aktiv wird. Hier ist es der **PC1** Pin.
