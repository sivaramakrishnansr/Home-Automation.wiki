This project aims to design and to implement an economical but yet flexible and secure Wi-Fi based home automation system and a voice controlled android application on a Wi-Fi enabled mobile phone to control and monitor the system. This system is capable of controlling and automating most of the house appliance through an easy manageable mobile
interface to run and maintain the home automation system. The proposed system has a great flexibility by using Wi-Fi technology which is present in almost every household to interconnect the various appliances and the mobile; thus eliminating the need for other installations in the house that provide medium of communication.

There are three main components which are involved:-

![Components of the Home Automation System](https://github.com/sivaramakrishnansr/Home-Automation/blob/master/Pictures%20fo%20Wiki/1.JPG)

### Android Application

The Android application enables the user to control the various devices which are present in the home automation system. It provides a GUI which depicts the various functionality such as turning on and turning off a bulb, turning on and turning off a fan,unlocking the main door with a password and monitoring visitors.

A Service Class is implemented to establish communication between the application and the server running on the microcontroller. Every time a message needs to be passed to the server, an object of the service class is called. This object in turn calls an AsynTask, which creates the socket connection between the phone and the server. Once the message is transmitted, the object of the service class is destroyed. This is a safe method of handling a socket connection without using threads.

![Service Class](https://github.com/sivaramakrishnansr/Home-Automation/blob/master/Pictures%20fo%20Wiki/Asynctask.JPG)

### Server

The application server running on Arduino Yun is written in python. The application server waits for the message from the phone. At first, the phone establishes a connection to the Application Server. After this, the message is transmitted by the phone. Once the message is received the Application Server, writes the message to a terminal which is common to both Linino and the arduino board. The common terminal is present in dev/ATTH0 .The Arduino Board reads the message from the terminal and performs the necessary action. The Application Server binds to a particular IP and PORT. In this case the IP is the IP of the Linino and the PORT is the same port through which the application sends the message. The Application Server is programmed to listen to ten connections at the same time.

#### Camera Server

Camera server is the server which turns on the camera and takes pictures as and when there are any movements observed. The movements are caught by a hardware device known as a PIR sensor. Once a movement is created, the
Arduino Board starts a Process. This process runs a command to take a picture using the camera. The picture which is taken is transferred to the phone via socket communication. 

![Camera Server](https://github.com/sivaramakrishnansr/Home-Automation/blob/master/Pictures%20fo%20Wiki/camera%20server.JPG)

### Arduino Sketch

Arduino sketch is written in C. Every Arduino sketch consists of two blocks. The setup block and the loop block. The sketch receives the message from the Linino. Based on the message received, the Arduino Board performs
the necessary action. The messages received by the arduino ranges from numbers zero to four.


* 0(zero) - Arduino sets pin number 7 to LOW
* 1(one) - Arduino sets pin number 7 to HIGH
* 2(two) - Arduino sets pin number 8 to LOW
* 3(three) – Arduino sets pin number 8 to HIGH
* 4(four) – Arduino turns the servo motor by 75 degrees and returns to its original position after five seconds
The conditional statements which are used to compare the messages are put in the loop block. Since the loop block is executed infinitely, the conditions are checked for every execution.
