##Charter
  
###Project Overview
This project is intended to build a group of simple robots that can be arbitrarily assembled to form a system. While each robot only has one leg which moves forward and backward, the system can perform much more complicated tasks such as walking, making turns and rotating. Moreover, theses collaborative tasks are done through the communication and cooperation of all robots, with no instruction sent from an overseer.
  
###Project Approach
The mechanical structure of the robots consists of a 3D-printed body frame and a servo motor driven leg. The main processor of the robot is ESP8266, a low-cost, Wi-Fi embedded board connected with a BNO055 IMU. The absolute position of the robot will be calculated by a cortex M0 ARM processor in BNO055, and transmitted to ESP8266 through I2C.  
During phase 1 and 2, all the robots will be connected to the host through a single, shared network. The data sent from each robot will be handled by a server program, and then used to calculate an optimal moving strategy. A virtual processor corresponding to a robot will direct each robot during this process. In later stage, the host is no longer needed, and each robot will be able to communicate with its neighbours directly.
  
###Project Objectives
####Phase 1
Milestone 1: Complete a robot prototype (with its body frame, leg, and boards installed) which can be controlled by the host over Wi-Fi.
- Finish the blueprint of the robot for phase 1
- Be able to control servo through PWM signal sent from the board
- Be able to read IMU data
- Setup a local web server; send IMU data to the host and fetch movement instructions
- Get 1st prototype, assemble all the parts; the robot can move  
*Major Deliverable: 04/24 a robot whose leg can be controlled through Wi-Fi*

Milestone 2: Complete a system of 3 - 5 robots. The system can walk steadily on a flat floor for an hour; its movement is directed by a pre-determined algorithm sent from the host through Wi-Fi.
- Revise the blueprint of the robot for phase 1, get more robots 3D-printed
- Complete an algorithm guiding the movements of several robots given a specific form of the robot system
- Assemble all the robots; test algorithm;  
*Major Deliverable: 05/08 - a system of robots that can move steadily on the ground, guided by instructions sent from host*

####Phase 2
Milestone 3: Complete at least one system of 3 - 5 robots. Systems of other forms may be built if time permits. The system can move steadily in moderate environments directed by instructions sent from its corresponding virtual host; while each host learns how to cooperate with others in novel situations through machine learning. 
- select appropriate parameters for machine learning
- build a working database for learning
- build virtual models for robots
- to be determined…  
*Major Deliverable: end of the quarter - a system of robot that learns how to move through past experience*
  
###Constraints, Risk and Feasibility
The biggest stumbling block is the analysis of data collected from each robot, using an effective and efficient learning algorithm to derive a feasible walking strategy based on the data.  
**Potential risk:**
- Low frequency of data collected from robots. Optimise the program in both host and robots.
  
##Group Management
As there are only two members in the team, team collaboration is very easy and swift. Decisions are made through consensus. Both team members are multidisciplinary and able to help the other, regarding tasks as well as ensuring timely delivery.
  
##Project Development
|Hardware(per robot)|Price|
|:-----------------:|:---:|
|ESP8266|$8.99|
|BNO055|$39.99|
|K-Power M0900 Servo|$11.21|

We started out with ESP8266 and MCP6050 as IMU. Soon we found out that interpreting the sensor data into actual orientation data is quite difficult and time-consuming. As this is not the focus of our project, we decided to use the ready-made sensor fusion algorithm and BNO055 instead. BNO055 is pretty expensive but saves us sufficient time to start our development.
  
##Gantt Chart
(to be updated)
