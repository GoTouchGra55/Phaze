# Phaze
A field-oriented control board designed to be used with a brushless motor.

![PCB](Assets/PCB.png)

## Overview
Phaze is my attempt at making a custom FOC driver. It utilizes the CAN protocol for communication between a main board and the driver, but it can also be programmed directly via an STLink-V2 debugger. 

The main goal of this project was to explore the hardware side of field-oriented control, especially the design of a dedicated motor driver and the electronics required to control a bldc motor. I wanted to design my own board and understand how all the different sections work together, rather than relying on any existing motor controllers.

## Design
![Routing](Assets/Routing.png) 
![Schematics](Assets/SCH.png)    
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
| Shipping           | FedEx shipping   |           1 | FedEx        |          $36.62 |           $36.62 | Included in the quoted JLCPCB total |
| Passive components | SMD resistors    | As required | Daraz        |           $0.00 |            $8.77 | [DARAZ](https://tinyurl.com/mw74cxa4)|
| Passive components | SMD capacitors   | As required | Daraz        |           $0.00 |            $9.01 | [DARAZ](https://tinyurl.com/2kce6a92)|
| **TOTAL**          |                  |             |              |                 |      **$295.42** |                                     |

## License
### MIT License - See [LICENSE](LICENSE)

## Author
### Shaurya Tamang  
Contact: [Email](shauryatamang.dev@gmail.com)
