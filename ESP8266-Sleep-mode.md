Types of Sleep 

There are four types of sleep modes for the ESP8266: No-sleep, Modem-sleep, Light-sleep, and Deep-sleep.

They all have different functions. 

![](https://www.losant.com/hs-fs/hubfs/Blog/deep_sleep/esp8266_sleep_options.png?t=1519337861812&width=1280&name=esp8266_sleep_options.png)

We are going to Deep sleep function which provided by ESP8266, 

### Deep Sleep Mode

There is a modification to be made – both in hardware and software – to get current consumption low. On the firmware end, the Espressif SDK has made a systemdeepsleep([uint32t timein_us]) function available, which puts the ESP8266 to sleep for a specified number of microseconds. When it wakes up, it begins running the user program from the very beginning. If you’re using the ESP8266 Arduino IDE, they’ve wrapped that function and another into a very nice ESP.deepSleep([microseconds], [mode]) function. Here’s a quick example Arduino sketch for the ESP8266 that blinks the on-board LED 10 times, sleeps for 60 seconds, then repeats. 

```
//init sleepSeconds
const int sleepSeconds 300;
// convert to microseconds
ESP.deepSleep(sleepSeconds * 1000000);
```
How about using AVR/sleep.h?
here is arduino reference [link](https://playground.arduino.cc/Learning/ArduinoSleepCode)

We could try to mix both feature into our greenhouse project.

One big thing of IOT technology, Http or MQTT? 
Why do we use MQTT, Why not Http?


