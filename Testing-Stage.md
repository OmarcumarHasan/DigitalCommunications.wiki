Testing Scenarios: 
To ensure every input option worked correctly, I tested the program in four distinct ways:

1.Default (Hardcoded Input)
When no arguments are given, the program automatically uses the built-in test string "AAAABBCCDAA"
* bash: ../bin/main.exe
1. This verified that the program always has a fallback input and can run independently.

2.Command-Line Input
I tested passing a text string directly as a command-line argument 
* bash: ../bin/main.exe AABBCC
2. The program correctly recognised the argument as direct input, compressed it, and displayed the analysis results.

3.File Input
I then tested reading from an external text file:
* bash: ../bin/main.exe input.txt.
3. The read_file_input() function successfully opened the file, read the data into a buffer, and passed it into the compression module.
