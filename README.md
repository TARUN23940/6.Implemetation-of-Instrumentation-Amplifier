# 6.Implemetation-of-Instrumentation-Amplifier
**Aim:**
To implement Instrumentation-Amplifier-using-Op-amp

**APPARATUS REQUIRED:**
S.No	Name of the Apparatus	Range	Quantity
1.	Function Generator	3 MHz	1
2.	DSO	30 MHz	1
3.	Dual RPS	(0 – 30) V	2
4.	Op-Amp	µA741	3
5.	Bread Board		1
6.	Resistors	1K,10K,2.2K	1,4,2
7.	Connecting wires and probes	As required	

**THEORY:**

An instrumentation amplifier is the intermediate stage of a instrumentation system. The signal source of the instrumentation amplifier is the output of the transducer. Many transducers output do not have the ability or sufficient strength to drive the next following stages. Therefore, instrumentation amplifiers are used to amplify the low-level output signal of the transducer so that it can drive the following stages such as indicator or displays.
The major requirements of a instrumentation amplifier are precise, low-level signal amplification where low-noise, low thermal and time drifts, high input resistance & accurate closed-loop gain, low power consumption, high CMRR & high slew rate for superior performance.
The output of Instumentation amplifier is given by
            Vo = RF/R1[1+ 2R’/R][V2-V1]
 

  
**PROCEDURE:**

1.	Select the entire resistor with the same value. Let R be the gain varying resistor with different values of resistance for simplicity let R be a constant value.
2.	Connect the circuit as shown in the circuit diagram.
3.  + Vcc and - Vcc supply is given to the power supply terminal of the Op-Amp IC.
4.	Give the input V1 and V2 to the non-inverting terminals of first & second op-amp respectively.
5.	By varying the value of RG, measure the output voltage for common mode and differential mode operation. Since RG is selected as constant value, provide different input value of V1 and V2.
6.	Check the theoretical value with the experimental value.
7.	The output voltage is obtained in the Multimeter and the input and output voltage waveforms are plotted in a graph sheet.


  **CIRCUIT DIAGRAM**
<img width="1599" height="1039" alt="image" src="https://github.com/user-attachments/assets/919a5809-4e9c-4a91-94bb-73dc81cdb0c9" />


  **MODEL GRAPH:**
<img width="1475" height="1080" alt="image" src="https://github.com/user-attachments/assets/87d47581-da3a-4740-b577-4216f172a788" />


  **TABULATION:**
 <img width="1566" height="1080" alt="image" src="https://github.com/user-attachments/assets/f3efa569-4f06-408c-a53f-180648af8c24" />


**MODEL CALCULATION:**
<img width="1457" height="301" alt="image" src="https://github.com/user-attachments/assets/e9fb90aa-2881-4fa1-9a00-b81fd3a2b97b" />

**GRAPH**
<img width="1296" height="1600" alt="image" src="https://github.com/user-attachments/assets/a12d1c30-80bf-48cd-b97f-ef9972b6ec98" />




**RESULT:**
Thus a Instrumentation Amplifier was implemented using op-amp IC 741.
 

