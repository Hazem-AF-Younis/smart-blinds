# Smart blinds and instrumentation labs (EE 4260, UW–Platteville, Spring 2019)

Work from EE 4260 Measurements & Instrumentation at the University of Wisconsin–Platteville. Three individual sensor labs built up, step by step, to the final team project: automated window blinds that sense their own position and the outdoor light and can be controlled from a phone.

![Smart blinds prototype](final-project/figures/prototype.jpg)

## Final project: Smart Blinds (team project)

A set of vertical blinds driven by two DC motors, one that turns the blades and one that draws them open or closed, with three sensors, each signal-conditioned to a 0–1 V output:

* **Rotary sensor:** reads the angle of the blades from the gear on the blinds' center rod.
* **Linear sensor:** a potentiometer on a spool that winds the drawstring, turning linear travel into rotation.
* **Light sensor:** a photoresistor on the window sill that tells day from night.

An ESP32 reads the three sensors and drives the motors through an H-bridge. It talks over MQTT (a lightweight publish/subscribe messaging protocol) to a Node-RED dashboard connected to an Azure IoT hub, and to a phone app written by a team of software engineering students. In **automatic** mode the blinds open or close with the outdoor light; in **manual** mode the user sets the angle and position from the app.

**Team:** Hazem Younis, Nick Gorichs, Morgan Heuvelman and David Rohr (electrical engineering), working with software engineering students Jordan Renner, Keaton Allison, Alex Werner, John Gorski and Henry Felerski.

**My part:** I designed the rotary sensor's signal-conditioning circuit, helped fabricate, integrate and test the system, handled purchasing, and compiled the project description, meeting notes, final presentation and final report. Nick Gorichs designed the light sensor's circuit and the Node-RED program, Morgan Heuvelman designed the linear sensor's circuit and wrote the Arduino program for the ESP32, and David Rohr designed the H-bridge, chose the motors and modeled the 3D-printed parts. The report's appendix has the full Arduino and Node-RED code.

| Path | Contents |
|---|---|
| `final-project/smart-blinds-report.pdf` | Final report: specifications, sensor validation, cost, integration problems, code |
| `final-project/smart-blinds-presentation.pptx` | Final presentation |
| `final-project/project-description.pdf` | Project description |
| `final-project/sensor-linearity.xlsx` | Sensor linearity data |
| `final-project/pcb/` | Signal-conditioning board in Eagle (`.sch`, `.brd`) |

## Labs (individual)

| Lab | What I built |
|---|---|
| [1: Temperature sensor](lab1-temperature-sensor/) | Two RTD temperature-sensor designs, signal-conditioned to 0–3 V and read through an NI myDAQ (a small USB data-acquisition device) into a LabVIEW interface that displays the temperature in degrees Celsius. |
| [2: Angular position sensor](lab2-angular-position-sensor/) | The rotary sensor for the blinds: design report, fabrication report and a LabVIEW GUI showing the blade angle at 30°, 60° and 90°. |
| [3: Sensor communication through IoT](lab3-iot-sensor/) | The angle sensor on a milled circuit board, sending readings from an ESP8266 over MQTT to a Node-RED flow on an Amazon Web Services server. The flow showed the reading on a web dashboard, lit LEDs for dim, medium and bright ranges, and emailed the user. Includes Eagle and Gerber files. |

Wi-Fi and MQTT credentials that appeared in the code listings of two reports were removed before publishing.

## Author

Hazem Younis
