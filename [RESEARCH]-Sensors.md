
# Sensor research


## Author: Vincent Venhuizen


# Sensor concept

The idea is that the sensors will be in the flower pot. There would be 4 (or more) sensors in the pot which can look around if people are closeby. This would be ideal for detecting people, because this way it looks like the plant is scared of the person closeby instead of something else responding to a person.

Here you see an image to clarify this idea:


![alt_text](https://i.imgur.com/MmKZIpv.png)


To make sure the frame will not be detected as a person, we’ll check for 3 entities in range. The third being a person.


# Available sensors

Because the plants need to know if a person is closeby we’ll need a good distance sensor. I’ve done some research online to see which sensors there are and which we can use. I’ve only checked out sensors with a minimum range of 40 cm or higher. I made a list with the most compatible sensors:



*   Ultrasonic Sensor - HC-SR04
*   TFMini - Micro LiDAR Module
*   LIDAR-Lite v3
*   Infrared Proximity Sensor Long Range - Sharp GP2Y0A02YK0F
*   Ultrasonic Range Finder - HRLV-MaxSonar-EZ4
*   Ultrasonic Range Finder - HRXL-MaxSonar-WR
*   Ultrasonic Range Finder - XL-MaxSonar-EZ4


# 


# Contribution matrix


<table>
  <tr>
   <td><strong>Name</strong>
   </td>
   <td><strong>Type</strong>
   </td>
   <td><strong>Min</strong>
<p>
<strong>range (m)</strong>
   </td>
   <td><strong>Max</strong>
<p>
<strong>range (m)</strong>
   </td>
   <td><strong>Max</strong>
<p>
<strong>FOV</strong>
   </td>
   <td><strong>Interfaces</strong>
   </td>
   <td><strong>Price</strong>
   </td>
  </tr>
  <tr>
   <td>HC-SR04
   </td>
   <td>Ultrasonic
   </td>
   <td>0.2
   </td>
   <td>4
   </td>
   <td>15 Degree
   </td>
   <td>PWM
   </td>
   <td>$3.95
   </td>
  </tr>
  <tr>
   <td>Sharp GP2Y0A02YK0F
   </td>
   <td>LED
   </td>
   <td>0.10
   </td>
   <td>1.50
   </td>
   <td>-
   </td>
   <td>Analog
   </td>
   <td>$14.95
   </td>
  </tr>
  <tr>
   <td>HRLV-MaxSonar-EZ4
   </td>
   <td>Ultrasonic
   </td>
   <td>0.3
   </td>
   <td>5
   </td>
   <td>40 Degree
   </td>
   <td>Serial, PWM, Analog
   </td>
   <td>$34.95
   </td>
  </tr>
  <tr>
   <td>HRXL-MaxSonar-WR
   </td>
   <td>Ultrasonic
   </td>
   <td>0.3
   </td>
   <td>5
   </td>
   <td>20 Degree
   </td>
   <td>Serial, PWM, Analog
   </td>
   <td>$99.95
   </td>
  </tr>
  <tr>
   <td>XL-MaxSonar-EZ4
   </td>
   <td>Ultrasonic
   </td>
   <td>0.2
   </td>
   <td>7.6
   </td>
   <td>50 Degree
   </td>
   <td>Serial, PWM, Analog
   </td>
   <td>$49.95
   </td>
  </tr>
</table>


(Source: [https://www.sparkfun.com/distance_sensor_comparison_guide](https://www.sparkfun.com/distance_sensor_comparison_guide)) 


## Conclusion

For the range detection, each sensor would be usefull. Though the field of view of the HC-SR04, Sharp GP2Y0A02YK0F and HRXL-MaxSonar-WR are quite low. That leaves only two sensors; the HRLV-MaxSonar-EZ4 and XL-MaxSonar-EZ4.

Since the **HRLV-MaxSonar-EZ4 **is not only $15, but also has a 40 degree field of view. Using 4 of them we can scan 80 degrees on both sides of the frame to check if there are people close (as seen in the first image)

We can buy them here: [https://www.vanallesenmeer.nl/Maxbotix-LV-MaxSonar-EZ4-Sonar-Range-Finder-MB1040-Pololu-794?gclid=CjwKCAjw583nBRBwEiwA7MKvoC9IygSv_KNv1XnymEaxqBw0s-GygvwwpYOtU8XaJaX--nr88O05oBoCHEIQAvD_BwE](https://www.vanallesenmeer.nl/Maxbotix-LV-MaxSonar-EZ4-Sonar-Range-Finder-MB1040-Pololu-794?gclid=CjwKCAjw583nBRBwEiwA7MKvoC9IygSv_KNv1XnymEaxqBw0s-GygvwwpYOtU8XaJaX--nr88O05oBoCHEIQAvD_BwE) 

If we buy 10 pieces we get a 5% discount.

# Wiring

## Analog wiring

![alt_text](https://i.imgur.com/DyKpUd5.png)

## Digital wiring

![alt_text](https://i.imgur.com/pb6nJ37.png)


# Testing

When testing for the end demo on 19 June 2019 we used the ultrasonic sensor hc-sr04. The sensor we want to use (still) has to be bought and tested.

