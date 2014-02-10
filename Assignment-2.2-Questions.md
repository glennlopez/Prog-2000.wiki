What is the purpose of the preprocessor directive “# include”? 

> The preprocessor examines the code before actual compilation of code begins (akin to dependencies with respect to Bash scripting) and resolves all these directives before any code is actually compiled. These include files can be anything from identifiers to subroutines that are commonly used within the project. To save code-space (code golfing) we create a library or header files (.h) and '#include' them in the preprocessor directive.

 
Provide one reason why you would include the “ez8.h” header file in your programs if you 
will access PORTS in your programs? 

> If we dont include ez8.h, the code wouldn't compile because the compiler wouldn't know what to make of PAIN, PAOUT, etc.. hell, you wouldn't be able to do anything so thats every reason in one sentence.

 
What is “main()” in a C program? 

> "main()" contains instructions that tell the uC to carry out whatever instructions you want (it's not required to do anything). All C language programs require a main() function; it doesn't really have to do anything other than be present inside your C source code.
 

Describe one difference between a “char” and an “int” variable?  

> Char = CHARacter (numbers and letters) | int = INTiger (numbers only). As you can see, they are both integral types. A Char typically holds less values, the range of Char is from 0-255 while that of int is from -2147483647-1 to 2147483647
 

What is the effect of this statement in your C program: #define PI 3.14159 ? 

> This define statement will translate every occurrence of the Constant 'PI' in the program to the floating-point integer '3.14159'
 
For the following C statements, describe the actions that take place: int value; 
 value=0x1a; 
> Variable "value" is assigned a value of 0x1a 
 
How does “value1” differ from “value2”: int value1; 
 unsigned int value2; 

> value1 can contain negative integers where as value2 is unsigned so it will not be possible to store negative integers in this variable.

How does a breakpoint affect the operation of your program and why would you use it?
> Breakpoints don't get compiled so it does nothing. You can use it like a pro to disable an entire function when debugging/testing code (refer to my lab3_1.c and use deductive reasoning) //--see me if still unsure