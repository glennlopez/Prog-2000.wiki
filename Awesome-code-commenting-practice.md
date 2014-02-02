`/*-- function --*/ `
`code(){}`
`/*-- end function --*/`
The type of commenting style above is useful for commenting out entire functions in 2 keystrokes for debugging. For example deleting */ at the end of /*-- function --*/ will comment out the entire function.
***



`//!FLAG#1 - comment out if function does not require return 0;`
The type of commenting style above is useful for finding related functions you can comment out for debugging. With [CTRL]+[F] you can easily find where all the related flags are 

`PAADDR = 0x01;			//<-- write cycle into PAADDR (0x0FDO)`
The commenting  style above tells you "what" that line of code does


`//data directions`
`PAADDR = 0x01;				//<-- write cycle into PAADDR (0x0FDO)`
`PACTL = 0xF8;				//<-- set pins 2 to 0 outputs, 7 to 3 inputs`
The commenting style above is used for your benefit when coding. Most instructors will tell you to write the code then comment on what the code does. This is garbage... you should --- before coding always create a list (using comments) of what you want done in a particular script, and then code the function below the list you made.