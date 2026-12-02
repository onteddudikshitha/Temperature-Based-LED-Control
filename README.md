Temperature-Based LED Control System
1. Project Overview
* This project is a temperature-based LED control system using Arduino UNO and a DHT22 temperature sensor.
* The system reads temperature at regular intervals and automatically controls an LED based on the measured temperature.

2. Components Used
* Arduino UNO
* DHT22 Temperature Sensor
* LED
* 220Ω Resistor
* Breadboard
* Jumper Wires

3. Working Principle
* The DHT22 sensor measures the surrounding temperature and sends the reading to the Arduino UNO.
* The Arduino processes the temperature value and controls the LED based on the reading.
    * If the temperature is 30°C or above, the LED turns ON.
    * If the temperature is below 30°C, the LED turns OFF.
* The sensor is read every 1 second.

4. Pin Connections

Component                            Arduino Connection
1.DHT22 VCC                             5V
2.DHT22 GND                             GND
3.DHT22 DATA                            Digital Pin 2
4.LED Anode (+)                         Digital Pin 13 through 220Ω resistor
5.LED Cathode (-)                       GND

5. Software and Tools Used
 * Arduino programming (C++)
 * Wokwi Simulator
 * GitHub 
Library: DHT sensor library

6. Wiring Diagram
   *See the wiring_diagram.png file in this repository.

7. Simulation
 * The project was designed and tested using the Wokwi online simulator.
Wokwi Project Link:
[https://wokwi.com/projects/482285150154216449]

8. Expected Output
Temperature LED Status;
 * Below 30°C:OFF
 * 30°C or above:ON
Temperature readings and LED status are displayed in the Serial Monitor.

9. Conclusion
 * This project demonstrates basic sensor interfacing, temperature monitoring, conditional logic and output control using an Arduino UNO.
 * It provides practical understanding of embedded systems and sensor-based automation.
