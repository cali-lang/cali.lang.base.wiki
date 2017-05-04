# Welcome to the cali.lang.base wiki!

This repository houses the base interpreter for the Cali programming language. This is meant to be the base interpreter to build upon or embed for a more useful coding experience. With that said this project can be used to run code from the command line.

## Building

Cali requires a recent JDK (>= 1.6) and a recent version of ant. To build, simply clone the repo and run ant from the project directory.

```
$ cd cali.lang.base/
$ ant
```

If all went well you should now have a dist directory with the compiled software. Yes, score!

If you want to embed Cali interpreter within another project, all you need to do is grab the .jar file and license files and add them to the new project.

If you'd like to run some Cali code, read on. =)

## Running Cali Code

Although this project is the base interpreter and is missing most common standard library functions one would want, the interpreter is able to execute code and the generated .jar file comes with a program entry point for running a code file from the command line.

After building (see above) you can run the generated .jar files with no args to get the program information.
```
$ cd dist
$ java -jar cali-0.8a.jar 
Cali-Lang Version 1.0
Copyright 2017 Austin Lehman
Apache License Version 2


Error, incorrect number of arguments. Expecting script file name.
```

If you want to run the interpreter tests, run the following command. You should see something like the output below.
```
$ java -jar cali-0.8a.jar tests/interpreter.ca
Running Test [ Cali-Lang Interpreter ]:
 *** (local assignment) Assign variable null. ... PASSED
 *** (local assignment) Assign variable bool. ... PASSED
 *** (local assignment) Assign variable int. ... PASSED

...

 *** (lang date) Date parse. ... PASSED
 *** (lang date) Date format. ... PASSED
 *** (lang date) Date is epoch. ... PASSED

TOTAL: 302 RAN: 302 PASSED: 302 
Elapsed: 0.282s
```

There's also a very basic helloworld.ca file in the examples directory you may run.
```
$ java -jar cali-0.8a.jar examples/helloworld.ca
Wazzzap Cali!

OS Information
	OS Arch: amd64
	OS Name: Linux
	OS Version: 3.13.0-107-generic

...
```

You can create your own Cali code file and run it using the same syntax as used in the first two examples.

