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
The LinkData obtained in the above process is a cell of rigid body states of all the links mentioned in the __tutorial.world__ from the previous [section](https://github.com/jhu-asco/gazebo_rosmatlab_bridge/wiki/Tutorial:-Controlling-rccar-from-MATLAB#loading-car-model-in-gazebo). In our case, we mentioned only one link i.e the car body link. The output of the LinkData can be deciphered using below code

    >> LinkData =        

    [1x1 MatlabRigidBodyState]

    >> LinkData{1}
    MatlabRigidBodyState with properties:

    position: [3x1 double]
    orientation: [4x1 double]
    linearvelocity: [3x1 double]  
    angularvelocity: [3x1 double]     

    >> LinkData{1}.position           
    0.9526                                
    -0.0099                                  
    0.0490                                       

    >> LinkData{1}.linearvelocity                
    1.9013                                           
    -0.0404                                             
    -0.0057                                                

    >> LinkData{1}.angularvelocity                         
    0.0037                                                     
    -0.0101                                                       
    -0.0361   

### Understanding Joint Data
Similar to link data, the joint data is the data of all the joints mentioned in the __tutorial.world__ file. In our case we mentioned four joints in total. Hence the output is 2X4 matrix where each column gives the joint position and joint velocity. 

    JointData =

       19.1124   -0.0058   18.9936   -0.0038
       38.1564    0.0410   37.9543   -0.0088

Notice that since we applied torque to rear wheels they have large non zero angular velocity and the angle should be interpreted as modulo 2*pi.

__Previous__:[controlling-rccar-from-MATLAB][previous_tutorial]<div align="right" >__Next:__[Visualing-Trajectories-in-GAZEBO](https://github.com/jhu-asco/gazebo_rosmatlab_bridge/wiki/Tutorial:-Visualing-Trajectories-in-GAZEBO)</div>:


[previous_tutorial]: https://github.com/jhu-asco/gazebo_rosmatlab_bridge/wiki/Tutorial:-Controlling-rccar-from-MATLAB