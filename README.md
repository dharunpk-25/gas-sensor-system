LPG Gas Leakage Detector (Arduino Uno)

An Arduino-based gas leak detection system. It continuously reads an MQ-series LPG sensor, shows the gas level on a 16x2 LCD, and when the level crosses a set limit it raises an alarm, switches on an exhaust fan through a relay and moves a servo (for example to close a gas valve or open a vent).

Safety notice: This is a learning/demonstration project, not a certified safety device. Do not rely on it to protect people or property. Relays and brushed DC fans can spark and ignite leaked LPG, so keep switching parts away from any real gas leak. Test only with a very brief puff from an unlit lighter, in a ventilated area, with no flames nearby.

Features
Real-time gas level on a 16x2 LCD and over the Serial Monitor
Sensor warm-up countdown at power-up
Averaged sensor readings to reduce noise
Two-level threshold (hysteresis) so the alarm does not flicker near the limit
Blinking red LED and beeping buzzer during a leak
Exhaust fan switched by a 5V relay
SG90 servo moves to a leak position (valve close / vent open)
Green LEDs show the safe state
LCD contrast adjusted with a potentiometer
Components
No.	Component	Qty
1	Arduino Uno R3	1
2	16x2 LCD Display	1
3	DC Cooling Fan	1
4	SG90 Servo Motor	1
5	LPG Gas Sensor (MQ-series)	1
6	5V Single Channel Relay Module	1
7	Buzzer (active)	1
8	Potentiometer Module	1
9	Perfboard	1
10	Green LED	2
11	Red LED	1

Also needed: 220 ohm resistors for the LEDs and LCD backlight, jumper wires, and a fan power supply that matches the fan's voltage.

Pin Connections
Component	Pin	Arduino / Connection
MQ gas sensor	AO	A0
MQ gas sensor	VCC / GND	5V / GND
LCD	RS	D12
LCD	E	D11
LCD	D4, D5, D6, D7	D5, D4, D3, D2
LCD	VSS, RW, K	GND
LCD	VDD	5V
LCD	A (backlight)	5V through 220 ohm
LCD	V0 (contrast)	Potentiometer output
Potentiometer	VCC / GND	5V / GND
Green LED 1	+ leg	D6 through 220 ohm
Green LED 2	+ leg	D10 through 220 ohm
Red LED	+ leg	D13 through 220 ohm
All LEDs	- leg	GND
Buzzer	+ / -	D7 / GND
Relay module	IN	D8
Relay module	VCC / GND	5V / GND
Servo SG90	Signal	D9
Servo SG90	VCC / GND	5V / GND

Fan wiring: fan power supply + goes to relay COM, relay NO goes to fan +, and fan - goes back to the supply -.

How It Works
State	Green LEDs	Red LED	Buzzer	Fan	Servo	LCD
Safe	ON	OFF	OFF	OFF	0 deg	Status: SAFE
Leak	OFF	Blinking	Beeping	ON	90 deg	!! GAS LEAK !!

The alarm starts when the reading reaches GAS_ON_LEVEL and stops only after it falls below GAS_OFF_LEVEL.

Setup and Upload
Install the Arduino IDE.
Wire the circuit as shown above.
Open gas_leak_detector.ino in the Arduino IDE.
Select Tools > Board > Arduino Uno and the correct Port.
Click Upload.
Open Serial Monitor at 9600 baud to see live readings.

The LiquidCrystal and Servo libraries are bundled with the Arduino IDE, so nothing extra needs to be installed.

Calibration

The MQ sensor needs a few minutes of warm-up on first use, and readings vary between sensors.

Power the circuit in clean air and note the reading in the Serial Monitor.
Set GAS_ON_LEVEL about 150 above that reading.
Set GAS_OFF_LEVEL about 50 below GAS_ON_LEVEL.
Re-upload and test.
Configuration

Settings at the top of gas_leak_detector.ino:

Setting	Default	Description
GAS_ON_LEVEL	400	Reading that triggers the alarm
GAS_OFF_LEVEL	350	Reading below which the alarm clears
RELAY_ACTIVE_LOW	true	Set to false if the fan behaves in reverse
SERVO_SAFE / SERVO_LEAK	0 / 90	Servo angles for each state
WARMUP_SECONDS	30	Sensor warm-up countdown
BLINK_MS	300	Blink and beep interval in milliseconds
Troubleshooting
LCD blank or only blocks: turn the potentiometer to adjust contrast.
Fan runs when it should be off: set RELAY_ACTIVE_LOW to false.
Arduino resets when the servo or fan starts: power the servo from a separate 5V supply and connect its GND to the Arduino GND.
Readings always high or unstable: let the sensor warm up longer and check the wiring.
Project Structure
.
├── gas_leak_detector.ino
└── README.md
Future Improvements
Add GSM or Wi-Fi alerts (SMS / app notification)
Log readings to an SD card
Use a solid-state relay to avoid switching sparks
