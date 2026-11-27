# Desktop 5-DOF Robotic Arm

A low-cost, five-degree-of-freedom desktop robotic arm that simulates real-world manufacturing tasks such as picking up, moving, and placing small parts. Built as a hands-on, affordable platform for learning mechatronics, robotics, and automation.

This is an open-source project released under the MIT License.

![Arm render](docs/robotarm_render.PNG)

## Status
Mechanical design complete in SolidWorks, with the full assembly and all parts in `cad/`. Manual-control code and Wokwi simulation are done. Physical build and testing are in progress.

## Features
- 5 joints driven by 5 servo motors: base, shoulder, elbow, wrist and gripper
- Gripper end effector for picking up small, lightweight items
- Manual mode: potentiometers control each joint directly, with angle limits, smoothing and a speed limit
- Automatic mode (planned): pre-loaded action sequences for pick-and-place demos
- Target payload of about 20 g (small items such as chips or light foam blocks)

## Repository contents
- [`cad/`](cad/) - SolidWorks parts and assemblies. Open `robotarmassem.SLDASM` to load the full arm. Keep all files in the folder together, since the assembly links to the parts.
- [`code/arm_pot_control/`](code/arm_pot_control/arm_pot_control.ino) - Arduino sketch for potentiometer control
- [`wokwi/`](wokwi/) - Wokwi simulation of the circuit (`diagram.json`)
- [`images/`](images/) - circuit image
- [`docs/BOM.pdf`](docs/BOM.pdf) - bill of materials with costs and links
- [`docs/robotarm_render.PNG`](docs/robotarm_render.PNG) - render of the arm
- `LICENSE` - MIT license

## Hardware
- Controller: Arduino Nano on a Nano I/O expansion shield (screw terminals)
- Servos: MG996R x 2 (shoulder, elbow) and SG90 9g x 3 (base, wrist, gripper)
- Power: separate 5 V servo supply (5 A minimum, up to 6 V if more torque is needed), with the Nano powered over USB and the grounds connected
- Protection: inline fuse and a 1000 uF capacitor across the servo power rails
- Structure: 3D printed in PLA

## How it works
1. In manual mode, each potentiometer sets the angle of one joint.
2. Readings are smoothed, limited to each joint's safe range and ramped at a capped speed, so the arm moves gently and the servos do not jitter.
3. Automatic mode, where the arm runs a stored sequence of positions (for example, pick a part from point A and place it at point B), is planned.

## Build it yourself
1. Print the parts from the CAD files in the `cad/` folder.
2. Wire the electronics as shown in the Wokwi circuit below. Power the servos from their own supply and connect the grounds together.
3. Upload `code/arm_pot_control/arm_pot_control.ino` to the Arduino Nano.
4. Assemble the arm, then hand-test each joint to find its safe range and update the angle limits in the sketch before running it under load.

## Circuit
Wokwi simulation of the Arduino Nano with 5 servos and 5 potentiometers (see `wokwi/diagram.json`).

![Wokwi circuit](images/wokwi-circuit.png)

## License
MIT License. This covers the code and the hardware design files (see `LICENSE`).

## Author
Jason Duong - Mechatronic Systems Engineering, Western University
