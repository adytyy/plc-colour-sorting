# plc-colour-sorting
# PLC-Based Colour Sorting Conveyor System

A team mini-project that automatically detects and sorts objects by colour on a conveyor belt, using an industrial PLC alongside an Arduino for sensor signal conditioning.

## Overview
Built as part of the Sensors & Transducers coursework, this system combines embedded microcontroller sensing with industrial-grade PLC control — a common real-world pattern in automation, where PLCs handle actuation/safety logic while microcontrollers or sensor modules handle front-end signal processing.

## Hardware
- Bosch Rexroth Indra Control L20 (Industrial PLC)
- Arduino Uno
- TCS3200 Colour Sensor
- IR Sensor (object detection)
- Conveyor motor + relay module

## Software
- IndraWorks (PLC ladder logic programming)
- Arduino IDE (C/C++)

## How It Works
1. The IR sensor detects when an object arrives on the conveyor.
2. The TCS3200 colour sensor reads the object's colour as a frequency signal.
3. The Arduino converts this frequency output into a PLC-compatible digital signal (via relay-based signal isolation).
4. The PLC, programmed in ladder logic via IndraWorks, reads this signal and controls the conveyor motor and sorting mechanism, routing objects to different outputs based on colour.

## My Contribution
- Programmed the Arduino-side signal conversion from the TCS3200 sensor to PLC-readable digital input
- Contributed to relay-based interfacing between the Arduino and the PLC's digital input module

## Team Project
Completed as part of a group for the Sensors & Transducers course, MIT Manipal.
