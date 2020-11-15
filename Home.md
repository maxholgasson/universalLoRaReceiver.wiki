Welcome to the universalLoRaReceiver wiki!

This is a test setting based on the Arduino Zero board definition with modified variant.h/cpp definitions.
# Wiring:<br>
**DI0** IC pin 29<br>
**MISO** IC pin 21<br>
**MOSI** IC pin 19<br>
**SCK** IC pin 20<br>
**RFM_RESET** IC pin 14<br>
**RFM_NSS** IC pin 24


Used library: https://github.com/chocotov1/arduino-LoRa/tree/cadmode


# Power consumption<br>
measured with µCurrent GOLD

<img src="https://github.com/maxholgasson/universalLoRaReceiver/blob/main/oszi.jpg" width="350">


# Test circuit:<br>
SAMD21 breakout board with Crystal ABS07-32.768KHZ-T attached to a RFM95 module. 3V3 Voltage supplied by external power supply. While measurement the programmer was disconnected.

<img src="https://github.com/maxholgasson/universalLoRaReceiver/blob/main/samd21_adapter_rfm95.jpg" width="">
