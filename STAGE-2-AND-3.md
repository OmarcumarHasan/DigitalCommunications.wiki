#Stage 2 Objective: After confirming that my environment and repository were fully working, the next goal was to design and test the core Run Length Encoding (RLE) compression algorithm.
At this point, my focus was purely on the logic and not on modularity, input handling, or analysis just getting the algorithm to behave correctly.

Process: I began by creating a main.c program inside the src folder that used a hardcoded input string.
The program reads each character of the string in sequence, counts how many times it repeats, and prints the result in the format. I then updated my Make file by making 02 in order to run an .exe file in my bin directory.
For my Output i Observed: 
* Original: AAAABBCCDAA
* Compressed: A4B2C2D1A2
* Stage 2 complete – core algorithm verified.

From my Understanding: This confirmed that the fundamental RLE logic worked as expected, The program reads sequentially through the string.
Consecutive identical characters are counted.
When a new character appears, it prints the previous character and count.
The counter resets after every change.
This exercise also demonstrated the basic lossless compression principle — removing redundancy while preserving all data.

Stage 3 Objective:After confirming that the core RLE logic worked, I moved on to reorganising the project into multiple C files to make it easier to maintain, test, and later extend for Huffman Encoding in CA2.
The goal was to separate each responsibility into its own module and ensure everything could be built and linked correctly using my Makefile with targets 01, 02, and 03.
Repository Structure:
Digital comms/
* ├── src/
* │   ├── sample.c
* │   ├── main.c
* │   ├── input.c
* │   ├── analysis.c
* │   ├── rle.c
* │   └── rle_main.c
* ├── include/
* │   ├── input.h
* │   ├── analysis.h
* │   └── rle.h
* └── bin/

This stage was all about moving from a single hardcoded file to a structured software build. I had to ensure each .c file compiled independently but could still link together successfully via the headers. The Make file now controls exactly what gets built and tested at each stage.

Reflection: This step taught me the importance of linking, modularity, and build management. At first, having multiple rle.c files caused linking confusion, but splitting the roles between rle.c (library) and rle_main.c (test driver) solved it neatly.
Now, I can test the RLE function separately before integrating it into the main workflow which is a standard professional practice in software engineering.
