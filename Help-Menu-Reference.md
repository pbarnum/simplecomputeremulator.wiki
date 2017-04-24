# Help
This is the output of the help menu within the program.

**0_ _ INP INPut** - Copy the input card into cell number _ _ , and advance the input device to the next card. If the input card is blank, then advance the input device, set the contents of the program counter to 00, and halt the SC processor.

**1_ _ OUT OUTput** - Copy the contents of cell number _ _ onto the output card and advance the output device one card.

**2_ _ ADD ADD** - Add the contents of cell number _ _ to the value of the accumulator.

**3_ _ SUB SUBtract** - Subtract the contents of cell number _ _ from the value of the accumulator.

**4_ _ LDA LoaD Accumulator** - Clear the accumulator and copy the contents of cell number_ _ into the accumulator.

**5_ _ STA STore Accumulator** - Copy the least significant three digits of the accumulator into cell number _ _ .

**6_ _ JMP JuMP** - Place the present value of the program counter into cell 99. Then, change the value of the program counter to correspond to cell number _ _ .

**7_ _ TAC Test ACcumulator** - If the value of the accumulator is negative, change the value of the program counter to correspond to that of cell number _ _ .

**8xy SHF SHiFt** - Shift the accumulator left x digits, and then shift the result right y digits. With all left shifts, zeros enter the accumulator on the right. Similarly, with right shifts, zeros will enter the accumulator on the left.

**9_ _ HLT HaLT** - Replace the value of the program counter with cell number _ _ and then halt the SC processor.