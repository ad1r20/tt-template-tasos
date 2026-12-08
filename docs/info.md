<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

This is a small combinational demo design, built in Wokwi, for teaching assistants to show the Tiny Tapeout flow end to end.

Set all inputs ui[7:0] low. Expected outputs: uo[3:0] = 1111, uo[6:4] = 000, uo[7] = 1.

Toggle each of ui[0]–ui[3] in turn. The matching output uo[0]–uo[3] should go low while its input is high.

Toggle ui[4] and ui[5]. The matching outputs uo[4] and uo[5] should follow them.

Try all four combinations of ui[6] and ui[7]:

ui[7]	ui[6]	uo[6]	uo[7]
0	     0	   0	   1
0	     1	   1	   0
1	     0	   0	   0
1	     1	   1	   1

## External hardware

None. The demo board's DIP switches and 7-segment display are enough.
