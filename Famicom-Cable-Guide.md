### **RetroRosetta Pinout**
<img align="right" src="https://github.com/GrechTech/RetroRosetta/blob/main/Wiki/RRIO.jpeg">  

2x NES Cables + 1x DA15 Famicom cable   

1. RetroRosetta config
   1) Place a jumper cap across row 20 (A and B) of the RetroRosetta header
   1) Place a jumper cap across row 19 (A and B) of the RetroRosetta header
   1) Place a jumper cap across row 18 (A and B) of the RetroRosetta header
   1) Place a jumper cap across row 16 (A and B) of the RetroRosetta header

![](https://github.com/GrechTech/RetroRosetta/blob/main/Wiki/LevelShifter/LSIO.png)
### **LevelShifter Pinout**

1. Level Shifter Power config
   1) Place a jumper cap across the B/3V3 pins of header J6
1. Level Shifter IO config
   1) Place a jumper cap on A1E on header J1
   1) Place a jumper cap on A2E on header J1
   1) Place a jumper cap on A3E on header J1
   1) Place a jumper cap on A4E on header J1
   1) Place a jumper cap on B1E on header J2
   1) Place a jumper cap on B2E on header J2
   1) Place a jumper cap on B3E on header J2
   1) Place a jumper cap on B4E on header J2
   1) Place a jumper cap on B4A on header J1

## Cable Pinout (Looking at cable end)
<img align="right" src="https://github.com/GrechTech/RetroRosetta/blob/main/Wiki/Fami2.png">



\* 5V input pins are on the side of header J6 that is towards the centre of the LevelShifter PCB  
\*\* GND input pins are on the side of header J6 that is towards the edge of the PCB  

1. Level Shifter Input wiring
   1) Connect GND to a GND input pin\*\* 
   1) Connect P1-CUP to B2A on header J1
   1) Connect OUT0 to B1A on header J2
   1) Connect 5V a 5V input pin\*
   1) Connect P2-CUP to B3A on header J1
   1) Connect P2-D0 to A2Y on header J2
   1) Connect P1-D1 to A3Y on header J2
   1) Connect P2-D1 to A4Y on header J2


1. Output wiring [Level Shifter to RetroRosetta Core]
   1) Connect GND of LevelShifter\*\* to RetroRosetta pin 17A
   1) Connect 5V of LevelShifter\* to RetroRosetta pin 19D
   1) Connect 3.3V of LevelShifter to RetroRosetta pin 14A
   1) Connect A1A to RetroRosetta pin 6B [IO19]
   1) Connect A2A to RetroRosetta pin 2B [IO22]
   1) Connect A3A to RetroRosetta pin 5B [IO21]
   1) Connect A4A to RetroRosetta pin 15B [IO25]
   1) Connect B1Y to RetroRosetta pin 17B [IO32] 
   1) Connect B2Y to RetroRosetta pin 8B [IO5]
   1) Connect B3Y to RetroRosetta pin 7B [IO18]  
