Stage 4 Objective : After completing the modular RLE compression system, the next goal was to implement an analysis component that could evaluate the effectiveness of the compression process.
The assignment required that the program not only perform compression but also analyse the input data to identify patterns such as the most and least frequent characters and to compute the overall compression ratio.

Steps I took were as follows: I created a new source file called analysis.c and a matching header file analysis.h.
This module was linked with the main program to run automatically after each compression cycle. Inside analysis.c, I wrote the function analyze_data(const char *input, const char *compressed) which performs the following steps:

* Counts frequency – Creates a frequency table for all 256 ASCII characters and counts how often each appears in the original input.
* Finds extremes – Identifies both the most frequent and least frequent characters.
* Calculates ratio – Uses the formula:
<img width="411" height="68" alt="image" src="https://github.com/user-attachments/assets/48336080-3244-4101-9f28-c766c4275f3e" />

