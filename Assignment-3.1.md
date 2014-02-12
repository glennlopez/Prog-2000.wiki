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
> Assuming you're the kind of software eng. that doesnt make use of psuedocode, flowcharts and get payed by the hour... I suppose you can use it as an excuse for debugging errors out of your software. However, if you're on a salary payrol, know how to create mind-maps to organize your algorithm and would like to get work done asap for an early vacation you should probably consider using http://www.sublimetext.com/ 

5) Write a simple C program using a while loop that will count up from 0 to 10. Single step
through the program and look at your count variable in the WATCH window, as it counts.
<br />
<br /> 
<br /> 
<br /> 
<br /> 
<br /> 




6) Write a simple C program using a while loop that will count down from 10 to 0. Single step
through the program and look at your count variable in the WATCH window, as it counts.
<br />
<br />
<br /> 
<br /> 
<br /> 
<br /> 
<br /> 



