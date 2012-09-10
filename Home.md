## Welcome to **fpgasm**!

Also welcome to the bleeding edge. The syntax is stable, so your code should require no changes as the compiler is updated. The code and some test projects are in the download are.  See [What is this](http://github.com/stacksmith/fpgasm/wiki/What-is-this) and [Getting Started](http://github.com/stacksmith/fpgasm/wiki/Getting-Started); also, [Legal Notes](http://github.com/stacksmith/fpgasm/wiki/Legal-Notes).  Also see the Documentation [Table Of Contents](http://github.com/stacksmith/fpgasm/wiki/Table-ogf-Contents).

In the meantime, see [my blog at fpgarelated.com](http://www.fpgarelated.com/showarticle/39.php) to see why I wrote **fpgasm**.  And look below for a glimpse of **fpgasm**.

**fpgasm** in a nutshell
------------------------
This is a basic tool thats allows you to define and instantiate modules.  Each [module](http://github.com/stacksmith/fpgasm/wiki/Module) contains [instances](http://github.com/stacksmith/fpgasm/wiki/Module) of other modules, along with [location](http://github.com/stacksmith/fpgasm/wiki/Location) and [Wiring](http://github.com/stacksmith/fpgasm/wiki/Wiring) information.  That's pretty much it.  Eventually, your 'top' module solves your problem.

There is a little more to it.  Each module exposes "input" and "output" pins (that later will be wired up).  And there is a way to parametrize modules so that different instances of, say, a LUT, can initialize it with different values to create your logic.

Here is a simple example of a module.  This module defines 4 pushbuttons on my Digilent Spartan S3 board:

	//================================    
	// Digilent Spartan S3 Demo board
	// 4 pushbuttons
	//================================
	Buttons() output:(OUT0,OUT1, OUT2, OUT3 ) {
	  button0 InSimple loc:M13; //M13 is the FPGA pin - no ucf files needed.
	  wire button0's OUT to my OUT0 ; //We know that InSimple declares an OUT pin
	  button1 InSimple loc:M14;
	  wire button1 OUT to my OUT1 ;
	  button2 InSimple loc:L13;
	  wire his OUT to my OUT2 ; //his refers to button2
	  button3 InSimple loc:L14;
	  wire his OUT to my OUT3 ; //now his refers to button3
	}
Note the wiring syntax.  Module **InSimple**, a simple input port, declares a pin **OUT**.  So we literally wire the instance's **OUT** pin to our own output pin.  You can optionally use the posessive **'s** to make your code more readable.  The module's own pins are called **my** or **our**.  **His** (or **her**) refers to the last instance declared, for convenience.


**loc:M13** is a simple **name:value** asignment for the instance.  It implies an absolute location.  Because of that, only one instance of Buttons is possible.  We can invoke it so:

	//
	Top() {
	  buttons Buttons;
	}

Imagine a similar module called **Leds**, with four LEDs, exposing four input pins.  We can wire it up like this:

	//
	Top() {
	  button Buttons;
	  led Leds;
	  wire button OUT0 to his IN0;   //his refers to led
	  wire button OUT1 to led's IN1; //same here
	  wire button OUT2 to led IN2;   //'s is optional
	  wire button OUT3 to his IN3;
	}

This is an actual circuit that lights leds when buttons are pressed.

It's a bit repetitive, so let me show you a shortcut:

	//================================    
	// Digilent Spartan S3 Demo board
	// 4 pushbuttons
	//================================
	Buttons() output:(OUT[4] ) {
	  button0 InSimple loc:M13;
	  wire his OUT to my OUT[0] ;
	  button1 InSimple loc:M14;
	  wire his OUT to my OUT[1] ;
	  button2 InSimple loc:L13;
	  wire his OUT to my OUT[2] ;
	  button3 InSimple loc:L14;
	  wire his OUT to my OUT[3] ; 
	}

**OUT** is now a bus, with 4 wires.  In the spirit of verilog, we can refer to it with a subscript-like notation.  Assuming we fix Leds the same way, we can say:

	//
	Top() {
	  button Buttons;
	  led Leds;
	  wire button's OUT[0:3] to led's IN[0:3];
	}

Buses can be wired to each other on a single line!

Now let me show you how to use parameters.  Let's revisit the Buttons module definition, and set it up to allow different IO standards, such as **LVTTL** or **LVCMOS33**.

	//================================    
	// Digilent Spartan S3 Demo board
	// 4 pushbuttons
	//================================
	Buttons() output:(OUT[4] ) {
	  button0 InSimple loc:M13 std:LVTTL;
	  wire his OUT to my OUT[0] ;
	  button1 InSimple loc:M14 std:LVTTL;
	  wire his OUT to my OUT[1] ;
	  button2 InSimple loc:L13 std:LVTTL;
	  wire his OUT to my OUT[2] ;
	  button3 InSimple loc:L14 std:LVTTL;
	  wire his OUT to my OUT[3] ; 
	}

Now the buttons will be instantiated to support **LVTTL** io standard.  To make it more generic, we can parametrize the values of **std** like this:

	//================================    
	// Digilent Spartan S3 Demo board
	// 4 pushbuttons
	//================================
	Buttons(level) output:(OUT[4] ) {
	  button0 InSimple loc:M13 std:!level!;
	  wire his OUT to my OUT[0] ;
	  button1 InSimple loc:M14 std:!level!;
	  wire his OUT to my OUT[1] ;
	  button2 InSimple loc:L13 std:!level!;
	  wire his OUT to my OUT[2] ;
	  button3 InSimple loc:L14 std:!level!;
	  wire his OUT to my OUT[3] ; 
	}

Now we will need to set **level** parameter when instantiating **Buttons** like this:

	//
	Top() {
	  button Buttons level:LVTTL;
	  led Leds;
	  wire button's OUT[0:3] to led's IN[0:3];
	}

Not setting level is considered an error.  To make it optional, we can introduce a default value in the **Buttons** definition like this:

	//
	Buttons(level:LVTTL) output:(OUT[4] ) {
	  button0 InSimple loc:M13 std:!level!;
	  ...

Now we can explicitly set the **level** or default to **LVTTL** without setting it.


	//
	  button Buttons level:LVCMOS33;
	    or
	  button Buttons;  //defaults to LVTTL




