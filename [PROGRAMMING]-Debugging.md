# Debugging
## Author: Vincent Venhuizen

In the main script (the .ino file) there is a line at the top of the program which looks like this: ```// #define DEBUG ```. When you uncomment this line, the whole program will go into debug mode. This way the communication will **NOT WORK**.

The reason why it will not work is because we use serial communication to communicate with other arduino's/plants.
Another thing with the debug mode is that it makes the program run really slow. Each print takes a bit of time. It's good for debugging, but not for the final product.

When using the debug mode you can print variables and other things like this:

```c++
#ifdef DEBUG
    char debug_readBuffer;
    debug_readBuffer += Serial.read();
    Serial.print("GetState @  debug_readBuffer: ");
    Serial.println(debug_readBuffer);
    Serial.println("");
#endif
```

This will show those serial prints listed above when uncommented. Comment this ``#define DEBUG`` before uploading to the Release.

There is also the option to add an ``else`` to the debug function. This is done like this:

```c++
#ifdef DEBUG
    Serial.print("SetState @  Wanting to send this over rx & tx: ");
    Serial.print('s');
    Serial.println("");
    Serial.println(state);
    Serial.print("SetState @  currentState: ");
    Serial.println(currentState);
    Serial.println("");
#else
    Serial.print('s');
    Serial.print(state);
    Serial.flush();
#endif
```

This example above is from [the SerialCommunicator.hpp](https://git.fhict.nl/I393504/glow-2019/blob/master/Release/motorSensorController/SerialCommunicator.hpp)

