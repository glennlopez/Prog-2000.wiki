1) For the Z8 port interface below, write the C statements that will initialize the PORT lines, as appropriate for the peripheral devices (ie. Switches are input devices, LEDs are output devices). Output lines should be
configured for push-pull operation.

> </ul>
> <li>PCADDR = 0x01;</li>
> <li>PCCTL = 0x80;</li>
> <li>PCADDR = 0x03;</li>
> <li>PCCTL = 0x00;</li>
> </ul>

2) Write the C statement that will turn ON all three LEDs in the circuit below, while sending logic 0 to PORT
lines that are not connected to an LED.
> 00001100b = 0ch ----> PAOUT = 0x0Ch;

3) Write the C statements that will:
<ul>
 <li>assign the logic level of the switch to a char variable named “switch!”
 <li>mask off all PORT lines that are not connected to the switch
</ul>

> <ul>
> <li>unsigned char "switch1";
> <li>switch1 = PCIN;
> <li>switch1 = switch1 & 0x80;    //<-- 0x80 is-inbinary 10xx 00xx
> </ul> 
