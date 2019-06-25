# How the sensor calculates the state

In this document you can see how the sensor used in the demo calculates the state of the flower. This is done with the function: ```UltrasonicDistanceSensor::CalculateRestlesness``` and can be found [here](https://git.fhict.nl/I393504/glow-2019/blob/master/Release/motorSensorController/UltrasonicDistanceSensor.hpp)

The first function that is called in this function, is the ``getDistance()`` function. This will return a float with the distance in CM. Of the `current_detected_distance` is higher than 250, the plant will calm down. Otherwhise there will be a small calculation to see how fast the plant should 'stress'.

```y = speed - (float(speed) / 250 * current_detected_distance);``` This function uses the ``int speed`` which can be set from 1 to something higher. This allows us to change the stress speed of the plant. After this it will check in which state the plant is now. For each state the ``float y`` will get an extra number. This way the plant will stress faster when it's already a bit stressed. This is done like this:

```c++
if (state == CALM)
        {
            restlesness += y;
        }
        else if (state == RESTLESS1)
        {
            restlesness += (y + 1);
        }
        else if (state == RESTLESS2)
        {
            restlesness += (y + 2);
        }
        else if (state == RESTLESS3)
        {
            restlesness += (y + 3);
        }

```

The whole function will return a ``restlessness``. In the main script (the .ino file) the state will be calculated like this:

```c++
if (state != (States)OUT)
  {
    restlesness = sensor->CalculateRestlesness(state);
  }

  //check what state it should be in
  if (restlesness > 0 && restlesness <= 100)
  {
    state = (States)CALM;
  }
  else if (restlesness > 100 && restlesness <= 200)
  {
    state = (States)RESTLESS1;
  }
  else if (restlesness > 200 && restlesness <= 300)
  {
    state = (States)RESTLESS2;
  }
  else if (restlesness > 300 && restlesness <= 400)
  {
    state = (States)RESTLESS3;
  }
  else if (restlesness > 400)
  {
    state = (States)OUT;
  }
```

This state can than be used by other classes or can be send to the 'slave' arduino.

