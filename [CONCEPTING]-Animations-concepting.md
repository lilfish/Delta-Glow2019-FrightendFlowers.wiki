
# Animations Conceptings
## Author: Davey Hurkmans

# General rules for the concepts



*   Lighting differs based on the distance between people and installation. 
*   Each flower has its own unique color.
*   When a plant dies all the lighting will shut down in both his roots
*   When a plant gets revived by his neighbours the flow of electricity will gradually go back from the point of his neighbours to the shut down plant

The communication between flowers has four states:

1. Flower is not communicating 

2. Flower sends a message

3. Flower receives a message

4. Flower thinks what to send

In the animation, we need to take care of two factors, what is going on with communication led and the roots of the plant during each of the before described phases.


## 


## Concept #1

Pots will all be connected to a arduino in the middle of the installation with individual LED Strips and whenever a sensor is triggered the led strip will shine less bright. The plants will only display their unique color in their own pot and it will mix its own color with white pulses.

For communication between the plants i have multiple ideas:



*   Voice control pulses (speech converted into light pulses)
*   Random pulses in between 1 to 4 and show multiple pulses for 1 string of communication
*   Plants talking faster when in one or more are in danger

The communication has to be clear and show the main idea to the crowd.

When the plant is Alive:


<table>
  <tr>
   <td>Phase
   </td>
   <td>Inside led animation
   </td>
   <td>Communication led animation
   </td>
  </tr>
  <tr>
   <td>Flower is not communicating 
   </td>
   <td>It shines his own color mixed with clear white with flashy animations
   </td>
   <td>It will be clear white but really vibrant
   </td>
  </tr>
  <tr>
   <td>Flower sends a message
   </td>
   <td>It shines his own color mixed with clear white with flashy animations
   </td>
   <td>It will send short hops of data in his own color
   </td>
  </tr>
  <tr>
   <td>Flower receives a message
   </td>
   <td>It displays the message in a loop in his own color inside his pod
   </td>
   <td>It gets a message from another plant in another color
   </td>
  </tr>
  <tr>
   <td> Flower thinks what to send 
   </td>
   <td>It displays the previously received message in a loop in his own color inside his pod
   </td>
   <td>It will be clear white but really vibrant (if nobody is sending anything to him) 
   </td>
  </tr>
</table>



## 


# Concept #2

All flowers are connected to each other. Each flower two led strips, one is inside the flower pot, the other is its way of communication with other flowers.

**_<span style="text-decoration:underline;">The idea is that the plants keep a bit of information of each other in their own pots so the color of other plants will be displayed in a rainbow effect.</span>_**

When plant is alive


<table>
  <tr>
   <td>Phase
   </td>
   <td>Inside led animation
   </td>
   <td>Communication led animation
   </td>
  </tr>
  <tr>
   <td>Flower is not communicating 
   </td>
   <td>It is lightened up with the color of flower 
   </td>
   <td>The led strip is lightened up with a white color 
   </td>
  </tr>
  <tr>
   <td>Flower sends a message
   </td>
   <td>It is lightened up with the color of flower 
   </td>
   <td>The led strip is sending a signal with the color of the plant 
   </td>
  </tr>
  <tr>
   <td>Flower receives a message
   </td>
   <td>It is lightened up with the color of flower 
   </td>
   <td>The led strip is sending a signal with the color of the plant 
   </td>
  </tr>
  <tr>
   <td>Flower thinks what to send 
   </td>
   <td>The process is shown with an animation of the rainbow, in the result of with the color of the flower is sent
   </td>
   <td>The led strip is lightened up with a white color 
   </td>
  </tr>
</table>