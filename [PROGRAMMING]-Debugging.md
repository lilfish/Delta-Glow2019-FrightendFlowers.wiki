# Debugging

In the main script (the .ino file) there is a line at the top of the program which looks like this: ```// #define DEBUG ```. When you uncomment this line, the whole program will go into debug mode. This way the communication will **NOT WORK**.

When using the debug mode you can print variables and other things like this:

```C++
#ifdef DEBUG
char debug_readBuffer;
debug_readBuffer += Serial.read();
Serial.print("GetState @  debug_readBuffer: ");
Serial.println(debug_readBuffer);
Serial.println("");
#endif
```

This will show those serial prints listed above when uncommented. Comment this ``#define DEBUG`` before uploading to the Release.