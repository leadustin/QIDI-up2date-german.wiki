```ini
[output_pin pwc]
pin: PA3
pwm: False
value: 1
shutdown_value: 1
```
## [output_pin pwc] Abschnitt

### 1. PWC (Power Control)
- **`pin: PA3`**  
  Der Pin, über den das Power Control gesteuert wird. Hier ist es **PA3**.

- **`pwm: false`**  
  Es wird keine PWM-Steuerung verwendet, um die Leistung zu steuern.

- **`value: 1`**  
  Der Standardwert des Pins. Ein Wert von **1** bedeutet, dass das Power Control standardmäßig aktiviert ist.

- **`shutdown_value: 1`**  
  Der Wert, der beim Abschalten des Pins verwendet wird. In diesem Fall wird der Pin auch beim Ausschalten auf **1** gesetzt, was bedeutet, dass das Power Control beim Ausschalten beibehalten wird.
