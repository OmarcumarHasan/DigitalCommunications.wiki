#Stage 2 Objective: After confirming that my environment and repository were fully working, the next goal was to design and test the core Run Length Encoding (RLE) compression algorithm.
At this point, my focus was purely on the logic and not on modularity, input handling, or analysis just getting the algorithm to behave correctly.

Process: I began by creating a main.c program inside the src folder that used a hardcoded input string.
The program reads each character of the string in sequence, counts how many times it repeats, and prints the result in the format. I then updated my Make file by making 02 in order to run an .exe file in my bin directory.
For my Output i Observed: 
* Original: AAAABBCCDAA
* Compressed: A4B2C2D1A2
* Stage 2 complete – core algorithm verified.