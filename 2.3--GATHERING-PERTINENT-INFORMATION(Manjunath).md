

Automatic Curtain Operation Using LDR

<html>
<body>
<!--StartFragment--><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 26px; overflow-wrap: break-word; font-family: &quot;Open Sans&quot;; font-size: 17px; line-height: 31px; color: rgb(34, 34, 34); font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">We have witnessed a rapid inclination towards automation lately. Considering some of the factors such as time consumption, affordability, feasibility and convenience, automation has enhanced our standards of living in numerous ways. Abiding by this notion, we are presenting an Automatic curtain opener model using LDR. It does the task of folding and unfolding of the curtain as per the light intensity outside the window. It is an automatic process and the light intensity is sensed by LDR in the circuit.</p>

Component Name | Value | Quantity
-- | -- | --
LDR |   | 2
555 Timer IC |   | 2
Transistor | Q1BC547 | 2
DC Motor | 12V | 1
Resistor | 330 ohm | 1
  | 470 ohm | 1
  | 1K | 1
  | 100K | 1
Power supply (Battery) | 9-12 V | 1
Capacitor | 820nF | 2
  | 0.01uF | 2
2 channel Relay Module |   | 1
LEDs | Green | 2

<br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>
 
Light Dependent Resistor (LDR):

An LDR is a light sensitive electronic component. The resistance changes with the intensity of light incident on it. Values of the resistance of the LDR ranges over many orders of magnitude. The value of the resistance falls as the level of light increases.

![image](https://user-images.githubusercontent.com/104907839/169993096-b625cbf9-99a3-4015-91d4-ae4a965b1018.png)

555 timer IC:
The 555 timer IC is a precision timing device which can act as either a simple timer to generate single pulses or long time delays, or as a relaxation oscillator producing a string of stabilized waveforms of varying duty cycles from 50 to 100%. The basic 555 timer gets its name from the fact that there are three internally connected 5kΩ resistors which it uses to generate the two comparators reference voltages.

![image](https://user-images.githubusercontent.com/104907839/169993709-33075947-0a86-4bf1-955a-dc8ee97569d1.png)




DC Motor:
When a magnetic field and an electric field interact, a mechanical force is produced. The DC motor or direct current motor works on that principle. This is known as motoring action. An electric motor operated by DC (direct current) is known as a DC Motor. A DC motor converts DC electrical energy into mechanical energy.

![image](https://user-images.githubusercontent.com/104907839/169993795-27a987e8-8f49-4431-9ae5-732d80718638.png)


Block diagram


![image](https://user-images.githubusercontent.com/104907839/169992395-ef42a67d-ef6a-4122-bdc8-b40f5aa19101.png)




Working
Two separate LDR circuits are used here. One senses the darkness and other one is for light sensing. Deploying two separate circuits, one for sensing the light and the other for the darkness, ensures the proper reversal of rotation of the motor in one of the case


The output of the respective LDRs are connected with two timer ICs set with time delays sufficient to fold and unfold the curtain.
Light sensing LDR circuit is inactive when exposed to darkness and vice-versa.
Output of the respective timers reaches the motor via 2 channel relay module.
Motor runs for the time period determined by the delay provided in each of the cases and the curtain moves accordingly.
The time delay for each of the cases can be set by using different values of resistor and capacitor in the timer circuit. Thus, the time delay can be determined using the following formula:




![image](https://user-images.githubusercontent.com/104907839/169994244-22ec15b8-0666-4cf1-bc95-895f2e9b6ee3.png)




![image](https://user-images.githubusercontent.com/104907839/169994316-f25d4957-9588-43cf-b772-9d1f93ff07ab.png)

