Welcome to the DigitalCommunications wiki!

I have broken The project in couple of stages to make it easier for me to process it.

Stage 1 Objective:The first goal was to set up a clean development environment and a working GitHub repository that would properly track all progress for the Digital Communications RLE assignment.
This involved verifying both the local MSYS2/GCC toolchain and the remote Git repository connection before writing any code.
Repository Setup

Initially, I attempted to reuse my Programming 2 repository for this assignment. However, after making a few commits and pushes, it became clear that the existing configuration wasn’t ideal — the structure and previous branches caused conflicts and confusion.

To avoid unnecessary issues and maintain a clean history for grading, I decided to create a new dedicated repository called “Digital Comm”.

I also gave repository access to my mento/ my lecturers who was assisting me, so He could view my progress directly.

By structuring the project this way, I showed the professionalism expected of a software engineer ensuring that every step was visible and open to real time feedback, while also helping me spot errors, monitor my progress, and improve my proficiency with GitHub.

Once the new repository was created and linked to my local MSYS2 environment, I structured it as follows:                                                       

1. Digital_Comm/
1. │   ├── src/
1. │   ├── include/
1. │   └── bin/
1. └── README.md
1. ***


This structure follows professional engineering practice — keeping source code, header files, and build outputs separate for clarity.
First Test Program

To confirm that the environment and Git pipeline were working, I wrote a simple “Hello to Mark from Omar” program in C and committed it to the repository.

Then i made a make file in order to execute and store the .exe file in my bin directory

