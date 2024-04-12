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

# Check out the trajbridge branch
git checkout feature/trajbridge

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

# Build the package
cd ~/<workspace>/Trajbridge/Trajbridge
colcon build

# Create and activate a conda environment for your package. We call ours sc-env after the SimpleController
conda create -n sc-env python=3.10
conda activate sc-env

# Update gcc or else your conda environment won't be able to locate the ros2
conda install -c conda-forge gcc=12.1.0

# Install the package that your controller resides in using pip. Using SimpleController as an example:
cd ~/<workspace>/TrajBridge/SimpleController
pip install -e .
```
And you're all set! To run an example:
```
# In terminal (1) launch the uXRCE agent, pointing locally
micro-xrce-dds-agent udp4 -p 8888

# In terminal (2) launch the quadcopter in Gazebo:
cd ~/<workspace>/PX4-Autopilot
PX4_UXRCE_DDS_NS=drone5 make px4_sitl gazebo-classic

# In terminal (3) launch the trajbridge node:
cd ~/<workspace>/TrajBridge/Trajbridge
source install/setup.bash
ros2 launch px4_comm trajbridge.launch.py

# Make sure terminal (4) is in the sc-env. When the trajbridge state machine shows ready do:
conda activate sc-env
cd ~/<workspace>/TrajBridge/Trajbridge
source install/setup.bash
cd ~/<workspace>/TrajBridge/SplineController/scripts
python spline2position_node.py --traj search
```
After executing the terminal (3) command, the drone will arm, takeoff and fly to a starting position. Once there, it is ready to receive setpoint commands, which we send it through the terminal (4) command.

Some notes on options:
1. You can change the trajectory you want to fly changing between the file names (with the '.json') in the SplineController/trajectories folder. You can also tweak/create new trajectories by editing the .json files. The flat outputs are, as their name implies, the flat outputs of the quadcopter [x,y,z,yaw] and their derivatives. Do not over-constrain your keyframes (intermediate frames should have the higher derivatives set to null)
2. You can tweak the `trajbridge.launch.py` to do the following:
   1. `auto_start`: Setting this to True automates the drone arming and taking off. You can set this to False to do so manually (useful in hardware)
   2. `auto_land`: Setting this to True will cause the drone to land once it's done with the trajectory. Setting it to False will lock it at its current position while setting the yaw to the ready waypoint value (setting the position to ready waypoint might be dangerous). You can cause it to land by closing the trajbridge node or via RC.
   3. `wp_ready`: The ready waypoint [x,y,z,yaw] that the drone will start its trajectory from.
3. When making the px4 firmware you might need to install a few packages that might not be on your system by default:
   1. `pip3 install kconfiglib`
   2. `pip3 install --user jinja2 jsonschema`
4. Faced some issues in setting things up for Ubuntu 22.04. Seems like first doing the instructions in: https://docs.px4.io/main/en/dev_setup/dev_env_linux_ubuntu.html and then going through with the rest helps.
5. You might also have to install gazebo-classic (default for Ubuntu 22.04 is Gazebo Ignition):
   1. `sudo apt remove gz-garden`
   2. `sudo apt install aptitude`
   3. `sudo aptitude install gazebo libgazebo11 libgazebo-dev`
6. If you can't make in PX4-Autopilot folder due to permission issues (and when you try with sudo, it says something like can't find kconfiglib), you need to change permissions for the PX4-Autopilot folder. Do `sudo chown -R <username> PX4-Autopilot/`
7. Sometime the lockstep in simulation misbehaves so you'll need to turn it off in the model config file:
   1. gedit <PX4-Autopilot folder>/Tools/simulation/gazebo-classic/sitl_gazebo-classic/models/iris/iris.sdf.jinja
   2. Search and set <enable_lockstep>0</enable_lockstep> (default is: <enable_lockstep>1</enable_lockstep>)