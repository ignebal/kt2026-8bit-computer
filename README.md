# 8bit-computer with CRUMB
### Following Ben Eater's videos

## 1. Clock Module
<img width="1063" height="372" alt="Clock Module (2)" src="https://github.com/user-attachments/assets/6424fa5d-71e5-457b-942f-ebdff998a414" />

Has 3 555 timers: astable (runs automatically, speed controlled by the potentiometer), monostable (gives a single pulse when you press the button) and bistable (switches between the two modes). The logic gates pick which signal goes to the output.

## 2. Registers and ALU
<img width="800" height="750" alt="Registers and ALU" src="https://github.com/user-attachments/assets/09a1ae7d-7359-4d0b-bab4-0ce9b8613ba2" />

2 General purpose 8-bit registers(A and B) and an ALU. ALU sums or subtracts the values coming from the registers. With the help of a shared bus(not yet connected) the values are read and written.

<img width="807" height="272" alt="Instruction Register" src="https://github.com/user-attachments/assets/db07f6b4-393b-4df4-a1ac-ed599d032802" />

Instruction register used for storing the current instruction that's being executed.
