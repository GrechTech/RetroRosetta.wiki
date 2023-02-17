**Put in Parallel_2P_PP mode in web config**



### **RetroRosetta Pinout**
<img align="right" src="https://github.com/GrechTech/RetroRosetta/blob/main/Wiki/RRIO.jpeg">


1. RetroRosetta config
   1) Place a jumper cap across row 20 (B and C) of the RetroRosetta header
   1) Place a jumper cap across row 19 (A and B) of the RetroRosetta header
   1) Place a jumper cap across row 18 (A and B) of the RetroRosetta header
   1) Place a jumper cap across row 17 (A and B) of the RetroRosetta header
   1) Place a jumper cap across row 16 (A and B) of the RetroRosetta header
   1) Place a jumper cap across row 15 (A and B) of the RetroRosetta header
   1) Place a jumper cap across pins 6B and 7B of the RetroRosetta header

### **LevelShifter Pinout**
![](https://github.com/GrechTech/RetroRosetta/blob/main/Wiki/LevelShifter/LSIO.png)

1. Level Shifter Power config
   1) Place a jumper cap across the B/3V3 pins of header J6
1. Level Shifter IO config
   1) Place a jumper cap on A1E on header J1
   1) Place a jumper cap on A2E on header J1
   1) Place a jumper cap on A3E on header J1
   1) Place a jumper cap on A4E on header J1
   1) Place a jumper cap on A2A on header J1
   1) Place a jumper cap on A3A on header J1
   1) Place a jumper cap on A4A on header J1
   1) Place a jumper cap on B1E on header J2
   1) Place a jumper cap on B2E on header J2
   1) Place a jumper cap on B3E on header J2
   1) Place a jumper cap on B4E on header J2
   1) Place a jumper cap on B2A on header J2
   1) Place a jumper cap on B3A on header J2
   1) Place a jumper cap on B4A on header J2
1. Level Shifter Input wiring [Player 1]
   1) Connect GND (Red / Pin 1 of Player 1) to a GND input pin\*\* 
   1) Connect 5V (Black / Pin 2 of Player 1) to a 5V input pin\*
   1) Connect 5V (Brown / Pin 5 of Player 1) to a 5V input pin\* 
   1) Connect CLK (White / Pin 7 of Player 1) to B1A on header J2
   1) Connect GND (Blue / Pin 8 of Player 1) to a GND input pin\*\* 
   1) Connect DIN (Yellow / Pin 9 of Player 1) to A1Y on header J1

## **Cable Pinout (Looking at cable end)**

\*(5V input pins are on the side of header J6 that is towards the centre of the PCB)

\*\*(GND input pins are on the side of header J6 that is towards the edge of the PCB)

<img align="right" src="https://github.com/GrechTech/RetroRosetta/blob/main/Wiki/DE9.png">

NC = No Connection (Leave Disconnected)

1\. Red – GND  
2\. Black – 5V   
3\. Grey – NC  
4\. Orange – NC  
5\. Brown - 5V   
6\. Green – NC   
7\. White – CLK  
8\. Blue – GND  
9\. Yellow – DIN  

1. Output wiring [Level Shifter to RetroRosetta Core]
   1) Connect GND of LevelShifter\*\* to RetroRosetta pin 20C
   1) Connect 5V of LevelShifter\* to RetroRosetta pin 19D
   1) Connect 3.3V to RetroRosetta to RetroRosetta pin 14A
   1) Connect A1A to RetroRosetta pin 14B 
   1) Connect B1Y to RetroRosetta pin 4B 
