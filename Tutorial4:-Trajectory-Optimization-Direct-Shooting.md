 __Description:__ This Tutorial covers setting up a trajectory optimization for a double pendulum and finding the optimal trajectory using Gauss Newton Direct Shooting method.

__Prerequisites:__ [Receive Feedback from Car model][previous_tutorial]

__keywords:__ Gazebo, MATLAB, GN Shooting, Optimization

<!---
Add a table of contents here
-->

### Loading model in Gazebo
We use a different model "double pendulum" to setup the optimization. Create a world file called tutorial.world with the following content:

    <?xml version="1.0"?>
    <sdf version="1.4">
      <world name="default">
        <!-- Ground Plane -->
        <include>
          <uri>model://ground_plane</uri>
        </include>
        <!-- Load  double pendulum model -->
        <include>
          <uri>model://double_pendulum_with_base</uri>
        </include>
        <!-- Load the world Plugin -->
        <plugin name="gazebo_rosmatlab_bridge" filename="libgazebo_rosmatlab_bridge.so">
          <joints>upper_joint;lower_joint</joints>
        </plugin>
      </world>
    </sdf>
The pendulum has two joints "upper_joint", "lower_joint". We are interested in controlling these joints to move the pendulum from one configuration to another.

### Preparation for Optimization
For running trajectory optimization, we need three things:
- Trajectory generation function for a given initial state and controls
- Cost function to get the cost of a generated trajectory
- Optimization algorithm to produce new improved controls that minimize the cost function (__lsqnonlin__)

The trajectory generation function is shown here:
     
    function xs = sys_traj(x0, us, S)
    N = size(us, 2);
    S.sim.Reset;
    pause(0.01);
    S.sim.SetModelState('double_pendulum_with_base',[],[x0(1:2)';x0(3:4)']);%Set the model to the initial state
    [~, JointData] = S.sim.StepTrajectory(S.ts, us);%Run simulation for gazebo simulation for specified ts and collect joint data along the way
    xs([1,3],1:(N+1)) = JointData(:,1:2:(2*(N+1)));
    xs([2,4],1:(N+1)) = JointData(:,2:2:(2*(N+1)));
    %Map the angles to -pi to pi
    A = rem(xs(1:2,:),2*pi);
    A(A>pi) = A(A>pi)-2*pi;
    A(A<-pi) = A(A<-pi)+2*pi;
    xs(1:2,:)= A;
   
The state of the system is given by the joint angles and joint velocities of the double pendulum. The above function sets the model to the given initial joint states, applies given controls us to the system and collects the states along the trajectory.

The cost function for GN shooting is a quadratic cost and the optimization expects a residual function as explained [here](http://www.mathworks.com/help/optim/ug/lsqnonlin.html)

    function y = arm_cost(us, S)
    % This evaluates the arm costs in least-squares form,
    % i.e. the residuals at each time-step

    xs = sys_traj(S.x0, us, S);%Generate the system trajectory at given controls

    N=size(us,2);

    y=[];%y is the residual of the cost function
    for k=1:N
      y = [y; S.Rs*us(:,k)];
    end

    for k=2:N
      y = [y; S.Qs*xs(:,k)];
    end
    y = [y; S.Qfs*(xs(:,N+1)-S.xf)];
    disp('Cost: ');
    disp(0.5*y'*y);

We set a cost on the control effort for the joints; joint velocities along the trajectory and final state of the arm using a cost function shown here: 
![Lqr_Cost](http://flyingmanipulators.lcsr.jhu.edu/wp-content/uploads/2015/11/lqr_cost.png)

### Setting up GN Shooting Method in MATLAB 
We have all the necessary ingredients to call the __lsqnonlin__ function in MATLAB. The code needed to call the lsqnonlin function is as follows:

    %%%Setup the Optimization Problem
    options = optimset('FinDiffRelStep',0.001, 'TolX',1e-2,'TolFun',1e-4);
    us = lsqnonlin(@(us)arm_cost(us, S), us, lb, ub,options);
    % Display final control and state information
    disp('us');
    disp(us);

The complete code for running this tutorial is provided in [arm_shooting.m](https://github.com/jhu-asco/gazebo_rosmatlab_bridge/blob/master/matlab_scripts/arm_shooting.m) which should be run with matching gazebo world [file](https://github.com/jhu-asco/gazebo_rosmatlab_bridge/blob/master/worlds/scene1.world)

__Previous__: [Visualizing Trajectories in Gazebo](https://github.com/jhu-asco/gazebo_rosmatlab_bridge/wiki/Tutorial3:-Visualing-Trajectories-in-GAZEBO)

[previous_tutorial]: https://github.com/jhu-asco/gazebo_rosmatlab_bridge/wiki/Tutorial2:-Receive-Feedback-from-Car-model-in-MATLAB
