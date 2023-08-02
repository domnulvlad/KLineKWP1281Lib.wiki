## Safe functions
- Constructor - Creates an instance of the library.
    ```cpp
    KLineKWP1281Lib(beginFunction, endFunction, sendFunction, receiveFunction, tx_pin, full_duplex, (debug_port))
    ```
    ```
    Parameters:
      beginFunction   -> [void (unsigned long baud)] function to begin communication on the serial port
      endFunction     -> [void                   ()] function to end communication on the serial port
      sendFunction    -> [void       (uint8_t data)] function to write a byte to the serial port
      receiveFunction -> [bool      (uint8_t &data)] function to receive a byte from the serial port
      tx_pin          -> digital pin, coincides with the selected serial port's transmit pin
      full_duplex     -> flag indicating whether or not the selected serial interface can also read while sending
      (debug_port)    -> optionally provide the address of a HardwareSerial object (e.g. &Serial) to send debug information on
    ```
    ```
    Notes:
      *The return type and parameters taken by each callback function are explained above in brackets.
      *The receiveFunction must return false if no byte is available. If a byte is available, it is stored in the byte passed as reference and it returns true.
      *If, for some reason, the K-line does not echo back the bytes received, full_duplex should be set to false even if the serial interface is capable of
      receiving while sending.
    ```

- custom5baudWaitFunction - Attaches a custom function to be executed while initializing the control module.
    ```cpp
    custom5baudWaitFunction(callBack_type function)
    ```
    ```
    Parameters:
      function -> routine to execute after sending each bit during the 5-baud-init procedure
    ```
    ```
    Notes:
      *To achieve a baud rate of 5, the custom function must take 200 milliseconds.
      *It will be called a total of 10 times during initialization.
      *If no custom function is defined, a regular delay of 200ms will be used.
    ```

- customErrorFunction - Attaches a custom function to be executed if an error occurs.
    ```cpp
    customErrorFunction(callBack_type function)
    ```
    ```
    Parameters:
      function -> routine to execute when a communication error occurs
    ```
    ```
    Notes:
      *It will be called once, after a timeout occurs while waiting for data.
      *If no custom function is defined, the library will attempt to reconnect to the previously connected module.
    ```

- attemptConnect - Attempts to connect to a module.
    ```cpp
    attemptConnect(uint8_t module, unsigned long baud_rate)
    ```
    ```
    Parameters:
      module -> logical ID of the target module (engine-0x01, cluster-0x17 etc.)
      baud_rate -> communication speed (10400, 9600, 4800 etc.)
    ```
    ```
    Returns:
      executionStatus -> whether or not the operation executed successfully
        *SUCCESS
        *FAIL
        *ERROR
    ```
    ```
    Notes:
      *The module's baud rate must be known beforehand. Trying to connect at an incorrect speed will always fail.
      *If a blocking delay of one second (if the connection fails) is not a problem, use connect(), which will run until successful.
      *To run custom code if a connection attempt fails, use attemptConnect() and check its return value.
    ```

- connect - Connects to a module.
    ```cpp
    connect(uint8_t module, unsigned long baud_rate)
    ```
    ```
    Parameters:
      module -> logical ID of the target module (engine-0x01, cluster-0x17 etc.)
      baud_rate -> communication speed (10400, 9600, 4800 etc.)
    ```
    ```
    Notes:
      *If establishing the connection fails, this function waits one second before retrying (blocking).
      *To avoid the blocking delay, use attemptConnect() and check its return value in order to execute custom code in case of failure.
      *If the connection cannot be established (i.e. the target module is unavailable), it will run indefinitely.
    ```

- update - Maintains the connection to the control module.
    ```cpp
    update()
    ```
    ```
    Notes:
      *After ~500ms of inactivity without update(), the connection breaks.
    ```

- disconnect - Disconnects from the control module.
    ```cpp
    disconnect ()
    ```

- getPartNumber - Provides a string containing the module's VAG part number.
    ```cpp
    getPartNumber()
    ```
    ```
    Returns:
      char* -> pointer to a character array
    ```

- getIdentification- Provides a string containing the module's model name.
    ```cpp
    getIdentification()
    ```
    ```
    Returns:
      char* -> pointer to a character array
    ```

- getExtraIdentification- Provides a string containing the module's extra identification (such as a VIN).
    ```cpp
    getExtraIdentification()
    ```
    ```
    Returns:
      char* -> pointer to a character array
    ```
    ```
    Notes:
      *If the module does not have any extra identification, the string will have a null size.
    ```

- getCoding- Provides the module's coding value.
    ```cpp
    getCoding()
    ```
    ```
    Returns:
      uint16_t -> the coding value
    ```

