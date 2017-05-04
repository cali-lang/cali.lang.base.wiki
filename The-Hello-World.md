## Your First Cali-Lang Program (helloworld.ca)

Quick overview. Cali-Lang is an interpreted programming language. This means code is read by the interpreter, and then ran right away. The process of creating a cali program is simply writing code into a .ca file, and then calling cali to run it.

To run a cali program, simply open up a terminal window, navigate to the folder where your cali file (.ca) is located and then run it with the cali command. Here's a simple example.

shell> cali helloworld.ca

Let's create our first cali-lang program. We will start with the simple hello world application just to get familiar. Open up your favorite text editor and create a new file called helloworld.ca. Next, copy and paste the following code and save the file.

```
include sys;

class helloWorld {
	public main(args) {
		msg = "Hello World";
		c.log(msg);
	}
}
```

Now open up a terminal window and navigate to the folder where your helloworld.ca file is located. Once there, run the cali helloworld.ca command shown above. If everything went well, you should see "Hello World" printed to your terminal window.

Congratulations! You have written and ran you first cali-lang program. Next we will cover OOP in cali-lang.