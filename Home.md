Kapsul Board Test
Group2: Shipeng Yang & Ziheng Liu

1. Have you accomplished your baseline goals?
We have accomplished our baseline goals.

2. Have you accomplished your reach goals?
We have accomplished our reach goals except a little of WIFI part. 
For the WIFI part, we have seen some tutorial materials and find the way to send the data. However, we write codes of Arduino using Atmel while ESP32 requires Arduino IDE. It requires a lot of time to turn the Atmel code into Arduino IDE, but the basic functions have been realized separately. 

3. Problem - why it is important and challenging. Have a clear problem statement - what is the problem and why are you trying to solve it. How are you solving it. How well do you solve it.

Problem: Test the functions of Kapsul GPIO, including FAN_PWM, FAN_TACH and COMP_CNTRL and the UI LEDs.
It is obvious that this is not a fancy job but is practical and important because every new product needs to test before coming out. It is challenging because we should find an cost-effective and valid way to realize the test.
We want to solve some realistic problems, which require not only the technical skills, but also the communication skills. As an EE engineer, I should learn the process and technique to test a product, which is a very practical and necessary skill for job hunting in the future.

We started at e-mailing question list to Don and tried our best to understand the unit test, then we had regular meetings with Don and had a real board to check the schematic and to upload the source code. Gradually, we got familiar with the test and formed our own design of the test. Then we spent plenty of time on writing the code and debugging. At last, a circuit was designed according to our software.

We have done the baseline goals and some reach goals. For the unfinished WIFI part, since time was limited and it required time to change the code in ATMEL into Arduino IDE, we did not send the test result through the test microcontroller. However, we have spent time on solving the mutual communication between Arduino and control board and the tutorial materials on ESP32 WIFI function. 
What I want to stress out is that, we did not spend much time on designing a fancy mechanical thing because there is no reason for a boss to spend money on using a complex machine if the test could be done with an Arduino and several buttons. Also, since we need to return the Kapsul board after the project, we cannot change the 

4. Overall system architecture with description of the approach and the key system functionalities (include image)
 
The top button can light the UI LEDs when it is pushed
The below button can change the status of the Compressor when it is pushed
The light of PB5 will indicate the function of FAN_PWM and FAN_TACH if it is turned on

Description: We create test case and new command in the control board, and use Arduino, serves as a virtual fan, to send the command line. The mutual communication between two chips realizes the test. 

5. Hardware effort - what did you make with detailed technical description (include image)
Design an off-board circuit to start the test and show the test result
For this part, the design is very simple since the kapsul board should be returned after this project, we cannot change the way of connection between GPIO and off-board circuits.
 
 
PC0---COMP_CNTRL
PB0--- FAN_PWM
PB4--- FAN_TACH
PD0---TX
PD1---RX
PD2---UI button
PD3---Compressor button
 

6. Software effort - what did you make with detailed technical description (include image)
Read codes
We have kept reading the codes, mainly including: Fancontrol.c, CompressorControl.c, TempCntrl.c, ACS724CurrentDriver.c, UserInterface.c, NoriaCommands.c. In order to find the particular function to realize the test, we draw the layouts of main codes, which become important reference in the later test.
 
 
 

Change the source code to test directly
Based on our understanding of the code, we try to change the source code to check the output differences. Finally, we find the exact positions to control the PWM and TACH. Then, we figure out the relation between these two GPIO, using the multiplier to give the pulses and using oscilloscope to check the PWM. The results verify our assumption that when the current speed is less than target speed, the PWM will increase until they are equal and vice versa. The test excel records show the details of test. (video & test excel)
 
 
(video in the Youtube: Fan1, Fan2)

Use and create commands to realize the test
We use FIDI Friends to communicate with the control board through Tera Term on the laptops. After reading the Parameter.c and NoriaCommands.c, we can use the commands to set and get the status.
Also, we successfully create new commands to turn on the LEDs and to set target speed, which requires not only following the complex format in NoriaCommands.c but also creating new cases in the exact position in the source code.
(video in the Youtube: Command_UI)


Use Arduino uno to create a virtual fan
In order to get rid of the waveform generator and oscilloscope, we decide to use Arduino to create a virtual fan, which could receive the PWM from control board and send correlated TACH impulses back to the board. The TACH impulses can be accelerated or decelerated according to the difference between the target speed and current speed. Next, when these two speeds are equal, the PWM generated by the control board will not change any more and then we turn on the light of PB5 to show the result, which indicate that if the outer device works well, the control board can do it job correctly.
What’s more, we use the command we create to change the target speed, it is clear that the unchanged PWM starts to change because it needs to control the virtual fan to achieve the new speed.
(video in the Youtube: virtual)

Use Arduino to send command and remove all the laptops and multipliers
The next milestone for us is using Arduino to command the control board. It is not as easy as include uart,h and just use printf to realize the communication because the command line is not stable and communication between two MCUs is also troublesome. At first, we corrected the Baud rate, the wire connection, the “printf” format in Arduino and have tried a lot of times. But the command still cannot be sent successfully. At last, we found that the control board cannot deal with the string in terms of the low speed, so we send commands character by character and delay proper time. What’s more, there are some tricky things in this communication which we could not fully understand. For example, in the main.c we need to define the F_CPU as 20000000L and in the uart.h the value should be 16000000L.
(video in the Youtube: UI_without_laptop)

Combine separate test functions into an integrated code
When it comes to combination, things get complex because the different functions could affect each other by interruption. We spend a lot of time on adjusting the codes because the value needs to be rechecked and the priority of interruption ought to be carefully taken into consideration.
Also, during this time, by using Arduino to send different command, we successfully test the COMP_CNTRL, which is combined into the final codes, too. The output can change from 0v to 3.5v when a button is pushed.
(video in the Youtube: uipwmtach_without_laptop)


Wi-Fi client and socket server
In this part, we built a Wi-Fi client using esp32 micro controller and a python socket server. We plan to use these implementations to send the PCB MAC address and test results to a local Wi-Fi server. For the Wi-Fi client part, we used the wifi.h library in Arduino Studio. After we connected to the Wi-Fi based on the Wi-Fi name and password, we created a Wi-Fi client object and call the connect method on our WiFiClient object, using IP address as the first input and port number as the second input. Then we use Python to build a local server. We imported the socket module in Python and called the bind function to set the IP address and port number. When the IP address and port number matches between the Wi-Fi client and server, the server start to receive data from the client. As the following data shows, the frame of MAC address and test results transferred successfully. This part should be improved to store the received message in a database, so that it can be used for serial testing. 
7. Other effort - mechanical, clinical, etc.
None

8. How did you evaluate the system and performance results (include image)
The top button can light the UI LEDs when it is pushed
The below button can change the status of the Compressor when it is pushed
The light of PB5 will indicate the function of FAN_PWM and FAN_TACH if it is turned on

Also, we can use oscilloscope and multiplier to show the PWM and voltage changes.
The final video on the Youtube could verify that.

9. Why this project is awesome?
a. We can talk with the boss in a real company, which is a good and challenging chance
b. We can test a board for future product, which means that the effort may contribute to improving real life
c. We learn the ability to read complex codes patiently and carefully5005
d. Debugging with my teammate is full of joy 
e. Improve the knowledge of real-time embedded system in more practical way

10. Video, github links
Youtube link:
https://www.youtube.com/watch?v=5fZwektxVws&list=PL5Sg8lh1sO_NRlPYjSNK8-Zj7MRy-M_WS&index=1


