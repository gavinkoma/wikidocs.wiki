# Tutorial Regarding Reaching Kinematics

## Pre-Imaging Checklist
There are a few things that should be done before the imaging begins:

1. Start by shaving the rats from the wrist to a point that is well above the shoulder joint. (If the shaving is not done high enough, the markers will be blocked when the rat reaches out of the box.)
2. The joints should be colored using the same colors as in previous videos. By using the same colors, DLC will have less trouble to predict joint location and less trouble with automatic tracking once we train a network.
3. Once you've shaved the rat, place the rat in the reaching box & turn on the light so the rat can adjust to the new environment! They'll be less stressed when it comes time to record them reaching!

To be done: | Checklist:
--- | :---: 
Shave rats to expose well-above shoulder joint: | [ ]
Mark joints with corresponding color: | [ ]
Shoulder (Green): | [ ]
Elbow (Magenta): | [ ]
Wrist (Blue):| [ ]

>We've been marking the rats in the above manner. It's important to use the same colors as previously used to facilitate training the DLC network. Stick with these colors!

## Getting Started 
### Turn things on and prepare the computers.
1. Turn on the large spotlight (if you haven't already) that is aimed at the reaching rig. Previous wiki pages state to just plug in the power cord, but this is no longer true. Turn on the spotlight by adjusting the knob to any setting other than "off." 
2. Set the computer running the treadmill (TMILL4MERB) to a neutral state by closing all open terminals or other software. Internet windows can be open (such as these instructions) but close any programs that might waste the computer memory. 

### Check Cameras for Focus, Aim, and Brightness
You will need to perform these steps for the other two computer systems (not needed for TMILL4MERB). These steps will need to be done for both CAMCOMMERB1 and CAMCOMMERB2.
1. Double click the XiCam Tool icon on the desktop.
2. Click the play arrow in the upper left to get a live window. 
3. Adjust the focus, aim, or brightness by physically manipulating the cameras. 
4. Close down the XiCam Tool program prior to switching computers and make sure neither CAMCOMMERB1 nor CAMCOMMERB2 have the XiCamTool program open before beginning the next steps. If either computers have XiCamTool running, then our ROS system will not activate.

## Launch Robot Supervisor (ROS) [Robot Operating System] and the Treadmill and Camera Systems
1. Open a new terminal window
2. Type the following command: `roscore`
3. Proceed to open a new terminal window with the following command: `ctrl + shift + t`
4. Change the current working directory by using this command: `cd ~/catkin_ws`
5. Type the following after: `roslaunch tmilltracker_ros tmill4merbsystem.launch`

