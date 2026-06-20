# 8bit-computer with CRUMB(Work in progress)
### Following Ben Eater's videos

## 1. Clock Module
Simulator
<img width="1063" height="372" alt="Clock Module" src="https://github.com/user-attachments/assets/6424fa5d-71e5-457b-942f-ebdff998a414" />
Real
<img width="2048" height="1536" alt="clock module real" src="https://github.com/user-attachments/assets/c1764f7e-6abf-44ee-ace8-56bed8f1db7b" />

Has 3 555 timers: astable (runs automatically, speed controlled by the potentiometer), monostable (gives a single pulse when you press the button) and bistable (switches between the two modes). The logic gates pick which signal goes to the output.

## 2. Registers and ALU
<img width="800" height="750" alt="Registers and ALU" src="https://github.com/user-attachments/assets/09a1ae7d-7359-4d0b-bab4-0ce9b8613ba2" />

2 General purpose 8-bit registers(A and B) and the ALU. ALU sums or subtracts the values coming from the registers. With the help of a shared bus(not yet connected) the values are read and written.

<img width="807" height="272" alt="Instruction Register" src="https://github.com/user-attachments/assets/db07f6b4-393b-4df4-a1ac-ed599d032802" />

Instruction register used for storing the current instruction that's being executed.

## Extra notes(for simulator)
- The simulator allows wires to overlap pretty easily without taking up a lot of space like in the real life version, so a lot of the wires aren't visible from the top view, however when environment is spun around at an angle they're visible.
- A good idea is to use different colours of wires when a lot are needed in one place. Personal example based on project is connecting the A and B registers to the ALU. When trying to follow the video "Building the ALU" and replicating it in the simulator I got often confused while using one colour to wire everything up like in the video, so the decision to take out those wires and redo them with different colours made everything much easier to assemble.
- It's a good idea not to leave "floating" pins. While building the clock module I ran into issues with the LEDs not working properly at first due to IRST pin "floating" however it was cleared up in the video later on. So although the LED works without grounding in the video and when building the clock module with real parts it is a good practice to not leave "floating" pins, and a must thing to make sure of in the simulator, otherwise it will not work.
- It is important to pay attention to the positive and negative sides of parts like LED's and electrolytic capacitors because they matter when wanting to get the correct outcome.
- The simulator provides you with multiple views of the project, which help with figuring out whether everything is connected as it's supposed to be, especially helpful when something doesn't work and there's a need to find out which specific part isn't working and needs fixing.
 
  <img width="89" height="111" alt="selection" src="https://github.com/user-attachments/assets/ffb1fd3f-e509-4c8b-b132-c7c43232d12a" />


  ## Extra notes(real breadboards)
  - While working with real parts I had the chance to learn some basic soldering. For example: due to the switch not fitting the breadboard properly header pins needed to be attached.
