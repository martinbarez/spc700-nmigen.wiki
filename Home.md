This is just a way to keep some log without filling up the readme.

## 13/04/2021
I'm moving! I found a job back home and changing countries takes some time so I haven't been able to work on this a lot.

In these two weeks I've basically realized that not all instructions worked as I supposed to, so I changed how the opcode is fetched and the first execute cycle, then wrote the multiplier and now the divider. I believe they are cycle accurate so I'm quite happy with them. I also wrote the whole list of instructions by their addressing mode so I'll know a bit better where to continue.

There is still some small stuff I have to fix (flags) or adjust (optimizing software wise) but everything seems to be fitting in it's place like pieces of a puzzle. It was actually one fear I had when I started the project; I have neither written a CPU before nor done anything more than a blinky in nMigen. Until now.

## 31/03/2021
I've been writing the ALU for the last days and in that time I've discovered some stuff.
* A bunch of tests made by blargg when he wrote his emulator. They are completely undocumented so maybe I can write something about them
* A document which looks like a starting point for Anomie's docs, but contains pseudocode for most functions (with it on hand I've looked if I could find other sources for it but there don't seem to be any)
* That the SPC is little endian.

I discovered that last point with the ALU mostly finished and because I don't hate myself enough to neither write it again nor perform all the calculations in little endian, I've just let it as it is and made a wrapper that inverts the endianness from inputs and outputs. Not that this is really special, but worth commenting if anyone wonders.
Apart from that, the ALU is completely combinatorial and has its own formal verification so I can just assume correctness when I verify the core. For now I've implemented the 16 most basic ops, still missing some complex, double width and bit manipulation ops.
With the ALU being stateless I'm not sure how I'm going to implement the multicycle instructions.

I've thought about what I said last time about simplifying the code and I've decided not to. I prefer to set every signal explicitly every cycle.

## 28/03/2021
I've just pushed the first commit and there are a few things I want to comment on.
##### Before starting
First thing is that I'm targeting Blargg's snes_spc library, _snes_spc-0.9.0_. I want my core to be 1 to 1 and as far as I know, that is the _simplest_ implementation that does that.

As a starting point I implemented some demo in Python, it only jumped trough RAM but at least I could check the file structures (spc, wave) and some instructions. I checked it against [this js player](https://github.com/hufman/spc700js). It is a JavaScript project that parses a file with instructions, generates JavaScript and then lets you jump trough RAM to debug it. It is pretty accessible.

##### Documentation
This mainly refers to the SPC-700 documentation, not this specific project. I've tried to gather information and most of it has disappeared from the (open) internet. All emulation and reverse engineer efforts were done a long time ago, so it unsurprising. I've still managed to find a lot of stuff, and when I'm done with everything I'll push them to the same repo. 

##### Formal verification
Since I've never done formal verification before and a CPU is quite complex, I'm following [Robert Baruch's tutorial](https://github.com/RobertBaruch/n6800). I've made some changes, mainly that I count the opcode read as part of the instruction.

To formally verify my core and format the code, run `ver.sh` with the instruction
```bash
./ver.sh absolute.JMP
```

##### Code
I just started and wanted to push this out there, but I have some work to do on code reusability before I can continue. I also have to implement the ALU which will help simplify some stuff.

`registers.py` has some declarations for registers. I wish I could use some defined structure. nMigen has layouts and records, but [they'll be deprecated at some point](https://github.com/nmigen/nmigen/pull/368#issuecomment-655350307) so I prefer to wait.

I'm implementing the instructions by adressing mode (the other option would be by type). There are two reasons for it, the first is that I feel there is more complexity and thus, lines of code, in how the data is read and written than just the processing, and also that I find it easier to discern a MOV and a DEC with the same adressing mode in the same file than the 41 MOVs there are.

I'm using isort and black to format the code.
