# SRAM Memory
```
+---------------+------------------+---------------------------------------------+-----------------+
|               |                  |                                             |                 |
|               |                  |                                             |                 |
|    static     |                  |                                             |                 |
|     data      |       heap       |                   free ram                  |      stack      |
|               |                  |                                             |                 |
|               |                  |                                             |                 |
|               |                  |                                             |                 |
+---------------+------------------+---------------------------------------------+-----------------+
       _end or __heap_start     __brkval                                         SP             RAMEND
```

# [Liquid Crystal Display](https://www.arduino.cc/en/Reference/LiquidCrystal)

![LCD Pins](https://www.arduino.cc/en/uploads/Tutorial/LCD_Base_bb_Fritz.png)
```c
/*
LiquidCrystal(rs, enable, d4, d5, d6, d7)
LiquidCrystal(rs, rw, enable, d4, d5, d6, d7)
LiquidCrystal(rs, enable, d0, d1, d2, d3, d4, d5, d6, d7)
LiquidCrystal(rs, rw, enable, d0, d1, d2, d3, d4, d5, d6, d7) 
*/
#include <LiquidCrystal.h>
LiquidCrystal lcd(12, 11, 5, 4, 3, 2);
void setup() {
  lcd.begin(16, 2);
  lcd.print("xrust");
}
void loop() {
  lcd.setCursor(0, 1);
  lcd.print(millis() / 1000);
}
```

# [DHT11 (Temperature & Humidity)](https://www.circuitbasics.com/how-to-set-up-the-dht11-humidity-sensor-on-an-arduino/)

![DHT11 Pins](https://www.ev3dm.com/wp-content/uploads/2018/02/Screen-Shot-2018-02-21-at-12.27.20-PM.png)

![DHT11 to Arduino](https://www.circuitbasics.com/wp-content/uploads/2015/10/Arduino-DHT11-Tutorial-3-Pin-DHT11-Wiring-Diagram.png)