- getWorkshopCode- Provides the module's WSC.
    ```cpp
    getWorkshopCode()
    ```
    ```
    Returns:
      uint32_t -> the workshop code
    ```

- readFaults - Reads the module's fault codes.
    ```cpp
    readFaults(uint8_t &amount_of_fault_codes, uint8_t fault_code_buffer[], size_t fault_code_buffer_size)
    ```
    ```
    Parameters:
      amount_of_fault_codes  -> will contain the total number of fault codes
      fault_code_buffer[]    -> array into which to store the fault codes
      fault_code_buffer_size -> total (maximum) length of the given array
    ```
    ```
    Returns:
      executionStatus -> whether or not the operation executed successfully
        *SUCCESS
        *FAIL
        *ERROR
    ```
    ```
    Notes:
      *The DTCs are stored in the following order: DTC_H, DTC_L, DTC_ELABORATION.
      *The functions getFaultCode() and getFaultElaborationCode() can be used to easily get the fault+elaboration codes stored in the buffer by readFaults().
      *getFaultCode() and getFaultElaborationCode() are static functions so they do not require an instance to be used (useful in multi-instance applications).
    ```

- getFaultCode - Provides a fault code from a buffer filled by readFaults().
    ```cpp
    getFaultCode(uint8_t fault_code_index, uint8_t amount_of_fault_codes, uint8_t fault_code_buffer[], size_t fault_code_buffer_size)
    ```
    ```
    Parameters:
      fault_code_index       -> index of the fault code that needs to be retrieved
      amount_of_fault_codes  -> total number of fault codes stored in the array (value passed as reference to readFaults())
      fault_code_buffer[]    -> array in which fault codes have been stored by readFaults()
      fault_code_buffer_size -> total size of the given array (provided with the sizeof() operator)
    ```
    ```
    Returns:
      uint16_t -> fault code
    ```
    ```
    Notes:
      *It is a static function so it does not require an instance to be used (useful in multi-instance applications).
    ```

- getFaultElaborationCode - Provides a fault elaboration code from a buffer filled by readFaults().
    ```cpp
    getFaultElaborationCode(uint8_t fault_code_index, uint8_t amount_of_fault_codes, uint8_t fault_code_buffer[], size_t fault_code_buffer_size)
    ```
    ```
    Parameters:
      fault_code_index       -> index of the fault code whose elaboration code needs to be retrieved
      amount_of_fault_codes  -> total number of fault codes stored in the array (value passed as reference to readFaults())
      fault_code_buffer[]    -> array in which fault codes have been stored by readFaults()
      fault_code_buffer_size -> total size of the given array (provided with the sizeof() operator)
    ```
    ```
    Returns:
      uint8_t -> fault elaboration code
    ```
    ```
    Notes:
      *It is a static function so it does not require an instance to be used (useful in multi-instance applications).
    ```

- getFaultElaboration - Provides a fault elaboration string from a buffer filled by readFaults().
    ```cpp
    getFaultElaboration(bool &is_intermittent, uint8_t fault_code_index, uint8_t amount_of_fault_codes, uint8_t* fault_code_buffer, size_t fault_code_buffer_size, char* str, size_t string_size)
    ```
    ```
    Parameters:
      is_intermittent        -> whether or not the elaboration code indicated that the fault is "Intermittent"
      fault_code_index       -> index of the fault code whose elaboration needs to be retrieved
      amount_of_fault_codes  -> total number of fault codes stored in the array (value passed as reference to readFaults())
      fault_code_buffer[]    -> array in which fault codes have been stored by readFaults()
      fault_code_buffer_size -> total size of the given array (provided with the sizeof() operator)
      str[]                  -> string (character array) into which to copy the elaboration string
      string_size            -> total size of the given array (provided with the sizeof() operator)
    ```
    ```
    Returns:
      char* -> the same character array provided (str), to be able to use it like "Serial.println(getFaultElaboration(...))"
    ```
    ```
    Notes:
      *It is a static function so it does not require an instance to be used (useful in multi-instance applications).
    ```

- clearFaults - Clears the module's diagnostic trouble codes.
    ```cpp
    clearFaults()
    ```
    ```
    Notes:
      *Run readFaults() afterwards to check if it was effective.
    ```

