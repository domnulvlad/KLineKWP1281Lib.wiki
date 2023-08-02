## General info
This library has been tested well on the Arduino MEGA, UNO and Nano, and on the ESP32 and ESP8266.
Please refer to the included demos for simple usage tutorials.
* An additional *hardware* serial port is preferred (Serial1, Serial2 etc.), and the demo sketches require at least one additional serial port, as the regular Serial is used for displaying info.
* On the UNO, which only has one hardware port, the demo sketches solve this problem with the [AltSoftSerial library](https://github.com/PaulStoffregen/AltSoftSerial), as the regular SoftwareSerial library is half-duplex (cannot receive at the same time as sending; although such library can be used in the demos by setting the `#define is_full_duplex` to false in the `configuration.h` file of the demo).
* For the ESP8266, SoftwareSerial works just fine, as its implementation is full-duplex.
* **If using the standard port** *Serial* **for KWP1281, the adapter cable must be disconnected to allow sketches to upload, and no calls to** *Serial.print* (etc.) **should be made!**

## Saving memory
The measurement demo sketches do not fit on the Arduino UNO by default. It is possible to reduce the size of the library by editing the options found at the top of the `KLineKWP1281Lib/src/KLineKWP1281Lib.h` file.
* Comment out the line `#define KWP1281_DEBUG_SUPPORTED` to remove all debugging strings, if you don't plan on using the feature.
* Comment out the line `#define KWP1281_TEXT_TABLE_SUPPORTED` to remove all measurement strings (there is a special type of measurement in a Measuring Block that returns text; disabling this will result in the string returned by `getMeasurementUnits()` being `"EN_f25"` if this special type is encountered). You can see these strings in the `KLineKWP1281Lib/src/text_table.h` file. This option frees up the most space.
* Comment out the line `#define KWP1281_FAULT_CODE_ELABORATION_SUPPORTED` to remove all fault code elaboration strings; disabling this will result in the string returned by `getFaultElaboration()` being `"EN_elb"`.

## Getting started
After installing the library and setting up the necessary hardware, you can proceed to the demo sketches.

## Demo sketches
Access them by navigating to `File -> Examples -> KLineKWP1281Lib` in the Arduino IDE.

### Configuring the demos
* When you open an example sketch, there are comments explaining what it does and information regarding connection. Read them.
<p align="center">
  <img width=50% src="https://github.com/domnulvlad/KLineKWP1281Lib/assets/64601697/87e788f9-d8ce-46eb-b212-48aadc034d54"/>
</p>

* After that, change over to the `configuration.h` tab. Here, you will change the settings to match your application.
<p align="center">
  <img width=50% src="https://github.com/domnulvlad/KLineKWP1281Lib/assets/64601697/289817cb-0bb3-4ed0-a77d-dfa354c1e5e4"/>
</p>

* Change the module ID and baud rate to what your target module uses. If these parameters are incorrect, connecting is not possible.
<p align="center">
  <img src="https://github.com/domnulvlad/KLineKWP1281Lib/assets/64601697/86d72d75-6268-4e7b-b25f-fa6a4daee103"/>
</p>

* Choose your hardware configuration. For example, if using the Arduino MEGA with the interface connected to the port Serial2, uncomment the option like so:
<p align="center">
  <img src="https://github.com/domnulvlad/KLineKWP1281Lib/assets/64601697/8f2823c2-36fe-49a8-aa05-20f8ccfd409c"/>
</p>

* If you choose the Arduino UNO, you should install the [AltSoftSerial library](https://github.com/PaulStoffregen/AltSoftSerial).
* You can also use the regular SoftwareSerial library with the UNO, for which you should add the configuration manually. But then you **MUST** change `is_full_duplex` to false, as the library is half-duplex:
<p align="center">
  <img src="https://github.com/domnulvlad/KLineKWP1281Lib/assets/64601697/aca3889d-ddcf-41e5-b9f4-effc5fd07409"/>
  <img src="https://github.com/domnulvlad/KLineKWP1281Lib/assets/64601697/9daaa3fe-bbe4-490e-9b07-778f92fac344"/>
</p>

* Upload the sketch. After that, open the Serial Monitor, set it to 115200 baud and observe the result.

### Troubleshooting
* If after uploading and opening the Serial Monitor nothing appears at all, ensure the Monitor's baud rate is 115200.
* If only "Sketch started" appears and nothing else after a few seconds, enable debugging in the `configuration.h` file. The option `debug_info` will show errors and information, and `debug_traffic` will show the message transactions with the module. It's best to start with only `#define debug_info true`.
<p align="center">
  <img src="https://github.com/domnulvlad/KLineKWP1281Lib/assets/64601697/ac4babdb-358a-417e-b64e-0f2a9a29c88d"/>
</p>

* Now you should see something like this:
<p align="center">
  <img src="https://github.com/domnulvlad/KLineKWP1281Lib/assets/64601697/c670cfcd-42ae-4e2e-aad5-b22caca1dd7a"/>
</p>

* If after that you only see `Error: timed out` and the sequence above repeating again, double-check your module ID and hardware configuration / wiring.
* If instead you see `Error: wrong response; check baud rate!` and the sequence above repeating again, do as the error says and double-check your module baud rate setting. Common baud rates are *4800, 9600, 10400*.
* If you see `Warning: may not use KWP1281` and strange behaviour following, there is a high probability that your module is not supported.

### Expected demo behaviour
1. **Connection_test**
 - This sketch will connect to the module, display its identification and maintain the connection active.
 - Serial Monitor output:
<p align="center">
  <img src="https://github.com/domnulvlad/KLineKWP1281Lib/assets/64601697/b284e716-9ebb-4172-8402-d9a2fb94ae02"/>
</p>

2. **Fault_code_test**
 - This sketch will connect to the module, display its fault codes and disconnect.
 - Serial Monitor output:
<p align="center">
  <img src="https://github.com/domnulvlad/KLineKWP1281Lib/assets/64601697/fecf716b-1ca3-4101-bdd4-32829e13fa6d"/>
</p>

 - If after the number of DTCs you get the message `Too many faults for the given buffer size`, increase the `#define DTC_BUFFER_MAX_FAULT_CODES` in the `02.Fault_code_test.ino` file:
<p align="center">
  <img src="https://github.com/domnulvlad/KLineKWP1281Lib/assets/64601697/460b5abe-c65c-47f9-875b-c1f19d289945"/>
</p>

3. **Full_measurement_test**
 - This sketch will connect to the module, read all Measuring Blocks and disconnect.
 - Serial Monitor output:
<p align="center">
  <img src="https://github.com/domnulvlad/KLineKWP1281Lib/assets/64601697/89e7d9e0-13ce-4afa-ae99-a996d98cf8ef"/>
</p>

5. **Single_measurement_test**
 - This sketch will connect to the module and read a single value from a Measuring Block continuously.
 - You can select the target block and measuement by changing the `#define BLOCK_TO_READ` and `#define MEASUREMENT_TO_READ` in the `05.Single_measurement_test.ino` file:
<p align="center">
  <img src="https://github.com/domnulvlad/KLineKWP1281Lib/assets/64601697/9a93a5ac-000a-4d4a-833e-fe94fd926950"/>
</p>

 - Serial Monitor output:
<p align="center">
  <img src="https://github.com/domnulvlad/KLineKWP1281Lib/assets/64601697/aaae85b7-5bf3-4a15-b8b3-284c202be25d"/>
</p>

## Writing a sketch from scratch
All sketches need a few mandatory components, and the demos are good to build upon.

### The communication functions
These will be the same for any sketch, and a safe option is to copy the `communication.h` file from any demo and include it in your sketch. It should contain the following functions:

1. *void beginFunction(unsigned long baud)*
   * it must initialize the target serial port to work at the baud rate received as a parameter
2. *void endFunction()*
   * it must stop communication on the target serial port
3. *void sendFunction(uint8_t data)*
   * it must send the byte received as a parameter on the target serial port
4. *bool receiveFunction(uint8_t &data)*
   * it must check if a byte is available, in which case it should read it into the variable received as reference
   * it must return true if a byte was available, false otherwise
   * it is not recommended to implement it in a way that waits until data is available

### The constructor
To create an instance of the library, you must use the constructor. It will be given the communication functions and a few other parameters:
```c
KLineKWP1281Lib diag(beginFunction, endFunction, sendFunction, receiveFunction, TX_pin, is_full_duplex, &Serial);
```
 * uint8_t *tx_pin* - must be the same pin as the chosen serial port's TX
   * mandatory
 * bool *full_duplex* - `true` for full-duplex interfaces (can receive while sending), `false` otherwise
   * optional - if not provided, will default to `true`
 * Stream* *debug_port* - pointer to a debugging port if desired (e.g. *&Serial*, *&Serial1* etc.)
   * optional - if not provided, debugging information will not be printed anywhere

### Runtime configuration
In *setup()* or at any point during execution you can do the following:

 * *Add a function for displaying message transactions from the serial bus*
   * for this, you should create such a function:
      ```c
      void debugFunction(bool type, uint8_t sequence, uint8_t command, uint8_t* data, uint8_t length)
      ```
   * parameters:
      * bool *type* - `true` for inbound messages (received), `false` for outbound messages (sent)
      * uint8_t *sequence* - message sequence byte
      * uint8_t *command* - opcode byte
      * uint8_t* *data* - byte pointer = byte array containing the message's parameter bytes
      * uint8_t *length* - amount of bytes in the *data* array
   * you may display these anywhere you'd like, and in any way
   * all demos contain an example for such function, which is used when `#define debug_traffic` is `true`
   * to use, it must be attached to the library instance with the KWP1281debugFunction() function:
     ```c
     diag.KWP1281debugFunction(debugFunction);
     ```

 * *Add a function that executes during the initialization*
   * the initialization stage consists of sending a byte at a baud rate of 5; in other words, each bit takes 200ms to send
   * by default, a regular `delay(200);` is used, so the processor cannot do anything during that time
   * if you wish to use that time for something else (such as updating time-sensitive parts of the code), you can create a function to be executed after sending each bit (it will be called 10 times during initialization), like so:
      ```c
      void waitFunction()
      ```
   * **You must make sure its execution takes precisely 200ms, otherwise connecting will fail every time!**
   * to use, it must be attached to the library instance, with the custom5baudWaitFunction() function:
     ```c
     diag.custom5baudWaitFunction(waitFunction);
     ```

 * *Add a function that executes if a connection error occurs*
   * for this, you should create such a function:
      ```c
      void errorFunction()
      ```
   * you can display an error, reconnect to the module etc.
   * to use, it must be attached to the library instance, with the customErrorFunction() function:
     ```c
     diag.customErrorFunction(errorFunction);
     ```
   * if no function is attached (or if it is removed by passing `nullptr` to the customErrorFunction() function), the library will automatically reconnect to the previously connected module

 * *Change communication timing*
   * You are free to change the delays/timeouts at any point, although you should not do it without a valid reason.
   * timing parameters:
      * *initComplementDelay* (default 40)
        * milliseconds to wait before sending a complement to the initialization bytes
      * *complementDelay* (default 2)
        * milliseconds to wait before sending a complement to a byte
      * *byteDelay* (default 2)
        * milliseconds to wait before sending a byte in a block, after receiving a complement
      * *blockDelay* (default 10)
        * milliseconds to wait before sending a block (request)
   * timeouts:
      * *initResponseTimeout* (default 1000)
        * milliseconds to wait for receiving a response during initialization
      * *complementResponseTimeout* (default 50)
        * milliseconds to wait for receiving a complement when sending bytes in a block
      * *responseTimeout* (default 2000)
        * milliseconds to wait for receiving a response to a request
   * change a parameter like so:
     ```c
     diag.initComplementDelay = 50;
     ```