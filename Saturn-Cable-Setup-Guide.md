# ![](Aspose.Words.79935bd9-d95e-407f-809d-0d7d93b3d26d.001.jpeg)**Saturn**
\*(5V input pins are on the side of header J6 that is towards the centre of the PCB)

\*\*(GND input pins are on the side of header J6 that is towards the edge of the PCB)

Requires system to be set in Web Config

### **RetroRosetta Pinout**

<img align="left" src="https://github.com/GrechTech/RetroRosetta/blob/main/Wiki/RRIO.jpeg">

1. RetroRosetta config
   1) Place a jumper cap across row 20 (A and B) of the RetroRosetta header 
   1) Place a jumper cap across row 19 (A and B) 
   1) Place a jumper cap across row 17 (A and B) 
1. [1 Player Only] RetroRosetta config
   1) Place a jumper cap across row 16 (A and B)
   1) Place a jumper cap across row 15 (A and B)
   1) Place a jumper cap across row 12 (A and B)
   1) Place a jumper cap across row 6 (A and B)
   1) Place a jumper cap across row 5 (A and B)
   1) Place a jumper cap across row 2 (A and B)


![](https://github.com/GrechTech/RetroRosetta/blob/main/Wiki/LevelShifter/LSIO.png)
### **LevelShifter Pinout**

1. Level Shifter Power config
   1) Place a jumper cap across the B/5V pins of header J6
   1) [2 Player] Place a jumper cap across the C/5V pins of header J6
   1) Place a jumper cap across the D/3V3 pins of header J6
1. Level Shifter IO config
   1) Place a jumper cap on A1E on header J1
   1) Place a jumper cap on A2E on header J1
   1) Place a jumper cap on A3E on header J1
   1) Place a jumper cap on A4E on header J1
   1) Place a jumper cap on B1E on header J2
   1) Place a jumper cap on B2E on header J2
   1) Place a jumper cap on B3E on header J2
   1) Place a jumper cap on B4E on header J2
   1) [2 Player] Place a jumper cap on C1E on header J3
   1) [2 Player] Place a jumper cap on C2E on header J3
   1) [2 Player] Place a jumper cap on C3E on header J3
   1) [2 Player] Place a jumper cap on C4E on header J3
   1) Place a jumper cap on D1E on header J4
   1) Place a jumper cap on D2E on header J4
   1) Place a jumper cap on D3E on header J4
   1) Place a jumper cap on D4E on header J4
   1) Place a jumper cap on A3A on header J4
   1) Place a jumper cap on A4A on header J4
   1) [1 Player Only] Place a jumper cap on A2A on header J1
   1) [1 Player Only] Place a jumper cap on D3A on header J1
   1) [1 Player Only] Place a jumper cap on D4A on header J1
### **Cable Pinout (Looking at cable end)**
<img align="right" src="https://github.com/GrechTech/RetroRosetta/blob/main/Wiki/Saturn.png">

\*(5V input pins are on the side of header J6 that is towards the centre of the PCB)  

\*\*(GND input pins are on the side of header J6 that is towards the edge of the PCB)  

1) Black – 5V
1) White – U 
1) Grey – D
1) Blue – TH
1) Green – TR
1) Yellow – TL 
1) Orange – R 
1) Red – L 
1) Brown – GND
1. Level Shifter Input wiring [Player 1]
   1) Connect 5V (Black / Pin 1 of Player 1) to a 5V input pin \*
   1) Connect D1 (White / Pin 2 of Player 1) to B1Y on header J2
   1) Connect U1 (Grey / Pin 3 of Player 1) to B2Y on header J2
   1) Connect TH1 (Blue / Pin 4 of Player 1) to D1**A** on header J1
   1) Connect TR1 (Green / Pin 5 of Player 1) to D2**A** on header J1
   1) Connect TL1 (Yellow / Pin 6 of Player 1) to A1Y on header J4
   1) Connect R1 (Orange / Pin 7 of Player 1) to B3Y on header J2
   1) Connect L1 (Red / Pin 8 of Player 1) to B4Y on header J2
   1) Connect GND (Brown / Pin 9 of Player 1) to a GND input pin\*\* 

1. Level Shifter Input wiring [Player 2]
   1) Connect 5V (Black / Pin 1 of Player 2) to a 5V input pin \*
   1) Connect D2 (White / Pin 2 of Player 2) to C1Y on header J2
   1) Connect U2 (Grey / Pin 3 of Player 2) to C2Y on header J2
   1) Connect TH2 (Blue / Pin 4 of Player 2) to D3**A** on header J1
   1) Connect TR2 (Green / Pin 5 of Player 2) to D4**A** on header J1
   1) Connect TL2 (Yellow / Pin 6 of Player 2) to A2Y on header J4
   1) Connect R2 (Orange / Pin 7 of Player 2) to C3Y on header J2
   1) Connect L2 (Red / Pin 8 of Player 2) to C4Y on header J2
   1) Connect GND (Brown / Pin 9 of Player 2) to a GND input pin\*\* 

1. Output wiring [Level Shifter to RetroRosetta Core]
   1) Connect GND of LevelShifter\*\* to RetroRosetta pin 18A
   1) Connect 5V of LevelShifter\* to RetroRosetta pin 19D
   1) Connect 3.3V to LevelShifter to RetroRosetta pin 14A
   1) Connect A1A to RetroRosetta pin 13B 
   1) Connect B1A to RetroRosetta pin 8B 
   1) Connect B2A to RetroRosetta pin 4B 
   1) Connect B3A to RetroRosetta pin 1B 
   1) Connect B4A to RetroRosetta pin 7B 
   1) Connect D1Y to RetroRosetta pin 18B 
   1) Connect D2Y to RetroRosetta pin 14B 
   1) [2 Player] Connect C1A to RetroRosetta pin 5B 
   1) [2 Player] Connect C2A to RetroRosetta pin 6B 
   1) [2 Player] Connect D3Y to RetroRosetta pin 12B 
   1) [2 Player] Connect D4Y to RetroRosetta pin 10B 
   1) [2 Player] Connect A2A to RetroRosetta pin 16B 
   1) [2 Player] Connect C3A to RetroRosetta pin 15B 
   1) [2 Player] Connect C4A to RetroRosetta pin 2B 
1. Software Config
   1) Follow general BlueRetro instructions to connect to the Web Config 
   1) Go to Advance Config
   1) Set System from AUTO to Saturn
