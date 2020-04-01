# Capabilities of Real-World vs Simulated Actors
<p align="justify">
The <b> Vacuum World </b> test-bed is only a simulation model of a practical application. In a real-world representation of <b> Vacuum World </b> the agents are likely to be cleaning robots, and must have a number of physical capabilities. For instance, any type of cleaning robot (white, orange or green) is supposed to have sensing capabilities to access the current state of the environment, communication capabilities to send messages to other robots, as well as receive messages from them, and physical actuating capabilities to move around and to clean the dirt at a location. We also assume a camera sensor in the front of the robot that enables it to see whether there is dirt at a location in front of it, including the location where it stands. Two wheels on the sides allow the robot to move forward and turn left or right by 90°. A speaker actuator at the back allows the robot to send messages, while a listener sensor, also at the back, allows the robot to capture messages sent by other robots. We assume further that underneath the robot there are another two wheels, one in the front and another at the back, to balance it; these smaller wheels are not fixed in one direction as the larger ones, so that they do not cause friction when the robot turns with the large ones. Also under the robot, there is a powerful vacuum tool that allows the robot to collect the dirt that it sees using its camera sensor. A diagram that identifies a cleaning agents capabilities is given below.
</p>


<div align="center">
<img src="https://github.com/dicelab-rhul/vacuumworld/wiki/images/cleaner.png" width="750">
</div>

<p align="justify">
The user agent is supposed to be an uneducated human (although we model it as another robot) who spends time by engaging in the anti-social behaviour of fly tipping, and wears a pair of insulating headphones to ignore any received communication. 
</p>

<p align="justify">
For simplicity of the implementation, in <b> Vacuum World </b> the agents only approximate the assumed robotic capabilities in that there is only one sensor for perceiving the state of the environment, one sensor for receiving communication from other robots, an actuator for physical actions and an actuator for communication.
</p>

