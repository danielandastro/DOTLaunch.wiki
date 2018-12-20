# Step 1
To add your program to a dotlaunch catalogue, you must start by taking your raw C# source files and processing them: take the file containing your main program and rename the file
Ex. Program.cs ---> DOTLaunch.run

This is the file DotLaunch will look for when starting the program
# Step 2
Next, create a folder, using a unique name, we suggest something like yourappname_dotlaunch, but really it can be anything. This folder should contain the DOTLaunch.run file, as well as any DLLs or other source files, the DOTLaunch.run file will be compiled using the MCS on runtime.
# Step 3
Finally, you must provide a catalogue string, containing the name of you app in this format
youappname:yourappsubfolder
# Step 4
The end user must paste the subfolder into their launch folder, and append the launch.list file, contained in the same folder with your catalogue string.