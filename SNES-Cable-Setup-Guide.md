### **RetroRosetta Pinout**
<img align="right" src="https://github.com/GrechTech/RetroRosetta/blob/main/Wiki/RRIO.jpeg">

1. RetroRosetta config
   1) Place a jumper cap across row 20 (B and C) of the RetroRosetta header
   1) Place a jumper cap across row 19 (A and B) of the RetroRosetta header
   1) Place a jumper cap across row 18 (A and B) of the RetroRosetta header
   1) Place a jumper cap across row 16 (A and B) of the RetroRosetta header
   1) Place a jumper cap across row 15 (A and B) of the RetroRosetta header
   1) Place a jumper cap across row 5 (A and B) of the RetroRosetta header
   1) [1 Player Only] Place a jumper cap across row 2 (A and B) of the RetroRosetta header
   1) [1 Player Only] Place a jumper cap across row 7 (A and B) of the RetroRosetta header


![](https://github.com/GrechTech/RetroRosetta/blob/main/Wiki/LevelShifter/LSIO.png)
### **LevelShifter Pinout**

1. Level Shifter Power config
   1) Place a jumper cap across the B/3V3 pins of header J6
1. Level Shifter IO config
   1) Place a jumper cap on A1E on header J1
   1) Place a jumper cap on A2E on header J1
   1) Place a jumper cap on A3E on header J1
   1) Place a jumper cap on A4E on header J1
   1) Place a jumper cap on A3A on header J1
   1) Place a jumper cap on A4A on header J1
   1) Place a jumper cap on B1E on header J2
   1) Place a jumper cap on B2E on header J2
   1) Place a jumper cap on B3E on header J2
   1) Place a jumper cap on B4E on header J2
   1) Place a jumper cap on B4A on header J1
   1) [1 Player Only] Place a jumper cap on A2A on header J3
   1) [1 Player Only] Place a jumper cap on B3A on header J3

## Cable Pinout (Looking at cable end)
Credit to “Author: User:Ewok” of consolemods.org for the pinout diagram.

<img align="right" src="https://github.com/GrechTech/RetroRosetta/blob/main/Wiki/SNES.png">

NC = No Connection (Leave Disconnected)

1\. Green (OEM: White) – 5V  
2\. Yellow – Clock  
3\. White (OEM: Orange) – Latch  
4\. Red – Data  
5\. NC  
6\. NC  
7\. Black (OEM: Brown) – Ground  

NOTE: For NTSC only setups, the Resistor PCB can be ignored entirely, with all connections direct from the cable to the board  
\* 5V input pins are on the side of header J6 that is towards the centre of the LevelShifter PCB   
\*\* GND input pins are on the side of header J6 that is towards the edge of the PCB  

1. Level Shifter Input wiring [Player 1]
   1) Connect 5V (Green / Pin 1 of Player 1) to a 5V input pin\*
   1) Connect Clock1 (Yellow / Pin 2 of Player 1) to the Resistor PCB, then to B2A on header J1
   1) Connect Latch1 (White / Pin 3 of Player 1) to the Resistor PCB, then to B1A on header J2
   1) Connect Data1 (Red / Pin 4 of Player 1) to A1Y on header J2
   1) Connect GND (Black / Pin 7 of Player 1) to a GND input pin\*\* 

1. Level Shifter Input wiring [Player 2]
   1) Connect 5V (Green / Pin 1 of Player 2) to a 5V input pin\*
   1) Connect Clock2 (Yellow / Pin 2 of Player 2) to the Resistor PCB, then to B3A on header J1
   1) Connect Data2 (Red / Pin 4 of Player 2) to A2Y on header J2
   1) Connect GND (Black / Pin 7 of Player 2) to a GND input pin\*\* 

1. Output wiring [Level Shifter to RetroRosetta Core]
   1) Connect GND of LevelShifter\*\* to RetroRosetta pin 17A
   1) Connect 5V of LevelShifter\* to RetroRosetta pin 19D
   1) Connect 3.3V of LevelShifter to RetroRosetta pin 14A
   1) Connect A1A to RetroRosetta pin 6B [IO19]
   1) [2 Player] Connect A2A to RetroRosetta pin 2B [IO22]
   1) Connect B1Y to RetroRosetta pin 17B [IO32] 
   1) Connect B2Y to RetroRosetta pin 8B [IO5]
   1) [2 Player] Connect B3Y to RetroRosetta pin 7B [IO18]  
