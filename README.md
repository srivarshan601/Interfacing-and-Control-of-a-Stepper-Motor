
# STEPPER MOTOR INTERFACING USING RASPBERRY PI AND WOKWI

## AIM
To interface and control a stepper motor using Raspberry Pi through Wokwi simulation.

## COMPONENTS REQUIRED

### HARDWARE:
- Raspberry Pi Pico
- Stepper Motor (28BYJ-48)
- ULN2003 Motor Driver
- Jumper Wires

### SOFTWARE:
- Wokwi Simulator
- MicroPython

## PIN CONNECTIONS

| ULN2003 Driver | Raspberry Pi Pico |
|---|---|
| IN1 | GP2 |
| IN2 | GP3 |
| IN3 | GP4 |
| IN4 | GP5 |
| VCC | VBUS (5V) |
| GND | GND |

Connect the stepper motor to the ULN2003 driver.

## CIRCUIT DIAGRAM

Create the circuit in Wokwi by connecting the Raspberry Pi Pico to the ULN2003 driver and stepper motor according to the pin connections.

## PROGRAM

```python
from machine import Pin, PWM, ADC
from time import sleep_ms
servo = PWM(Pin(15))
servo.freq(50)
pot = ADC(26)
angle = 0
direction = 1
while True:
    pulse = 500 + angle * 2000 // 180
    servo.duty_u16(pulse * 65535 // 20000)
    speed = pot.read_u16()
    sleep_ms(200 - speed * 180 // 65535)  
    angle += direction
    if angle >= 180:
        angle = 180
        direction = -1
    elif angle <= 0:
        angle = 0
        direction = 1
```

## PROCEDURE

1. Open Wokwi Simulator.
2. Create a new Raspberry Pi Pico project.
3. Add a stepper motor and ULN2003 driver.
4. Connect the driver input pins to GP2, GP3, GP4 and GP5.
5. Connect the stepper motor to the ULN2003 driver.
6. Write the MicroPython program in main.py.
7. Start the simulation.
8. Observe the continuous rotation of the stepper motor.

## OUTPUT

The stepper motor rotates continuously in one direction by energizing its coils sequentially.
<img width="1050" height="589" alt="image" src="https://github.com/user-attachments/assets/8877a2f2-7301-410f-a095-cb6ddc27a478" />

## RESULT

Thus, the stepper motor was successfully interfaced with Raspberry Pi Pico and its rotation was controlled using MicroPython in Wokwi simulation.
