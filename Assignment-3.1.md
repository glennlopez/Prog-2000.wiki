# THIS WILL BE IN YOUR FINAL EXAM (100% Guarantee or your money back... www.willbeinyourfinalexam.com/willbe_there_i_can_guaranteeIT0110111 .com/is going to be there 1-800-255-willbeintyourfinalexam.com) 

1) What value does num2 contain if the following statements are executed?
<br />unsigned char num1, num2;
<br />num1=0xA5;
<br />num2=num1 & 0xF0;
<br />

> <br />Using & as an **AND** operator we get..
> <br />A5 = 1010 0101 _(Hex to Binary)_
> <br />F0 = 1111 0000 _(Hex to Binary)_
> <br />--------------
> <br />     1010 000 = **A0**
<br />

2) What value does num2 contain if the following statements are executed?
<br />unsigned char num1, num2;
<br />num1=0x66;
<br />num2=num1 | 0xF0;
<br />

> <br />Using | as an **OR** operator we get..
> <br />66 = 0110 0110 _(Hex to Binary)_
> <br />F0 = 1111 0000 _(Hex to Binary)_
> <br />--------------
> <br />     1111 0110 = **F6**
<br />

3) What value does num1 contain if the following statements are executed?
<br />unsigned char num1=0x79;
<br />num1&=0x0F;
<br />

> <br />Using &= as an **AND** operator we get..
> <br />79 = 0111 1001 _(Hex to Binary)_
> <br />0F = 0000 1111 _(Hex to Binary)_
> <br />--------------
> <br />     0000 1001 = **09**
<br />


4) What is a “WATCH” Window and why would you use it?
<br />
> Watch Window lets you know what is going on step-by-step (rather, memory execution by memory execution) or line by line of what your code/firmware is doing. [Fact: Since your code is held in non-volatile memory devices such as ROM, EPROM, or flash memory it is officially called a FIRMWARE. Software is what you get when you have a Kernel to Hardware translation happening.]

5 and 6) Write a simple C program using a while loop that will count up from 0 to 10. Single step
through the program and look at your count variable in the WATCH window, as it counts. <b>There's a bad-ass way to do this if you want to impress your friends at: </b> (https://github.com/glennlopez/Cpp.Playground/blob/master/c%2B%2B%20tricks/whileLoop_decrementArgument.cpp)
<br /> It should be noted that "!=" should NOT be used at every iteration loop scenario. Use your jugement. >= or <= are sometimes better.
> unsigned char glenn = 0;<br /> 
> while (glenn !=10) <br /> 
> {<br /> 
> glenn ++;<br /> 
> }<br /> 
<br />
> unsigned char glenn = 10;<br /> 
> while (glenn !=0) <br /> 
> {<br /> 
> glenn --;<br /> 
> }

Bitwise operators can be tricky, if this doesnt help heres a video explaining what why are...
http://youtu.be/HB0TFkQATBo