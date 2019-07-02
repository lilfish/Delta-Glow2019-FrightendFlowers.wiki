# How pulses work
## Author: Vincent Venhuizen

>  If you don't know how the WS2812Strip class works it might be smart to read this one first [here]([PROGRAMMING]-How-The-WS2812Strip-Class-Works)

>  The PulseAnimator uses the ``IAnimator`` interface. 

## Available functions

| Function | What is does |
| ------ | ------ |
| ``void PulseLeft();`` | Add a pulse to the left side of a ledstrip with the color of the plant (from Colors.hpp) |
| ``void PulseRight();`` | Add a pulse to the right side of the ledstrip with the neighbor plant color (from Colors.hpp) |
| ``void Update();`` | Update all the leds using millis so it's non blocking. |
| ``void TurnOffLeds();`` | Turn all leds off of that strip |
| ``void TurnOnLeds(int r, int g, int b);`` | Turn all leds on with a int r, int g, and int b for rgb. | 

## Initializing

When intelizing a new led strip there will be a new ``pulseLeftArray`` and ``pulseRightArray`` togheter with a ``arraySizeLeft`` and ``arraySizeRight``. 

When the class calls itself, the values of these arrays will be set to -1. This way the pulse won't update since it's not the same or higher as 0.

```c++
PulseAnimator::PulseAnimator(ILedstrip *strip)
{
    this->strip = strip;
    this->stripSize = strip->GetSize();

    for (byte i = 0; i < arraySizeLeft; i++)
    {
        this->pulseLeftArray[i] = -1;
    }

    for (byte i = 0; i < arraySizeRight; i++)
    {
        this->pulseRightArray[i] = -1;
    }
}
```

## Adding a pulse

When the arduino receives a 'l' or a 'r' trough serial, the `animator->PulseLeft(255);`or `animator->PulseRight(255);` is called. If we go into the *PulseAnimator.hpp* file we can see this function in the class.

In the function first a random int is made between 1 and 3, this is the pulse width. After that the `left_counter` int aosre made. These will make sure that the random pulse width will be made in a correct way. This code looks like this: 

```c++
randNumber = random(1, 3);
int left_counter = 0;
```

After this we check in an array if there is a number *-1*. This number will be changed to *0* or the *stripsize*, depending on which side it has to start. When a number is changed to 0, a 1 will be added to the left_counter. The left_counter is also added to the PulseArray. This way we get a pulseArray that starts with 1, 2, 3 in the case we got a random int of 3. When the left_counter is the same size as the randomNumber, the for loop won't change any -1 numbers to 0.

The code for all this looks like this:
```c++
for (size_t i = 0; i < arraySizeLeft; i++)
{
    if (left_counter != randNumber)
    {
        if (pulseLeftArray[i] == -1)
        {
            pulseLeftArray[i] = 0 + left_counter;
            left_counter += 1;
        }
    }
}
        
````

For the function `PulseRight` the same is done, but instead of setting values to 0 we set them to ``stripSize``.

### Debugging

When #define DEBUG is not commented, the following output be printed:
| Serial output - PulseLeft |
| ------ |
| (RIGHT) Adding a pulse to the  ledstrip - Pulse width: + randNumber|
| adding numbers: + i + to the left ledstrip |
| Left counter:  + leftCounter|

| Serial output - PulseRight |
| ------ |
| (RIGHT) Adding a pulse to the  ledstrip - Pulse width: + randNumber|
| adding numbers: + i + to the right ledstrip |
| Right counter:  + rightCounter|

## Updating

When going to the update function, the first thing you notice is that there is a if statment for millis that looks like this:

```c++
if (millis() > pulse_timer + pulse_update_period)
    {
        pulse_timer = millis();

    ...
```

This is done so that we can control the speed of the ledstrip without having to use a delay.

In this if statements there are two for loops which control the led position and color. This function looks like this:

```c++
...
for (int i = 0; i < arraySizeLeft; i++)
{

    if (pulseLeftArray[i] >= stripSize)
    {
        strip->SetPixel(i, 0, 0, 0);
        pulseLeftArray[i] = -1;
    }
    else if (pulseLeftArray[i] >= 0)
    {
        strip->SetPixel(pulseLeftArray[i], myColorR, myColorG, mycolorB);
        pulseLeftArray[i] += 1;
    }
}
...
```

First we check if the pulseArray[i], which we could have set to 0 in the ``PulseLeft()`` function, is higher or same as stripsize. If this is the case, we set this array int to -1. This means that that led animation is done playing.

The second thing we check is if there is a intiger in the pulseArray[i] which is higher than 0. This way we ignore every pulse which is set to -1. If there is a int value higher than 0, we update that pixel using the value of that intiger and the colors from Color.hpp. After this we update the pulseArray[i] with 1, so that the next time it will cycle to the next possition.

The same is done with the right pulseArray. But than instead of checking if it's bigger or same as stripsize, we check if it's 0. We also don't add a 1 to the pulseArra[i], but we subtract one. This way the led effect will go backwards instead of forward. We use the neighbor color for this effect making it look like the neighbor plant is talking to this plant.

```c++
...
for (size_t i = 0; i < arraySizeLeft; i++)
{
    if (left_counter != randNumber)
    {
        if (pulseLeftArray[i] == -1)
        {
            pulseLeftArray[i] = 0 + left_counter;
            left_counter += 1;
        }
    }
}
...
```
After that we update the strip so that the right color is shown. When the update has been done, we black out the full ledstrip so that the next time the ledstrip will be updated, the ledlight that was previously on is now off. This is done like this:

```c++
    ...
    strip->Update();
    strip->ClearStrip();
}
````

### Debugging

When #define DEBUG is not commented, the following output will be printed:

| Serial output - Update | When |
| ------ | ------ |
| (LEFT) + arraySizeLeft + : [+ pulseLeftArray[i], +] | if arraySizeLeft has something else than -1 in it |
| (LEFT) Done playing a full strip | When done playing a full animation |
| (RIGHT) + arraySizeRight + : [+ pulseRightArray[i], +] | if pulseRightArray has something else than -1 in it |
| (RIGHT) Done playing a full strip | When done playing a full animation 