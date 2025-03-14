# Aard-Verk CNC Industrial Isolation
## Introduction
The Industrial Isolation Board is designed to interface the Raspberry Pi mini computer, or any other pin-compatible controller, with real-world devices such as motors, solenoids, relays, proximity switches, and limit switches. It provides the added protection of isolation at convenient voltage levels.
Isolation is achieved using optical coupling technology, allowing the attached computer to communicate with real-world devices through light beams. This ensures there is no electrical connection between the computer and the external devices, protecting the computer from electrical disturbances.
Connectors are clearly marked with the corresponding 40-pin numbers and the GPIO addresses used in Raspberry Pi applications.

## Version 1.0
![Screenshot 2025-03-14 152228](https://github.com/user-attachments/assets/1a3e07e5-bd08-4749-9658-751be713367c)

## Version 1.1
![IMG-20240712-WA0000](https://github.com/user-attachments/assets/9becdc92-fe1e-41fa-b18b-9cf9caeccdc5)

## Input power supply requirements 
The Isolation Board version 1.1 is designed to power the attached Raspberry Pi computer using the connectors marked Rpi 5V and Rpi 0V. This provides an alternative to the standard USB connector method of powering the Raspberry Pi. Connect a suitable power supply to these connectors to power the computer.

For powering the isolated devices, use the connectors marked Vin +24V, Vout +5V (v1.1 only), and 0V Isolated Supply (v1.1 only). The board can also accept a 12-volt supply if a lower voltage is preferred. Note that Vout +5V is separate from Rpi 5V to maintain isolation. Do not attempt to power the Raspberry Pi using Vout +5V. This output is intended for small input devices that require a 5V supply, such as encoders.
## Outputs
The Isolation Board features 11 outputs (12 on version 1.0) driven by MOSFETs, each capable of handling up to 2 amps. These outputs are configured as open drain. Maximum switching frequency is 80 Khz.

To connect a device to an output, wire the positive side of the device to +V and the negative or ground side of the device to the output connector. The outputs can drive +V up to 24V DC.

![n_op](https://github.com/user-attachments/assets/78bdee0f-e344-4daf-b79e-7a4fb323f54e)

For inductive loads, such as coils, relays, and motors, a reverse-biased diode must be installed across the load. This diode is necessary to safely discharge the coil. Failure to install this diode can lead to damage to the MOSFET over time. Passive capacitive and resistive loads do not require the diode.

On version 1.1, one of the outputs does not use a MOSFET driver. Instead, the output comes directly from the optical isolator transistor. This output is labeled GPIO5 / Pin 29 and is equipped with a pull-up resistor labeled +10V at the connector.

![op2](https://github.com/data124001/Isolation/assets/174455171/954af68f-30a1-40c0-a4cd-edc304b42b9e)

## Inputs
The inputs on the Isolation Board need to be switched to 0 volts (ground) to activate. The optical coupler is powered at the positive terminal on the board, with the negative terminal brought out to the connector. Grounding the connector terminal completes the circuit, activating the isolation device and transmitting the signal to the Raspberry Pi via light. Maximum switching frequency is 10 Khz.

![n_ip](https://github.com/user-attachments/assets/a0259977-95b3-4fd3-81b5-e03370fbcfc5)

## Software
Any Raspberry Pi software that can read and write to the 40-pin GPIO connector can utilize the Industrial Isolation Board to control and monitor real-world devices and instruments.

Linux CNC is a free and open-source software that can drive various CNC machines such as milling machines, lathes, 3D printers, laser cutters, plasma cutters, robot arms, hexapods, and more. To install the operating system and Linux CNC, visit https://linuxcnc.org/downloads/

Note: Below is a guide, based on a version of LinuxCNC which has now updated, see linuxcnc.org for up to date information

**Configuration Steps**
1. Install Linux CNC: Follow the installation instructions on the Linux CNC website.
2. Initial Configuration:
   * At the time of writing, there is no Raspberry Pi configuration in the step configuration wizard, so select a 2 parallel port configuration.
   * Set your parameters and IO configuration (we’ll overwrite the IO settings later) and finish the wizard.
3. Modify Configuration File:
   * Open the new folder created by the configuration wizard and locate the mymill.hal file (or the name you assigned to your configuration).
   * Replace any mention of Parport with the hal_pi_gpio equivalent. Below is an example of what the file might look like and how to modify it.

**Extract of mymill.hal file:**

loadrt [KINS]KINEMATICS

loadrt [EMCMOT]EMCMOT base_period_nsec=[EMCMOT]BASE_PERIOD servo_period_nsec=[EMCMOT]SERVO_PERIOD num_joints=[KINS]JOINTS

**_loadrt hal_pi_gpio Dir=0x10e4e78 exclude=0 # This line needs to be modified_**

loadrt stepgen step_type=0,0


**_addf hal_pi_gpio.read base-thread # This line needs to be modified_**

**_addf hal_pi_gpio.write base-thread # This line needs to be modified_**

addf stepgen.make-pulses base-thread


addf stepgen.capture-position servo-thread

addf motion-command-handler servo-thread

addf motion-controller servo-thread

addf stepgen.update-freq servo-thread


**_net xstep => hal_pi_gpio.pin-29-out # This line needs to be modified_**

**_net xdir => hal_pi_gpio.pin-31-out # This line needs to be modified_**

**_net zstep => hal_pi_gpio.pin-32-out # This line needs to be modified_**

**_net zdir => hal_pi_gpio.pin-33-out # This line needs to be modified_**



The xstep, xdir, zstep, and zdir are just examples of outputs. Make sure to replace each Parport reference with the appropriate GPIO pin mapping using hal_pi_gpio. Adjust the pin numbers to match your setup.

**Final Steps**

Save the changes and run Linux CNC with the Industrial Isolation Board powered. You should see the Blue LEDs light up.

* Green LEDs indicate inputs.
* Orange LEDs indicate MOSFET outputs.
* Red LED indicates the opto output.
* Blue LEDs indicate supply voltage (24v and Rpi 5v) health.
* The red Aard-Verk eye LED indicates the 3v3 supply from the Raspberry Pi board.

These indicators will help you verify that the board and the connected devices are functioning correctly.
