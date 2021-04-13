Need to use [EtherCard](https://github.com/njh/EtherCard) Library. (it has examples)


Need to add:

`while (!Serial) {`
    `; // wait for serial port to connect. Needed for Leonardo only`
  `}`

After:

`Serial.begin(57600);`

Change: 

`if (ether.begin(sizeof Ethernet::buffer, mymac, SS) == 0)`

To:

`if (ether.begin(sizeof Ethernet::buffer, mymac, 10) == 0)`

Can't use VCC pin to power the module, but the Vraw pin works (using the 5v version of the pro micro board).
    Assume this is because the VCC can't provide enough current to the module.
