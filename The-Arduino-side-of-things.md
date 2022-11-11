This code has been tested well on the Arduino UNO and Nano (and it will work the same on its counterparts, the Pro Micro and Pro Mini). It should work fine on the MEGA as well, but I haven't tested it yet.

Bundled is a copy of the *`SoftwareSerial`* library, so no additional libraries are necessary for the core operation.

Also included is a full library demo, `KW1281_dv_Demo.ino`.

## Connection diagrams

![schematic](https://user-images.githubusercontent.com/64601697/196189595-3a3223c1-5222-4176-9627-1e5332c0b482.png)

## Using the library

Please refer to the included demo for in-depth usage tutorials.

- `KW1281_dv KWP(RX, TX)` - create the object, specifying to which pins RX and TX are connected, can be any digital pins except for 0 and 1.
- `connect(address, baudrate, id, coding, wsc)` - attempt connecting to an address (0x01-0xFF) at a baudrate (4800/9600/10400), will store the control module's model number into "id" (character array, min size of 37), the current coding into "coding" and the workshop code into "wsc".
- `disconnect()` - reset relevant variables to 0.
- `VIN(id)` - will store the control module's identification field (which often contains serial numbers or the vehicle's VIN) into "id" (character array, min size of 37).
- `Login(login_code, wsc)` - attempt to login with a code, the workshop code can be random, but if you want to recode it, you will have to provide the desired wsc and then recode
- `Coding(code, wsc)` - recode the module. This will also store the coding it reads after the operation is completed (into the same variable that provided the code).
- `readFaults(dtc, startFrom, amount)` - will read the module's fault codes and store them into "dtc" (16-bit variable array), starting from the "startFrom"-th DTC and storing the "amount" number of them. Considerations:
- 1. "amount" must be less than or equal to the size of the "dtc" array.
- 2. the function will give the number of DTCs available on the module as a return-value, indifferent to the parameters given to the function.
- `clearFaults()` - erases all fault codes from the module. You should run readFaults() afterwards to check if all were cleared.
- `readAdaptation(channel)` - read the value on an adaptation channel (0x00-0xFF). The value stored will be given as a return-value.
- `testAdaptation(channel, value)` - test if a value would be accepted by an adaptation channel. If it wouldn't be accepted, the function will give an acceptable value as a return-value.
- `Adaptation(channel, value, wsc)` - store a value at an adaptation channel, also provide a 5-digit workshop code (doesn't matter, just has to be there). The function will give the value it reads from the channel after adaptation as a return-value.
- `MeasBlocks(group, value1, value2, value3, value4)` - store the 4 values read from a group (0x00-0xFF) into 4 float-variables (value1, value2, value3, value4).
- `SingleReading(group, index, value)` - store the "index"-th reading from a group into the "value" float-variable.
- `MeasBlocksWithUnits(group, value1, value2, value3, value4, type1, type2, type3, type4)` - in addition to MeasBlocks(), it also stores the 4 variables required for determining the units of measurement for each value.
- `SingleReadingWithUnits(group, index, type, value)` - in addition to SingleReading(), it also stores the variable required for determining the units of measurement for the value.
- `getUnits(type, units)` - it's given the variable returned by the functions above and it stores the units of measurement in the "units" character array (array with a size large enough to store all characters in a unit + 1).
- `keepAlive()` - don't let the connection stop while not fetching data, if not used the communication would die after ~250ms of inactivity
- `define_reset_function(function)` - define which function to execute if the communication resets (explained in the demo).
- `define_wait_5baud_function(function)` - define which function to execute while the communication is initialising (explained in the demo).
* **All functions return different exit codes in case of errors. They are all defined in the `KW1281_dv.h` file and are showcased in the demo.**