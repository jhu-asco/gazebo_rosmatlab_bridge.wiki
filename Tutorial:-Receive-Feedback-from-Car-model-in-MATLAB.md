# Receive Feedback from Car model in MATLAB
 __Description:__ This tutorial shows how to receive joint states and link states during simulaton from Gazebo

> __Prerequisites:__ [Controlling car model from MATLAB][previous_tutorial]

__keywords:__ Gazebo, MATLAB

<!---
Add a table of contents here
-->
# Load model in Gazebo
Run Gazebo world file from [previous tutorial][previous_tutorial].


    gazebo tutorial.world

## Feedback from Joints and Links
We start by creating the bridge between Matlab and Gazebo.

    h = GazeboMatlabSimulator; %Creates a Matlab Bridge using a helper class

Next we apply a torque of 1 Nm to rear wheel joints for 1 second and get the state of joints at the end of the 1 second:

    h.ActuatedJoints = [1;3];% The rear wheel joints
    u = [1;1]; %Torques to be applied
    [LinkData, JointData] = h.Step(1.0,u);%Simulate the trajectory for 1 second with u as the torque

### Understanding Link Data
The LinkData obtained in the above process is a cell of rigid body states of all the links mentioned in the [plugin file](# Load model in Gazebo). In our case, we mentioned car link the rigid body state of the car. The output of the LinkData can be deciphered using below code

    LinkData

[previous_tutorial]: https://github.com/jhu-asco/gazebo_rosmatlab_bridge/wiki/Tutorial:-Controlling-rccar-from-MATLAB