# Compiling the Repo
TrajBridge uses catkin-tools for compiling. After cloning the repo, trying doing `catkin build`. The service messages might not to be pre-compiled (TODO: fix the CMakeLists.txt so this doesn't happen) so for a quick workaround, simply compile with the cpp files commented out (add_executable, target_link_libraries).

***
# Testing the Repo in Simulation
We start by testing the code base in simulation. Essentially, we want to be able to simulate the entire flightroom setup on the user's computer (which in reality is just the GCS in the flightroom). To do this we need to setup PX4 to run as SITL in a Gazebo simulation. Together these will produce a virtual instance of the flight controller and simulated pose and vehicle state data for TrajBridge to interface with.
![Screenshot from 2022-10-18 14-45-37](https://user-images.githubusercontent.com/9346297/196550961-d55ccd57-9daa-4fe7-85ab-0649f13c6648.png)
We then run the companion computer node(s) on the GCS.

## First Time Install
If this is the first time, we'll need to get PX4 (flight controller software) and Gazebo (simulation software) installed. The steps should be a mirror of the ones found [here](https://docs.px4.io/master/en/dev_setup/dev_env_linux_ubuntu.html#rosgazebo) and [here](https://docs.px4.io/v1.12/en/simulation/ros_interface.html):
1. Download the PX4 repo and its submodules:\
`git clone https://github.com/PX4/PX4-Autopilot.git --recursive`
2. Install everything:\
`bash ./PX4-Autopilot/Tools/setup/ubuntu.sh`
3. Restart your computer
4. cd into the PX4 repo and build a px4 copy for Gazebo (without automatically running a simulation instance):\
`DONT_RUN=1 make px4_sitl_default gazebo`
    a. If (4) doesn't successfully execute due to missing packages, install them accordingly. For the most recent instance, I had to do:\
     ```
     pip3 install kconfiglib
     pip3 install --user jsonschema
     pip3 install --user packaging
     pip3 install --user jinja
     ```
5. We're now ready to test out the setup. Prep the terminal to call the simulation:
```
source Tools/simulation/gazebo/setup_gazebo.bash $(pwd) $(pwd)/build/px4_sitl_default
export ROS_PACKAGE_PATH=$ROS_PACKAGE_PATH:$(pwd)
export ROS_PACKAGE_PATH=$ROS_PACKAGE_PATH:$(pwd)/Tools/simulation/gazebo/sitl_gazebo
```
6. Call the simulation:
`roslaunch px4 posix_sitl.launch`\
The Gazebo should pop up with a drone as in the image below
![Screenshot from 2022-10-18 14-26-44](https://user-images.githubusercontent.com/9346297/196548122-2c22093f-4ab8-43b6-b63a-a3e33be0b615.png)
In a separate terminal do `rostopic list`. You should see something like:
```
/clock
/gazebo/link_states
/gazebo/model_states
/gazebo/parameter_descriptions
/gazebo/parameter_updates
/gazebo/performance_metrics
/gazebo/set_link_state
/gazebo/set_model_state
/rosout
/rosout_agg
```
## Running TrajBridge with the simulation
We can now run code to mimic the flightroom setup on the GCS:
1. In the first terminal:
```
source Tools/simulation/gazebo/setup_gazebo.bash $(pwd) $(pwd)/build/px4_sitl_default
export ROS_PACKAGE_PATH=$ROS_PACKAGE_PATH:$(pwd)
export ROS_PACKAGE_PATH=$ROS_PACKAGE_PATH:$(pwd)/Tools/simulation/gazebo/sitl_gazebo
roslaunch px4 posix_sitl.launch
``` 
2. In the second terminal (in the TrajBridge repo) launch the companion computer node(s):\
`roslaunch bridge_px4 sitl.launch`\
    a. If (2) doesn't successfully execute due to missing geographiclib datasets, install them accordingly:\
     `sudo /opt/ros/noetic/lib/mavros/install_geographiclib_datasets.sh`
The drone should take-off into a hover.
![Screenshot from 2022-10-18 18-40-38](https://user-images.githubusercontent.com/9346297/196577172-5b63c6c5-bd80-4217-8a95-7fe9c7e4875c.png)
3. Finally we run through a basic pose trajectory by running:\
`roslaunch bridge_px4 gcs.launch`
The drone should execute a simple straight-line trajectory.
***
