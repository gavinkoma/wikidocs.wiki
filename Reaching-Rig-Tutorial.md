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
6. Program will require you to input an Animal Number. The Animal Number should correspond to the rat that you are imaging as it will be included in the metadata going forward. If the number of the rat is not important, then enter 10 and press `enter`.
7. Enter the weight of the rat; if not important, enter 10, press `enter` and continue.
8. Enter any Trial Notes regarding the trial; if not important, enter 10, press `enter` and continue.
9. After inputting all necessary notes, a window will appear with a top-down image of the set up. This is not an important aspect for reaching experiments as this is used for treadmill tracking. If you'd like, you can follow the following steps but it is not necessary. Press `p` to close the window and continue with imaging. 
   - The top down camera view of the treadmill is fine but the black rectangle does not cover the treadmill belt area, then hit `o` and drag a new rectangle over the correct area. 
   - If the top down view of the camera is not good, hit `p` to close the window, then hit `d` to bring up a full live view of the camera. At this point, you can adjust the camera until the treadmill belt is in full view of the camera. Now you can hit `d` to close the view and subsequently hit `p` to bring up another single view preview image, and then hit `o` to click and drag and redraw the ROI rectangle. Once this is completed, hit `p`.

## Camera Calibration
Now we want to ensure that the we have images of calibration objects prior to obtaining reaching videos. These imaged calibration objects will allow us to process our reaching videos into a 3D coordinate system. Without the calibration object, we wont be able to translate our cartesian coordinate system from pixel-axes to metric-axes.
1. Place the lego calibration object into the reaching container and press `k` to dump a single frame into the computer's `camera_data` folder. Place the object like this: 

![Calibration Object, reaching rig](https://github.com/gavinkoma/wikidocs/blob/main/images/PXL_20220131_180421112.jpg "Calibration Object Example")

> Note that the middle column of the calibration object is in-line with the slit of the reaching rig. It is important to also note the calibration object's orientation towards the front of the rig. It must be placed like this.

## Injections (optional)
At this point in the experiments, animals should be injected with whatever solutions required. Account for incubation time. Be sure to weigh & inject the proper amount into each individual rat. 

## Data Collection
1. Once the animal has been properly marked, place the rat within the reaching rig with the top closed with its corresponding lid. 
2. Begin experiment. 
3. Once the rat has performed an adequate reach, press `shift + D` to save the images and place them into a folder within `camera_data`.
4. The video will rake ~45 seconds to save and will not allow another image to be taken during this time. This is a good chance to let the rat rest & give them a treat for a good reach! 
5. The terminal will print "Cameras Ready" once the video has been saved. At this point, you can proceed with your next trial and record your next video. 
6. These steps should be repeated until the desired amount of trials has been obtained. 

## Finishing a Rat & Preparing for the Following
1. In order to exit the tracker, press `q` followed by `ctrl + c` in the terminal window. This resets the tracker for the next animals. 
2. Now type `roslaunch tmilltracker_ros tmill4merbsystem.launch`. This will restart the ros tracker and you will be required to enter an Animal Number, Animal Weight, Trial Number, and any corresponding Trial Notes. 

## Save Videos
Once you have finished your entire experiment, place all of each rat's trials into a folder that specifies the rat. Then place these folders into another general folder with either the trial name and/or date. This folder (containing all of the day's work) will be uploaded to the servers later for data analysis and image tracking.





