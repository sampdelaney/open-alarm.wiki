# Introduction
This page documents some experiments on estimating the battery life expectancy.

# Experiments

Measurements were made using a basic multi-meter whilst the Arduino was powered by a 18650 lithium-ion battery. Estimated operation was based on a 3800mAh capacity.

| Load Description | Current Draw (mA) | Est. Operation (Hrs) | Est. Operation (Days) |
| --- | --- | --- | --- |
| Arduino Pro Mini with RF24 | 22 | 172 | 7 |
| Arduino Pro Mini Sleep | 2.2 | 1727 | 71 |
| Arduino Pro Mini Awake | 8 | 475 | 19 |
| Arduino Pro Mini Sleep (Low-Power Lib) | 1.44 | 2430 | 101 |

# References
[ARDUINO LOW POWER - HOW TO RUN ATMEGA328P FOR A YEAR ON COIN CELL BATTERY](http://www.home-automation-community.com/arduino-low-power-how-to-run-atmega328p-for-a-year-on-coin-cell-battery/)
