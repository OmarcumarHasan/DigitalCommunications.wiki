Stage 4 Objective : After completing the modular RLE compression system, the next goal was to implement an analysis component that could evaluate the effectiveness of the compression process.
The assignment required that the program not only perform compression but also analyse the input data to identify patterns such as the most and least frequent characters and to compute the overall compression ratio.

Steps I took were as follows: I created a new source file called analysis.c and a matching header file analysis.h.
This module was linked with the main program to run automatically after each compression cycle. Inside analysis.c, I wrote the function analyze_data(const char *input, const char *compressed) which performs the following steps:

* Counts frequency – Creates a frequency table for all 256 ASCII characters and counts how often each appears in the original input.
* Finds extremes – Identifies both the most frequent and least frequent characters.
* Calculates ratio – Uses the formula:
<img width="411" height="68" alt="image" src="https://github.com/user-attachments/assets/48336080-3244-4101-9f28-c766c4275f3e" />
A ratio above 1 means the data was successfully compressed, while a value below 1 indicates expansion.
Displays report – Prints a clear analysis summary with all key results.

Before finishing this stage, I looked up how RLE actually works and watched a few YouTube tutorials to strengthen my understanding.
I learned that RLE works best on data with long repetitive sequences and performs poorly when data alternates frequently. This helped me interpret my own analysis results more clearly seeing exactly why certain inputs compress well while others expand.

Stage 5 Objective:
The next step was to expand how the program could receive input.
The assignment required that the program should not be limited to a single file but should be capable of reading data in four different ways:
* from a file
* from streams
* through command-line arguments
* from hardcoded character arrays
This stage was about flexibility — designing a system that adapts to multiple input sources while maintaining consistent processing and output.

Process: All input functionality was placed inside the input.c file with its declaration in input.h. I modified main.c to detect the input method automatically based on how the user runs the program.

Command-line check : If the program is executed with arguments, it checks whether the argument is a .txt file or plain text.

File reading : If the argument ends with .txt, it uses read_file_input() to open the file, read its contents safely into a buffer, and close it.

Direct string input: If the argument is not a file, it treats it as a direct text string and compresses it immediately.

Fallback case – If no argument is given, it defaults to a hardcoded test string (“AAAABBCCDAA”) for convenience.

My understanding:This approach made the system highly adaptable and realistic.
In professional applications, data can arrive from various sources, and the program must handle all of them safely and efficiently.
By handling command-line arguments, file input, and default cases within the same framework, I ensured the system is flexible, scalable, and reusable for CA 2.

Implementing multiple input modes made the project feel much more complete and user-oriented. It also showed the importance of planning for flexibility early in a software project. By designing the system this way, the same structure can be reused for Huffman encoding later. the only change will be which compression function is called.
This stage also marked the point where the project became fully interactive: it could accept external data, compress it, analyses it, and display measurable results all in one execution.

