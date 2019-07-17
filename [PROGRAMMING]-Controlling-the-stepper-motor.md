## Author: Geert Boer

**Controlling the stepper**

The Frightened Flowers project requires a mechanical installation, which is able to lift, drop and shake a specific flower pot. I've decided that, for the project, it's best to use a stepper for this task. That is because steppers are very precisely controllable, and easy to keep track of.

### Stepper control software

There are 3 features a stepper has to fullfill, namely: Lifting, Dropping and Shaking. 

A snipped from the code I used to realize these features: 

```c++
#include "Enums.hpp"

#include "IMotor.hpp"
#include "StepperMotor.hpp"

StepperMotor motor(200, 8, 9, 10, 11);

int maxHeight = 2700;
void setup()
{
  // put your setup code here, to run once:
  Serial.begin(9600);
  motor.GoToHeight(maxHeight - 300);
}


void loop()
{
  motor.GoToHeight(maxHeight);
  delay(2000);
  motor.FallDown();
  motor.GoToHeight(maxHeight - 300);
  for (int i = 0; i < 40; i++)
  {
    motor.Shake(50);
  }
}
```

***Moving to a specific position*** \
I use the following code to move to a specific position:
```c++
bool StepperMotor::GoToHeight(int height)
{
  int posToMove = height - currentHeight;
  stepper->step(posToMove);
  currentHeight = height;
  return true;
}
```
It works flawlessly, so I'm not going to change this. The only issue is that 'height' is an abstract unit of amount of steps. The actual amount of centimeters a pot moves depends on the stepper, the diameter of the spool the rope is wound around, and the thickness of the rope. Trial and error will teach the developer which amount of steps is maximum. There is no very precise way to keep track of this, and it is not important.

***Dropping the pot*** \
This is a bit more difficult than moving the stepper. The technique I use, is disabling the stepper coils. Because of the disabled coils, the pot is no longer held up in the air, and falls down:
```c++
void StepperMotor::FallDown()
{
  digitalWrite(m1a, LOW);
  digitalWrite(m1b, LOW);
  digitalWrite(m2a, LOW);
  digitalWrite(m2b, LOW);
  currentHeight = 0;
  delay(8000);
}
```
This solution is good, but not perfect. The pot drops nicely, but it doesn't drop as fast as it does when I simply pull the power to the motor driver. Maybe cutting the power to the driver using something like transistor would give better results, but this suffices.

***Shaking*** \
Shaking is the most difficult part of the software, because there are more physical variables that come to play. I'll start off with my code:
```
bool StepperMotor::Shake(int intensity)
{
  stepper->step(intensity);
  stepper->step(-1 * intensity);
  return true;
}
```
Pretty basic, going intensity steps up and going intensity steps down in order. The speed of the stepper, previously set, influences the shaking movement a lot. Faster, or slower, isn't always better. A balance has to be found, just like when swinging a swing. The same goes for step size (intensity). 

### Hardware solution, and notes
The stepper we used was a 42BYGHW811. It has a torque of 4,8kg/cm. I used a shaft diameter of 1 cm. The amount of weight the stepper is able to lift, depends on the speed of the motor, and the voltage you throw at it. With this motor, 5v, and a speed of 120 steps/second works good enough. Optimisations could benefit the installation, but that depends on the final hardware. I used a wooden disk glued to the shaft of the motor, maybe that's not ideal...
I also used an L298N motor driver, which worked really nice for supporting high voltages without destroying the controlling hardware, which is nice.