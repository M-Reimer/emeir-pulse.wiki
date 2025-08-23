# Reading the LED light pulses from an energy meter

![Photo of the mounted sensor](images/digital_meter.jpg)

Modern digital meters usually have a LED which reports energy usage. Usually the amount of pulses is noted next to this LED. For example "1000 pulses / kWh". Don't be fooled if the LED seems to not output any pulses. It may be possible that the LED uses invisible infrared light. With an Arduino it is possible to monitor those pulses.

## Arduino pulse sensor

![Circuit diagram](images/pulsesensor.png)

The light pulses are detected with a photo transistor. In my case the SFH309FA, which is an infrared only detector. I used this part as my energy meter sends its pulses with infrared light. If yours uses visible light (for example red), you have to use a photo transistor which is sensitive to visible light. The 2k2 ohms resistor translates the current through the photo transistor into a voltage which can be detected on the analog pin A7.

The LED and the 560 ohms resistor are used for visual feedback, so you can see that the calibration is done correctly and pulses are detected.

Pin D2 is used by the original project to drive an infrared LED. My fork does not actually need it, but to keep backwards compatible to the original project, it should not be used for anything else.
