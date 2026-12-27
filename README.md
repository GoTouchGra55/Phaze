# Phaze
A field-oriented control board designed to be used with a brushless motor.

![PCB](Assets/PCB.png)

## Overview
Phaze is my attempt at making a custom FOC driver. It utilizes the CAN protocol for communication between a main board and the driver, but it can also be programmed directly via an STLink-V2 debugger. 

The main goal of this project was to explore the hardware side of field-oriented control, especially the design of a dedicated motor driver and the electronics required to control a bldc motor. I wanted to design my own board and understand how all the different sections work together, rather than relying on any existing motor controllers.

## Features
- STM32F405RGT6, Cortex-M4 core with DSP and FPU, 1 Mbyte of Flash memory, 168 MHz CPU.
- Dual XT-30 connectors for multiple 3-4S LiPo batteries.
- LP2985-3.3 low dropout regulator for efficient 3.3V power.
- DRV8323 gate driver and AS5074D magnetic encoder chip for reading motor positions.
- USB-C connectivity

## Design
![Routing](Assets/Routing.png) 
<img width="723" height="623" alt="image" src="https://github.com/user-attachments/assets/c5cb75fb-e005-4627-8c04-f44437171aa9" />
<img width="883" height="675" alt="image" src="https://github.com/user-attachments/assets/3969504b-1d2f-4535-8dea-5c36fbee26cf" />
<img width="665" height="555" alt="image" src="https://github.com/user-attachments/assets/c1d0663b-edfd-43c8-a825-7cf6c425b3b8" />
<img width="866" height="637" alt="image" src="https://github.com/user-attachments/assets/acc0f835-3e21-482e-8fb6-686f9c840a26" />  
SEE [SCHEMATICS](KiCAD/Phaze.pdf)

## Build Instructions
1. Order the PCB using the provided [files](KiCAD/production).
2. Solder all SMD components according to the schematic and PCB layout.
3. Inspect all solder joints and check for shorts.
4. Connect the peripherals according to the schematic.
5. Flash the firmware and verify all interfaces.
6. Test the power rails before connecting the motors.

## IMPORTANT
1. Use a 3-4s LiPo battery if you decide to use this board in your project. Discard the battery if it smells "funny".
2. Check for any damage on the pcb as it can be the reason for a catastrophic failure.

## Bill Of Materials
| Category           | Item             |    Quantity | Supplier     | Unit Cost (USD) | Total Cost (USD) | Link                                |
| ------------------ | ---------------- | ----------: | ------------ | --------------: | ---------------: | ----------------------------------- |
| PCB manufacturing  | JLCPCB order     |           1 | JLCPCB       |         $241.02 |          $241.02 | [JLCPCB](https://jlcpcb.com/)       |
| Passive components | SMD resistors    | As required | Daraz        |           $0.00 |            $8.77 | [DARAZ](https://tinyurl.com/mw74cxa4)|
| Passive components | SMD capacitors   | As required | Daraz        |           $0.00 |            $9.01 | [DARAZ](https://tinyurl.com/2kce6a92)|
| **TOTAL**          |                  |             |              |                 |      **$258.8** |                                     |

## License
### MIT License - See [LICENSE](LICENSE)

## Author
### Shaurya Tamang  
Contact: [Email](shauryatamang.dev@gmail.com)
