 __Description:__ This tutorial shows how to plot trajectories in Gazebo

  __Prerequisites:__ [Controlling car model from MATLAB][previous_tutorial]

__keywords:__ Gazebo, MATLAB

<!---
Add a table of contents here
-->
## Starting Gazebo
We modify the gazebo world file from [previous_tutorial](https://github.com/jhu-asco/gazebo_rosmatlab_bridge/wiki/Tutorial1:-Controlling-rccar-from-MATLAB#loading-car-model-in-gazebo) as:

    <?xml version="1.0"?>
    <sdf version="1.4">
      <world name="default">
        <!-- Ground Plane with visual plugin -->
        <include>
          <uri>model://ground_plane_with_visual_plugin</uri>
        </include>
      </world>
    </sdf>

We load a modified version of ground plane from gazebo added with our visual plugin. The visual plugin is usually added to some static object at global origin. You can look at the model [here](https://github.com/jhu-asco/gazebo_rosmatlab_bridge/blob/master/models/ground_plane_with_visual_plugin/model.sdf) on how to load the visual plugin. In particular this is an extract of the code where plugin is added:

     ...
     <visual name="visual">
        <cast_shadows>false</cast_shadows>
        <!-- Add Visual plugin here -->
        <plugin name="trajectory_visualizer" filename="libtrajectory_visualizer.so"/>
        <geometry>
     ...

> __Self Check:__ Try adding the visual plugin to Gas Station model from Gazebo. You have to modify the model.sdf file usually located in ~/.gazebo/models/gas_station/model-1_x.sdf

## Plotting Trajectories
We start by creating the bridge between Matlab and Gazebo.

    h = GazeboMatlabSimulator; %Creates a Matlab Bridge using a helper class

Next we create a visual marker to plot in Gazebo

    markerinfo = MarkerInfo;%Convenience class to store information about the trajectory being published
    markerinfo.color = [0;0;1;1];%Blue Color is provided as RGBA. A does not matter for now. The numbers should be between 0 and 1
    markerinfo.id = 1;%Unique id to mark the trajectory. This is used to add/modify points to previous trajectories

Finally we show various actions that can be taken with the visual plugin in the below code. Run each block of code separately to see different trajectories pop up in Gazebo.
    
    theta = 0:0.01:2*pi;%Angles    
    points = [cos(theta); sin(theta); (1/(2*pi))*theta];%Creating a Helix of pitch = 1
    h.PublishTrajectory(points,markerinfo);

    %Publish a different trajectory:
    markerinfo.id = 2;%Change id
    markerinfo.color = [0;1;1;0.5];
    points(1:2,:) = points(1:2,:)+0.5; %Shift by 0.5 m
    h.PublishTrajectory(points,markerinfo); %Republish a new trajectory

    %Add Points to existing trajectory:
    markerinfo.id = 1;%Choose 1st trajectory
    markerinfo.action = markerinfo.ADD;%Add points to existing trajectory
    points = [cos(theta); sin(theta); 2*theta];%Add another loop to the helix
    h.PublishTrajectory(points,markerinfo);
    
    %Delete existing trajectory:
    markerinfo.id = 2;%Choose second trajectory
    markerinfo.action = markerinfo.DELETE;%Delete action selected
    h.PublishTrajectory([],markerinfo);

    %Modify existing trajectory
    markerinfo.id = 1; %Choose first trajectory
    markerinfo.action = markerinfo.MODIFY; %Modify existing trajectory
    points = [cos(theta);sin(theta); ones(1,length(theta))]; %Circle
    h.PublishTrajectory(points,markerinfo);

> __Self Check:__ Try publishing a trajectory in the shape of ellipse in Gazebo.

__Previous:__ [Receive-Feedback-from-Car-model-in-MATLAB][previous_tutorial]<div align="right" >__Next:__[Trajectory Optimization Direct Shooting](https://github.com/jhu-asco/gazebo_rosmatlab_bridge/wiki/Tutorial4:-Trajectory-Optimization-Direct-Shooting)</div>
[previous_tutorial]: https://github.com/jhu-asco/gazebo_rosmatlab_bridge/wiki/Tutorial2:-Receive-Feedback-from-Car-model-in-MATLAB