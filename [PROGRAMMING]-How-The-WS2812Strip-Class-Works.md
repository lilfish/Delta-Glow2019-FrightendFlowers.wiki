# How the WS2812Strip class works
## Author: Vincent Venhuizen


>  If you don't know how classes work it might be smart to read this one first [here]([PROGRAMMING] How to work with the classes)

>  The WS2812Strip uses the ``ILedstrip`` interface. 

## Available functions

| Function | What is does |
| ------ | ------ |
| ``int GetSize();`` | Returns the size of a ledstrip |
| ``void ClearStrip();`` | Set all the leds off on a ledstrip |
| ``void SetPixel(int pos, uint8_t r, uint8_t g, uint8_t b);`` | Set a certain pixel to a rgb value, pos = pixel. Rgb = color |
| ``void SetBrightness(int brightness);`` | Set the brightness of a full ledstrip with a int |
| ``void Update();`` | FastLED.show(); updates the whole ledstrip |
| ``void TurnOffLeds();`` | Set all the leds off on a ledstrip & update | 
| ``void TurnOnLeds(int r, int g, int b);`` | Turn all the leds into a certain color on a ledstrip |

## Initializing a ledstrip

When adding a ledstrip you have to give the ledArray, the amounts of led and the brightness. This function looks like this:

```c++
WS2812Strip::WS2812Strip(CRGB *ledArray, int amountOfLeds, uint8_t brightness)
{
    this->ledArray = ledArray;
    this->amountOfLeds = amountOfLeds;
    FastLED.setBrightness(brightness);
}
```

Doing this makes sure that the ledstrip is of that class and has the functions stated above.

## SetPixel

All functions are self explanatory, except for the setpixel function:

When setting a pixel you have to pass the position of that certain pixel and the rgb values in int r, int g and int b.

If the position is the same size as the amounts of leds on the strip, the position will subtract one. This is to avoid weird errors.
After that the pixel is set to that color using the FastLED function. This looks like this:

```c++
if (pos == amountOfLeds)
{
    pos -= 1;
}
//sed the color for that position
ledArray[pos] = CRGB(r, g, b);
```

### Debugging

When #define DEBUG is not commented, the following output will be printed:

| Serial output |
| ------ |
| Led array - + R + G + B + : |
| + all the led positions |
| --------- |
| + amountOfLeds |
