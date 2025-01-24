```ini
[output_pin bauraumbeleuchtung]
pin: PC7
pwm: false
shutdown_value: 0
value: 1

[output_pin beeper]
pin: PA2
pwm: false
shutdown_value: 0
value: 0

[output_pin sound]
pin: PA13
value: 1
```

## [output_pin bauraumbeleuchtung] Abschnitt

### 1. Bauraumbeleuchtung
- **`pin: PC7`**  
  Der Pin, über den die Bauraumbeleuchtung gesteuert wird. Hier ist es **PC7**.

- **`pwm: false`**  
  Es wird keine PWM verwendet, um die Helligkeit der Bauraumbeleuchtung zu steuern.

- **`shutdown_value: 0`**  
  Der Wert, der beim Abschalten des Pins verwendet wird. Hier wird der Wert auf **0** gesetzt, was bedeutet, dass die Beleuchtung ausgeschaltet wird.

- **`value: 1`**  
  Der Standardwert des Pins. Ein Wert von **1** bedeutet, dass die Bauraumbeleuchtung standardmäßig eingeschaltet ist.

---

## [output_pin beeper] Abschnitt

### 2. Buzzer (Piepser)
- **`pin: PA2`**  
  Der Pin, über den der Buzzer gesteuert wird. In diesem Fall ist es **PA2**.

- **`pwm: false`**  
  Keine PWM-Steuerung wird für den Buzzer verwendet.

- **`shutdown_value: 0`**  
  Der Wert, der beim Abschalten des Pins verwendet wird. Der Buzzer wird bei **0** deaktiviert.

- **`value: 0`**  
  Der Standardwert des Pins. **0** bedeutet, dass der Buzzer standardmäßig ausgeschaltet ist.

---

## [output_pin sound] Abschnitt

### 3. Sound
- **`pin: PA13`**  
  Der Pin, über den der Sound gesteuert wird. Hier handelt es sich um **PA13**.

- **`value: 1`**  
  Der Wert des Pins, der den Sound aktiviert. Ein Wert von **1** bedeutet, dass der Sound eingeschaltet ist.
