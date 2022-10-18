Welcome to the TrajBridge wiki! The goal of this code base is to provide a bridge between ROS(1) and PX4 with easy and robust access to low-level control for multiple robots.

# Key Objectives
* Takes in a desired state (pos,vel,att,br) at 10Hz from a GCS and outputs a low-level input command at 200Hz. Low-level inputs being:
    * Normalized Thrust + Body Rate
    * Normalized Thrust + Torques 
* Able to safely abort/land robots when algorithm fails or communication is compromised.
