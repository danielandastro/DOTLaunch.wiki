# Prerequisites
Dotlaunch relies on the Mono Project, as a result, to use it you need mono installed on your computer, to check if mono is setup correctly, run the commands:
`mono --version` which should output something like this:

`Mono JIT compiler version 5.12.0.309 (2018-02/39d89a335c8 Thu Sep 27 06:54:53 EDT 2018)`
`Copyright (C) 2002-2014 Novell, Inc, Xamarin Inc and Contributors. www.mono-project.com`
	`TLS:           normal`
	`SIGSEGV:       altstack`
	`Notification:  kqueue`
	`Architecture:  amd64`
	`Disabled:      none`
	`Misc:          softdebug `
	`Interpreter:   yes`
	`LLVM:          yes(3.6.0svn-mono-release_60/8b1520c8aae)`
	`GC:            sgen (concurrent by default)`

and `mcs -- version` which should output something like this: `Mono C# compiler version 5.12.0.0`

# Usage
Download the appropriate executables from the releases section

It is worth setting up a launch folder, containing the executables and a 'launch.list' file, the file is required and when launching the executables in the same folder as the file, it will automatically setup and read the catalogue into memory, else you may have to provide a the path to the folder with the launch.list file

# Adding programs
To add a program, simply copy the program subfolder to your launch folder and paste the catalogue string, which should be given with the folder, into the launch.list file accompanying the launch folder. If you open the program subfolder, you should see a file called DOTLaunch.run. 