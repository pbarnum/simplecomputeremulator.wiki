# Introduction
Hello, and welcome to the Simple Computer Emulator; written by Patrick Barnum. This user manual is designed to help guide you, the user, through the program in hopes to make you efficient in working with Simple Computer programs.

# Startup
After the program launches, you will first see the program heading that statesL the name of the program, the author, the class, the semester and year. This header will remain in the same position until the program is terminated.

Below the header is the first menu of the program which gives you foru different options. These options read:

    1) Create a new emulation.
    2) Open emulation file.
    3) Help!
    4) Quit program.

Option one creates a new emulation in memory. Option two also creates a new emulation, but extracts information from the file you specified and loads it into the correct item. Option three brings up the Simplw Xomputer operation codes and their definitions, and then returns you to the main menu. Option four takes you out of the program and leaves you with a friendly "Good Bye" note.

# Emulation Menu
After selecting either of the first two options from the Startup menu, this menu is shown:

    1) Create a new emulation.
    2) Open existing emulation.
    3) Edit existing emulation.
    4) Output existing emulation.
    5) Save existing emulation.
    6) Run program.
    7) Help!
    8) Main menu.

# Create New Emulation
If you are coming from the Startup menu, a new emulation is created. Everything is initiaialized with a 0 to prevent it from being filled with random numbers.

If you are trying to create a new emulation from the Emulation menu, it will ask you if you want to save the emulation that currently resides in memory. After agreeing to save or discard, it will bring up the Open File dialog.

# Open File
When opeining a file, you will be asked to type in what file you want to open.

    *Note
        When opening a file, you must enter the extension (.xxx).
        Otherwise, the entire emulator will be set to 0.

After you have opened the file, all the data will load into its place and bring you back to the Emulation menu.

# Edit Emulation Menu
After selcting option three from the Emulator menu, this menu is shown:

    1) Program Counter
    2) Memory
    3) Input Card
    4) Clear Options
    5) Output emulation
    6) Save emulation
    7) Help!
    8) Return to the previous menu

# Edit Program Counter
This directly edits the program counter to a number from 00 to 99. After specifying the program counter, you will be brought back to the Emulation menu.

# Edit Memory
When entering this option, the program will ask you if you want to edit a different cell after each input. Enter "Y" to do so, otherwise enter "N" to edit the next cell. The next question will ask when cell to start in. Enter a cell from 01 to 99.

    *Note
        You will not be able to edit cell number 00 because it is
        protected. Cell 00 will always have the value of 001.

Then enter "Y" to continue editing cells or "N" to stop and return to the Edit menu.

# Edit Input Card
When entering this option, the program will ask you if you want to edit a different cell after each input. Enter "Y" to do so, otherwise enter "N" to edit the next cell. The next question will ask what cell to start in. Enter a cell from 01 to 99.

Then enter "Y" to continue editing cells or "N" to stop and return to the Edit menu.

# Clear Menu
Selecting option 4 from the Edit menu, you will see this:

    1) Memory
    2) Input Card
    3) Output Card
    4) CPU
    5) Clear All
    6) Output All
    7) Return to previous menu

# Clear Memory
This option will reset only the memory cells back to 0.

# Clear Input
This option will reset only the input cells back to 0.

# Clear Output
This option will reset only the output cells back to 0.

# Clear CPU
This option will reset only the CPU back to 0.

This includes the accumulator, the instruction register, and the program counter.

# Clear All
This option will reset the entire emulator back to 0.

# Output Emulation
This option will show the CPU (accumulator, instruction register, and program counter),
every cell in memory, and up to 15 cells from the input and output cards.

    *Note
        If one or both of the input and output cards have more
        than 10 cells filled, the program will show those cells.

# Save Emulation
When saving a file, you will be asked to type in what file you want to save.

    *Note
        When saving a file, you must enter the extension (.xxx).
        Otherwise, the file will still save but with no extension.

After you have saved the file, the program will return to the last menu it was on.

# Run Emulation
This option is only available in the Emulation menu, for after you have done everything you wanted with the current emulation. The program will first ask you if you want to step through the run process. Enter "Y" to step or "N" to run without showing. Next, the program will ask you if you want to change the current position o the program counter to something different. Again, "Y" to change, "N" to skip.

    *Note
        If there is something in the output card, the program
        will ask if you want it deleted before running.

It will then run through the emulation, output the result and return you back to the Emulation menu.

    *Note
        An error message will appear if your program attempts
        to overwrite the memory cell 00. Not before outputting
        the program from where it left off.

# Step Option
This option is to help show you what happens in every step of your emulation program. It executes, then outputs after you hit enter.

# Help
[This is the output of the help menu within the program.](https://github.com/pbarnum/simplecomputeremulator/wiki/Help-Menu-Reference)