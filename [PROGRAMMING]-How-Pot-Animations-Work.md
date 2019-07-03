# How Pot animations work
## Author: Vincent Venhuizen

>  If you don't know how the WS2812Strip class works it might be smart to read this one first [here]([PROGRAMMING]-How-The-WS2812Strip-Class-Works)

>  The PotAnimator uses the ``IAnimator`` interface. 

## Available functions

| Function | What is does |
| ------ | ------ |
| ``void StartFadeIn()`` | Start the fade in effect on a ledstrip |
| ``void StartFadeOut()`` | Start the fade out effect on a ledstrip |
| ``void StartPulseEffect()`` | Show a pulse effect on a strip |
| ``void Update();`` | Updates all the fade effects that have started. |
| ``void TurnOffLeds();`` | Turn all leds off of that strip |
| ``void TurnOnLeds(int r, int g, int b);`` | Turn all leds on with a int r, int g, and int b for rgb. | 

# FadeIn

The FadeIn function fades brightness of the ledstrip from 0 to 255.

In the program we first check if the ``StartFadeIn_Bool`` is true, this will set be true trough the function ``StartFadeIn()``.

```c++
if (StartFadeIn_Bool)
    {
    ...
```

After that we check if the ``fadeIn_counter`` is the same as ``fade_speed``. If this is not the case, the ``fadeIn_counter`` will gain 1. After that the brightness of that point is calculated using the private ``SinEasingFunction`` function. This will return a brightness in a float. We'll cast this to int and with the WS2812Strip class we change the brightness with the ``SetBrightness`` function.
This looks like this:

```c++
...
if (fadeIn_counter != fade_speed)
    {
        fadeIn_counter += 1;
        float brightness = 0;

        brightness = SinEasingFunction(fadeIn_counter, 0, max_brightness, fade_speed);

        strip->SetBrightness(int(brightness));
    }
...
```

if the ``fadeIn_counter`` is the same as ``fade_speed`` we set the boolean ``StartFadeIn_Bool`` to false and the ``fadeIn_counter`` to 0.

```c++
...
else
    {
        fadeIn_counter = 0;
        StartFadeIn_Bool = false;
    }
}
```
### Debugging

When #define DEBUG is not commented, the following output will be printed when the FadeIn function is running:

| Serial output - Update |
| ------ |
| Fade in effect - counter: + fadeIn_counter |
| Brightness is set to: + brightness |

# FadeOut

The FadeOut function looks very similar to the FadeIn function. The only difference is that the brightness that is calculated with the private ``SinEasingFunction`` function is subtracted from the ``max_brightness``. This will reverse the function.

### Debugging

When #define DEBUG is not commented, the following output will be printed when the FadeOut function is running:

| Serial output - Update |
| ------ |
| Fade out effect - counter: + fadeIn_counter |
| Brightness is set to: + brightness |

# PulseEffect

The PulseEffect function also looks very similar. The big difference here is that when the counter ``fadeEffect_counter`` is the same or smaller than ``fade_speed``, the effect will be reversed by subtracting the brightness, calculated with the private ``SinEasingFunction`` function, from the ``brightness``.

```c++
if(StartFadeEffect_Bool){
        
        float brightness = 0;
        if (fadeEffect_counter != fade_speed)
        {
            fadeEffect_counter += 1;
            if (fadeEffect_counter <= fade_speed / 2)
            {
                brightness = max_brightness - SinEasingFunction(fadeEffect_counter, 0, max_brightness, fade_effect_speed);
            }
            else
            {
                brightness = SinEasingFunction(fadeEffect_counter, 0, max_brightness, fade_effect_speed);
            }

            strip->SetBrightness(int(brightness));
        }
        else
        {
            fadeEffect_counter = 0;
            StartFadeEffect_Bool = false;
        }
    }
```

### Debugging

When #define DEBUG is not commented, the following output will be printed when the PulseEffect function is running:

| Serial output - Update |
| ------ |
| fadeIn&out effect - counter: + fadeIn_counter |
| Brightness is set to: + brightness |

## In debug mode

In the debug mode the ``fade_speed`` and the ``fade_effect_speed`` are set to 20. Without debug the speed for ``fade_speed`` is 3000 and the ``fade_effect_speed`` is 1000. This is done because the serial print takes alot of time, which is an annoyance while debugging. 

# Update

In the update function the functions above are updated each time the update function is called. Making the animation look nice and non blocking for the other code of the main file (.ino)

---

# Easing functions

In the pot animations we make use of a certain easing function, this function is called ``SinEasingFunction(float t, float b, float c, float d)``.

The letters have the following meaning:

* time: the elapsed time
* begin: initial value of a property (width, left, margin, opacity, 
* change: displacement, (end value - start value)
* duration: total time the animation will take

In the pot animations we use the Sine function. There are more functions like this and they can be found [here](https://github.com/jesusgollonet/ofpennereasing/tree/master/PennerEasing)

> for other languages than C++ check [this page](http://robertpenner.com/easing/)

If you want to see a visualization on how these functions work you can [check this page](https://easings.net/en)
