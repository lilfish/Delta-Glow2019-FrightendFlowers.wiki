# How to work with the classes
## Author: Vincent Venhuizen

In the main code files (the .ino files) we make use of classes. A good example of this can be found in the ``motorSensorController.ino``. This main code uses the following classes:

* [SerialCommunicator.hpp](https://git.fhict.nl/I393504/glow-2019/blob/master/Release/motorSensorController/SerialCommunicator.hpp)
* [StepperMotor.hpp](https://git.fhict.nl/I393504/glow-2019/blob/master/Release/motorSensorController/StepperMotor.hpp)
* [UltrasonicDistanceSensor.hpp](https://git.fhict.nl/I393504/glow-2019/blob/master/Release/motorSensorController/UltrasonicDistanceSensor.hpp)

These classes use interfaces. These interfaces can be found here:

* [ICommunicator.hpp](https://git.fhict.nl/I393504/glow-2019/blob/master/Release/motorSensorController/ICommunicator.hpp)
* [IMotor.hpp](https://git.fhict.nl/I393504/glow-2019/blob/master/Release/motorSensorController/IMotor.hpp)
* [IDistanceSensor.hpp](https://git.fhict.nl/I393504/glow-2019/blob/master/Release/motorSensorController/IDistanceSensor.hpp)

As you can see each interface has a capital letter I in front of the file name. This is done so you can easily recognize the interface files.

The frightened plants project is made with ``states``. The states used in the program are the following:

* UNINITIALIZED
* CALM
* RESTLESS1
* RESTLESS2
* RESTLESS3
* OUT

In [this document](https://git.fhict.nl/I393504/glow-2019/wikis/%5BPROGRAMMING%5D-How-the-sensor-calculates-the-state) you can find the explanation on how these states are calculated in the program.

In the main code (.ino file) the Enums for the states are first loaded in as following:

```c++
#include "Enums.hpp"
```

After that the interfaces are loaded in like this:

```c++
#include "IMotor.hpp"
#include "IDistanceSensor.hpp"
#include "ICommunicator.hpp"
```

After that the classes are loaded in:

```c++
#include "UltrasonicDistanceSensor.hpp"
#include "StepperMotor.hpp"
#include "SerialCommunicator.hpp"
```
## Setup

The setup code opens the classes with the right settings. It looks like this:

```c++
void setup()
{
  // put your setup code here, to run once:
  communicator = new SerialCommunicator(9600);
  sensor = new UltrasonicDistanceSensor(9, 10);
  motor = new StepperMotor(200, 8, 9, 10, 11);
}
```

Using this we can use the functions of sensor using a ''->'' pointer.

An example in the ``motorSensorController.ino`` is as following:

```c++
if (state != (States)OUT)
{
restlesness = sensor->CalculateRestlesness(state);
}
```
More about this will be explained in the class documentation down here.

## A class

A class can be divided in a few sections:

* Includes
* Private variables
* Public variables
* Constructor
* Functions

Down here is a explanation on every part:

### Includes

The first step is to include the interface that belongs to this class.
As an example: the ``IMotor.hpp`` will be included in the ``StepperMotor.hpp`` class. An interface can be used in multiple classes.

After that the second step is to include the ``Enums.hpp``. This way the class knows about the different states and you can use them.

### Private variables

When making a class, the first thing you'll have to make are the private variables. These are variables that that file is allowed to use. Other files cannot access these variables.

This is how that looks:

```c++
class UltrasonicDistanceSensor : public IDistanceSensor
{
private: //HIER STAAN JE VARIABELEN DIE OVER DE HELE CLASS BESCHIKBAAR MOETEN ZIJN, MAAR NIET ERBUITEN
    int a_variable;
    string b_variable;
    float c_variable;
    ...
```

### Public variables

Next thing you'll see are the public variables. These can be variables that can be accessed from other files. These can also be functions that can be used in other files (such as the main .ino file).

It looks like this:

```c++
public: // HIER STAAND DE VARIABELEN DIE ZOWEL BINNEN ALS BUITEN DE CLASS BESCHIKBAAR MOETEN ZIJN
    int GetDistance();
    int PotentioSetDistance();
    int CalculateRestlesness(States state);
    UltrasonicDistanceSensor(int trigPin, int echoPin);
    ~UltrasonicDistanceSensor(); // <-- Ignore this one
};
```

This example was taken from the ``UltrasonicDistanceSensor.hpp`` class. As you can see in this example, at the end of the public variables the class itself has to be called. This way the program can initalize itself. After the private and public variables the class is closed.

### Constructor

Now it's time to initialize the class. This is done with a constructor like this:

```c++
UltrasonicDistanceSensor::UltrasonicDistanceSensor(int trigPin, int echoPin)
{
    this->trigPin = trigPin;
    this->echoPin = echoPin;
}

UltrasonicDistanceSensor::~UltrasonicDistanceSensor() {} // <-- Ignore this one again
```
This example is also taken from the ``UltrasonicDistanceSensor.hpp``. As you can see it starts the ultrasonicDistanseSensor class with a trigpin and echopin. This way the arduino can open those pins on the arduino.


### Functions

The last part of a class are the functions. These functions have to be defined in the **public variables** if they are going to be used in the main program, or **private variables** when only the class itself will use this function.

Here you see an example on how the ``UltrasonicDistanceSensor.hpp`` file has a function that can use a potmeter to fake a distance:

```c++
int UltrasonicDistanceSensor::PotentioSetDistance()
{
    distance = analogRead(potPin);
    distance = (float(250)/1023)*distance;

    // Prints the distance on the Serial Monitor
    return distance;
}
```
The function has to have a type, in this case a int. Then it initalizes this function in the class like this: ``UltrasonicDistanceSensor::PotentioSetDistance()``. In here ``PotentioSetDistance()`` is the function, but ``UltrasonicDistanceSensor`` is the class it is in.

A function can have a return as in this example. And since it's a public function, this function can be called in the main program (the .ino file). This can be done like this:

``distance = sensor->PotentioSetDistance();``

This will change distance to the distance we got from the potentiometer.

## Interfaces

A class uses an interface. This is done so that there can be no errors in types and such things. You could see an interface as a kind of rule list for a class.

The interface of ``IMotor.hpp`` as example, looks like this:

```c++
#pragma once
#include "Enums.hpp"

class IMotor
{
public:
    virtual void SetState(States state) = 0;
    virtual void Update() = 0;
    virtual float CalculateHeight(float restlessness) = 0;
    virtual ~IMotor() {}
};
```

We make sure that the arduino knows this will be only run once and not called multiple times. After that we include the ``Enums.hpp`` to let the interface know about the different states.

In the public you can see a few ``virtual`` functions. These are virtual because the class will replace these with the real function. By doing this, the interface knows that the program is allowed to have these functions. This way there is less room for errors.

We need to be sure to set a virtual function to something like a 0, otherwise the compiler doesn't know where to put this virtual function and is going to nag about it.



