# Testing the Repo in Simulation
We start by testing the code base in simulation. To do this we need to setup PX4 to run as SITL in a Gazebo simulation.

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
5. Setup the terminal to call the ROS linked Gazebo simulation of the PX4 SITL:
```
source Tools/simulation/gazebo/setup_gazebo.bash $(pwd) $(pwd)/build/px4_sitl_default
export ROS_PACKAGE_PATH=$ROS_PACKAGE_PATH:$(pwd)
export ROS_PACKAGE_PATH=$ROS_PACKAGE_PATH:$(pwd)/Tools/simulation/gazebo/sitl_gazebo
```
6. Call the simulation to test:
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
## Running the Simulation
We can now run the
***
