## Current Steps
We first setup TrajBridge in SITL to familiarize ourselves with what it does within simulated environment. The steps are almost identical to the actual flight setup.

To run the SITL we start by setting up the PX4-Autopilot and Gazebo code:
```
# Install the uXRCE-DDS (PX4-ROS 2/DDS Bridge)
sudo snap install micro-xrce-dds-agent --edge

# Go to your workspace folder
cd ~/<workspace>/

# Clone our version locked copy of the PX4-Autopilot workspace:
git clone https://github.com/StanfordMSL/PX4-Autopilot.git

# Install the PX4-Autopilot submodules
cd PX4-Autopilot
git submodule update --init --recursive

# Check out the SFTI branch
git checkout feature/sfti

# Turn off lockstep on the Iris model
gedit <PX4-Autopilot folder>/Tools/simulation/gazebo-classic/sitl_gazebo-classic/models/iris/iris.sdf.jinja
Search and set <enable_lockstep>0</enable_lockstep> (default is: <enable_lockstep>1</enable_lockstep>)
```
Then we set up Trajbridge:
```
# Go to your workspace folder
cd ~/<workspace>/

# Clone TrajBridge:
git clone https://github.com/StanfordMSL/TrajBridge.git

# Create a activate a conda environment (preferably in Python 3.8). We call ours tb-env
conda create -n tb-env python=3.8
conda activate tb-env

# Install the package that your controller resides in using pip. Using SplineController as an example:
cd ~/<workspace>/TrajBridge
pip install -e SplineController/
```
And you're all set! To run an example:
```
# In terminal (1) launch the uXRCE agent, pointing locally
micro-xrce-dds-agent udp4 -p 8888

# In terminal (2) launch the quadcopter in Gazebo:
make px4_sitl gazebo-classic

# In terminal (3) launch the trajbridge node:
ros2 launch px4_comm trajbridge.launch.py

# Make sure terminal (4) is in the tb-env. When the trajbridge state machine shows ready do:
ros2 launch px4_comm spline2position.launch.py
```
After executing the terminal (3) command, the drone will arm, takeoff and fly to a starting position. Once there, it is ready to receive setpoint commands, which we send it through the terminal (4) command.

Some notes on options:
1. You can try out the velocity controller by running `ros2 launch px4_comm spline2velocity.launch.py`.
2. You can change the trajectory you want to fly by going into either `spline2position.launch.py` or `spline2velocity.launch.py` and changing the trajectory parameter. You can also tweak/create new trajectories by editing the .json files in SplineController/trajectories. The flat outputs are, as their name implies, the flat outputs of the quadcopter [x,y,z,yaw] and their derivatives. Note that the yaw second and third derivative are free parameters (null values)
3. You can tweak the `trajbridge.launch.py` to do the following:
   1. `auto_start`: Setting this to True automates the drone arming and taking off. You can set this to False to do so manually (useful in hardware)
   2. `auto_land`: Setting this to True will cause the drone to land once it's done with the trajectory. Setting it to False will lock it at its current position while setting the yaw to the ready waypoint value (setting the position to ready waypoint might be dangerous). You can cause it to land by closing the trajbridge node or via RC.
   3. `wp_ready`: The ready waypoint [x,y,z,yaw] that the drone will start its trajectory from.
