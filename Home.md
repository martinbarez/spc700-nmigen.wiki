This is just a way to keep some log without filling up the readme.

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
