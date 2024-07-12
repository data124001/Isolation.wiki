# Aard-Verk CNC Industrial Isolation V1.1
## Introduction
The Industrial Isolation Board is designed to interface the Raspberry Pi mini computer, or any other pin-compatible controller, with real-world devices such as motors, solenoids, relays, proximity switches, and limit switches. It provides the added protection of isolation at convenient voltage levels.
Isolation is achieved using optical coupling technology, allowing the attached computer to communicate with real-world devices through light beams. This ensures there is no electrical connection between the computer and the external devices, protecting the computer from electrical disturbances.
Connectors are clearly marked with the corresponding 40-pin numbers and the GPIO addresses used in Raspberry Pi applications.

![IMG-20240712-WA0000](https://github.com/user-attachments/assets/9becdc92-fe1e-41fa-b18b-9cf9caeccdc5)

## Input power supply requirements 
The Isolation Board is designed to power the attached Raspberry Pi computer using the connectors marked Rpi 5V and Rpi 0V. This provides an alternative to the standard USB connector method of powering the Raspberry Pi. Connect a suitable power supply to these connectors to power the computer.

For powering the isolated devices, use the connectors marked Vin +24V, Vout +5V, and 0V Isolated Supply. The board can also accept a 12-volt supply if a lower voltage is preferred. Note that Vout +5V is separate from Rpi 5V to maintain isolation. Do not attempt to power the Raspberry Pi using Vout +5V. This output is intended for small input devices that require a 5V supply, such as encoders.
## Outputs
The Isolation Board features 11 outputs driven by MOSFETs, each capable of handling up to 2 amps. These outputs are configured as open drain, as illustrated below.
![op1](https://github.com/data124001/Isolation/assets/174455171/936aa2cc-3382-45d5-925d-218b41cf6ab2)
To connect a device to an output, wire the positive side of the device to +V and the negative or ground side of the device to the output connector. The outputs can drive +V up to 24V DC.

For inductive loads, such as coils, relays, and motors, a reverse-biased diode must be installed across the load as shown below. This diode is necessary to safely discharge the coil. Failure to install this diode can lead to damage to the MOSFET over time. Passive capacitive and resistive loads do not require the diode.

One of the outputs is designed to directly drive a DC spindle motor driver and therefore does not use a MOSFET driver. Instead, the output comes directly from the optical isolator transistor. This output is labeled GPIO5 / Pin 29 and is equipped with a pull-up resistor labeled +10V at the connector.
![op2](https://github.com/data124001/Isolation/assets/174455171/954af68f-30a1-40c0-a4cd-edc304b42b9e)
## Inputs
The inputs on the Isolation Board need to be switched to 0 volts (ground) to activate. The optical coupler is powered at the positive terminal on the board, with the negative terminal brought out to the connector. Grounding the connector terminal completes the circuit, activating the isolation device and transmitting the signal to the Raspberry Pi via light.
![ip](https://github.com/data124001/Isolation/assets/174455171/45c3bc30-4b09-4045-8319-a8c94733c598)
## Software
Any Raspberry Pi software that can read and write to the 40-pin GPIO connector can utilize the Industrial Isolation Board to control and monitor real-world devices and instruments. Below is an example of a Python program to read inputs and transfer the data to the outputs.

<Python program>

Linux CNC is a free and open-source software that can drive various CNC machines such as milling machines, lathes, 3D printers, laser cutters, plasma cutters, robot arms, hexapods, and more. To install the operating system and Linux CNC, visit https://linuxcnc.org/downloads/

**Configuration Steps**
1. Install Linux CNC: Follow the installation instructions on the Linux CNC website.
2. Initial Configuration:
   * At the time of writing, there is no Raspberry Pi configuration in the step configuration wizard, so select a 2 parallel port configuration.
   * Set your parameters and IO configuration (we’ll overwrite the IO settings later) and finish the wizard.
3. Modify Configuration File:
   * Open the new folder created by the configuration wizard and locate the mymill.hal file (or the name you assigned to your configuration).
   * Replace any mention of Parport with the hal_pi_gpio equivalent. Below is an example of what the file might look like and how to modify it.

Example mymill.hal file:

loadrt [KINS]KINEMATICS
loadrt [EMCMOT]EMCMOT base_period_nsec=[EMCMOT]BASE_PERIOD servo_period_nsec=[EMCMOT]SERVO_PERIOD num_joints=[KINS]JOINTS
**loadrt hal_pi_gpio Dir=0x10e4e78 exclude=0**
loadrt stepgen step_type=0,0

addf hal_pi_gpio.read base-thread
addf hal_pi_gpio.write base-thread
addf stepgen.make-pulses base-thread

addf stepgen.capture-position servo-thread
addf motion-command-handler servo-thread
addf motion-controller servo-thread
addf stepgen.update-freq servo-thread

net xstep          => hal_pi_gpio.pin-29-out
net xdir            => hal_pi_gpio.pin-31-out
net zstep          => hal_pi_gpio.pin-32-out
net zdir            => hal_pi_gpio.pin-33-out

setp stepgen.0.position-scale [JOINT_0]SCALE
setp stepgen.0.steplen 1
setp stepgen.0.stepspace 0
setp stepgen.0.dirhold 35000
setp stepgen.0.dirsetup 35000
setp stepgen.0.maxaccel [JOINT_0]STEPGEN_MAXACCEL
net xpos-cmd joint.0.motor-pos-cmd => stepgen.0.position-cmd
net xpos-fb stepgen.0.position-fb => joint.0.motor-pos-fb
net xstep <= stepgen.0.step
net xdir <= stepgen.0.dir
net xenable joint.0.amp-enable-out => stepgen.0.enable

setp stepgen.1.position-scale [JOINT_1]SCALE
setp stepgen.1.steplen 1
setp stepgen.1.stepspace 0
setp stepgen.1.dirhold 35000
setp stepgen.1.dirsetup 35000
setp stepgen.1.maxaccel [JOINT_1]STEPGEN_MAXACCEL
net zpos-cmd joint.1.motor-pos-cmd => stepgen.1.position-cmd
net zpos-fb stepgen.1.position-fb => joint.1.motor-pos-fb
net zstep <= stepgen.1.step
net zdir <= stepgen.1.dir
net zenable joint.1.amp-enable-out => stepgen.1.enable

net estop-out <= iocontrol.0.user-enable-out
net estop-out => iocontrol.0.emc-enable-in

loadusr -W hal_manualtoolchange
net tool-change iocontrol.0.tool-change => hal_manualtoolchange.change
net tool-changed iocontrol.0.tool-changed <= hal_manualtoolchange.changed
net tool-number iocontrol.0.tool-prep-number => hal_manualtoolchange.number
net tool-prepare-loopback iocontrol.0.tool-prepare => iocontrol.0.tool-prepared

The xstep, xdir, zstep, and zdir are just examples of outputs. Make sure to replace each Parport reference with the appropriate GPIO pin mapping using hal_pi_gpio. Adjust the pin numbers to match your setup.

**Final Steps**
Save the changes and run Linux CNC with the Industrial Isolation Board powered. You should see LEDs light up, indicating the state of the IO:
* Green LEDs indicate inputs.
* Orange LEDs indicate outputs.
* Blue LEDs indicate board health.
These indicators will help you verify that the board and the connected devices are functioning correctly.
