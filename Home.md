Welcome to the universalLoRaReceiver wiki!

This is a test setting based on the Arduino Zero board definition with modified variant.h/cpp definitions or Moteino M0 board definiton.
# Wiring:<br>
## Arduino Zero:<br>
**DI0** IC pin 29<br>
**MISO** IC pin 21<br>
**MOSI** IC pin 19<br>
**SCK** IC pin 20<br>
**RFM_RESET** IC pin 14<br>
**RFM_NSS** IC pin 24

## Moteino M0<br>
**RFM_RESET** 14<br>
**Serial1 TX** 15<br>
**MOSI** 19<br>
**SCK** 20<br>
**MISO** 21<br>
**RFM_NSS** 24<br>
**DI0** 29<br>
LoRa.setPins(5, 3, 6); //SAMD21  set CS, reset, IRQ pin<br>
pinchange_pin = 6;


Used library: https://github.com/chocotov1/arduino-LoRa/tree/cadmode


# Power consumption<br>
measured with µCurrent GOLD and Arduino Zero board definition. Lower power consumption could be reached with Moteino M0 board definition

<img src="https://github.com/maxholgasson/universalLoRaReceiver/blob/main/oszi.jpg" width="350">


# Test circuit:<br>
SAMD21 breakout board with Crystal ABS07-32.768KHZ-T attached to a RFM95 module. 3V3 Voltage supplied by external power supply. While measurement the programmer was disconnected.

<img src="https://github.com/maxholgasson/universalLoRaReceiver/blob/main/samd21_adapter_rfm95.jpg" width="">