- readGroup- Reads a measurement group.
    ```cpp
    readGroup(uint8_t &amount_of_measurements, uint8_t group, uint8_t measurement_buffer[], size_t measurement_buffer_size)
    ```
    ```
    Parameters:
      amount_of_measurements  -> will contain the total number of measurements in the group
      group                   -> measurement group to read
      measurement_buffer[]    -> array into which to store the measurements
      measurement_buffer_size -> total (maximum) length of the given array
    ```
    ```
    Returns:
      executionStatus -> whether or not the operation executed successfully
        *SUCCESS
        *FAIL
        *ERROR
    ```
    ```
    Notes:
      *The measurements are stored in the following order: FORMULA, BYTE_A, BYTE_B.
      *The getMeasurementValue() function can be used to easily get the calculated values stored in the buffer by readGroup().
      *getMeasurementValue() is a static function so it does not require an instance to be used (useful in multi-instance applications).
    ```

- getMeasurementType - Determines whether the value or the units string is significant for a measurement from a buffer filled by readGroup().
    ```cpp
    getMeasurementType(uint8_t measurement_index, uint8_t amount_of_measurements, uint8_t measurement_buffer[], size_t measurement_buffer_size)
    ```
    ```
    Parameters:
      measurement_index       -> index of the measurement whose type must be determined (0-4)
      amount_of_measurements  -> total number of measurements stored in the array (value passed as reference to readGroup())
      measurement_buffer[]    -> array in which measurements have been stored by readGroup()
      measurement_buffer_size -> total size of the given array (provided with the sizeof() operator)
    ```
    ```
    Returns:
      measurementType ->
        UNKNOWN - requested measurement outside range
        VALUE   - the value is significant (measurement has value+units)
        UNITS   - the units are significant (human-readable text is contained in the units string)
    ```
    ```
    Notes:
      *Even if the measurement is of type UNITS, its value still contains the "origin" of the units string, like a code or 16-bit value so it can be used without
      necessarily checking the units string.
      *For example, for a clock measurement, the units string will contain "hh:mm", but the value will also be hh.mm (hours before decimal, minutes after).
      *It is a static function so it does not require an instance to be used (useful in multi-instance applications).
    ```

- getMeasurementValue - Calculates the actual value of a measurement from a buffer filled by readGroup().
    ```cpp
    getMeasurementValue(uint8_t measurement_index, uint8_t amount_of_measurements, uint8_t measurement_buffer[], size_t measurement_buffer_size)
    ```
    ```
    Parameters:
      measurement_index       -> index of the measurement that needs to be calculated (0-3)
      amount_of_measurements  -> total number of measurements stored in the array (value passed as reference to readGroup())
      measurement_buffer[]    -> array in which measurements have been stored by readGroup()
      measurement_buffer_size -> total size of the given array (provided with the sizeof() operator)
    ```
    ```
    Returns:
      float -> calculated value
    ```
    ```
    Notes:
      *It is a static function so it does not require an instance to be used (useful in multi-instance applications).
    ```

- getMeasurementUnits - Provides a string containing the proper units for a measurement from a buffer filled by readGroup().
    ```cpp
    getMeasurementUnits(uint8_t measurement_index, uint8_t amount_of_measurements, uint8_t measurement_buffer[], size_t measurement_buffer_size, char* str, size_t string_size)
    ```
    ```
    Parameters:
      measurement_index       -> index of the measurement whose units are needed (0-4)
      amount_of_measurements  -> total number of measurements stored in the array (value passed as reference to readGroup())
      measurement_buffer[]    -> array in which measurements have been stored by readGroup()
      measurement_buffer_size -> total size of the given array (provided with the sizeof() operator)
      str[]                   -> string (character array) into which to copy the units
      string_size             -> total size of the given array (provided with the sizeof() operator)
    ```
    ```
    Returns:
      char* -> the same character array provided (str), to be able to use it like "Serial.println(getMeasurementUnits(...))"
    ```
    ```
    Notes:
      *It is a static function so it does not require an instance to be used (useful in multi-instance applications).
    ```

- outputTests - Performs an output test.
    ```cpp
    outputTests(uint16_t &returned_ID)
    ```
    ```
    Parameters:
      measurement_index       -> index of the measurement whose units are needed (0-4)
      amount_of_measurements  -> total number of measurements stored in the array (value passed as reference to readGroup())
      measurement_buffer[]    -> array in which measurements have been stored by readGroup()
      measurement_buffer_size -> total size of the given array (provided with the sizeof() operator)
      str[]                   -> string (character array) into which to copy the units
      string_size             -> total size of the given array (provided with the sizeof() operator)
    ```
    ```
    Returns:
      executionStatus -> whether or not the operation executed successfully
        *SUCCESS
        *FAIL
        *ERROR
    ```
    ```
    Notes:
      *Output tests are always performed in a sequenced that cannot be changed.
      *To go through them all, use multiple calls of outputTests() until FAIL is returned.
      *The currently running test ID is stored in the variable passed by reference.
    ```
## Less safe functions
