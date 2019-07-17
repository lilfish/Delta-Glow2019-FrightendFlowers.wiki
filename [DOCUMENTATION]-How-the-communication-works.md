## Author: Geert Boer

What communication goes on between frames, and within frames. I will go over this very quickly.

### Internal communication
A frame consists of two controllers: 
* MotorController (controls the motor, is connected to neighboring frames and MotorController)
* SensorStripController (controls the ledstrip, is connected to MotorController)

**SensorStripController** \
This controller controls the ledstrip, and gets data from the sensor. From the sensor it determines if the pot has to shake or not, and if it has to send pulses. It sends those pulses to MotorController, and it gets the command to send pulses coming from other frames to the strip.

**MotorController** \
This controller is connected to the motor, the sensor and other frames. To allow for pulses to travel to neighboring frames, the pulses have to be transmitted over serial. The neighboring frames have to know a pulse is coming. Also, any pulses have to be transmitted to the strip, and pulses have to be sent to different frames. 

**This is the hardware design we chose:**

![Hardware design](https://i.imgur.com/KhYz5gy.png "Hardware design")

#### A snippet from the code
```c++
void MotorSerialCommunicator::SendPulseLeftFrame(int outgoingIntensity)
{
    int intensityOut = map(outgoingIntensity, 0, 255, 128, 255);
    char buf[] = { 'p', intensityOut };
    Serial1.write(buf,2);
}
```
Here you see the protocol in action. This is part of the Motor controller code. The different frames are separated by the serial port, the content determines the meaning of the message.

#### Receiving
On the receiving end, the following solution has to be implemented. For everything to work properly, there has to be a single function, which reads the serial buffer and parses the incoming messages. I have no working example for this, but it should be very straightforward.

### External communication
There has to be communication between frames as well. Neighboring frames communicate the flow of light pulses to eachother, so a pulse can float from frame to frame. The following is being communicated:
- What direction does a pulse flow
- What is the intensity of said pulse
\ The direction is also important, but that is determined by the serial port used (i.e. port 1 for left, port 2 for right)