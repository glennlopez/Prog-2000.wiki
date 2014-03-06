8.1 How does a pointer constant differ from a pointer variable? Give an example of 
each from the program in this lab.

> If a **pointer** is an address, then we can say that a **pointer variable** is just a variable that can store an address. A **pointer constant** is a pointer that cannot change the address that its holding. Once a pointer constant points to a variable then it cannot point to any other variable.

>**Example of Pointer Variable:** `char* p_mystr=mystr;` <br>
>**Example of Pointer Constant:** 


8.2 How does mystr differ from mystr[2]? What data type is each variable? 


8.3 What is wrong with this assignment?: p_mystr = mystr[2]; 


8.4 Why is this assignment correct?: *p_mystr= mystr[2]; 


8.5 Define the following terms: source code, debug, pointer, array element, string constant.