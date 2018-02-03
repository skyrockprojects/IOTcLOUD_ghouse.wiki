Welcome to the IOTcLOUD_ghouse wiki!

few notes!!!

## wemos D1 r1 has different pinout to arduino
refer to this document https://github.com/esp8266/Arduino/blob/master/variants/d1/pins_arduino.h

 D1|Arduino|note
 --|-------|---
 LED_BUILTIN|2|new ESP-12E GPIO2
 BUILTIN_LED|2|new ESP-12E GPIO2
 D0  |  3
 D1  |  1
 D2  |  16
 D3  |  5
 D4  |  4
 D5  |  14
 D6  |  12
 D7  |  13
 D8  |  0
 D9  |  2
 D10 |  15
 D11 |  13
 D12 |  12
 D13 |  14
 D14 |  4
 D15 |  5


## each pin from D1 only provide 3.3v
 if we are going to drive 5v motor (water pump) or 5v fan,
we need to use transistor with diode.
Here we are going to use pn2222, 1n4001 and 100k ~ 270k resistor.
![pn2222](https://nebula.wsimg.com/obj/NEMxQkEzNUU3Mjg2QzREMjc0ODU6OGI2MmZkNjAyZjgwYzFjMjY4N2IxNTZlZGEwMTNmOTA6Ojo6OjA=)

![1n4001](https://c.76.my/Malaysia/diode-1n4001-nadieleczone-1702-10-nadieleczone@1.jpg)

### circuit diagram:

![basic diagram](https://www.tutorialspoint.com/arduino/images/motor_speed_control.jpg)

![](https://cdn-learn.adafruit.com/assets/assets/000/002/346/medium800/learn_arduino_breadboard.jpg?1396782072)



 
 


