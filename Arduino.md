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

# [Internal Temperature Sensor](https://playground.arduino.cc/Main/InternalTemperatureSensor/)
```c
double internal_temperature() {
  unsigned int wADC;
  double t;
  ADMUX = (_BV(REFS1) | _BV(REFS0) | _BV(MUX3));
  ADCSRA |= _BV(ADEN);
  delay(20);
  ADCSRA |= _BV(ADSC);
  while (bit_is_set(ADCSRA,ADSC));
  wADC = ADCW;
  t = (wADC - 324.31 ) / 1.22;
  return t;  // Celsius
}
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

# pH BNC 
![](https://ae01.alicdn.com/kf/HTB1IONSSpzqK1RjSZFCq6zbxVXa6/pH-Circuit-signal-converting-board-sensor-shield-module-for-arduino-SCM-data-collecting-water-quality-BNC.jpg_q50.jpg)