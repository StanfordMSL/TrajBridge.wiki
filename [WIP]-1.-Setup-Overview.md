
# **Hardware**
## Flightroom Hardware
![Screenshot from 2022-10-18 12-00-15](https://user-images.githubusercontent.com/9346297/196520318-2f1ea481-57ef-45b3-89f3-b8025e3c79af.png)
![Screenshot from 2022-10-18 12-00-28](https://user-images.githubusercontent.com/9346297/196520319-6be76ee3-22dd-4ca7-aec4-026dd2e644bf.png)

## Drone Hardware
![Screenshot from 2022-10-18 12-01-37](https://user-images.githubusercontent.com/9346297/196520542-44b2e77c-181c-4c18-b2d9-4cd52704ec30.png)
TODO: transfer over full build details

# **Software**
## Flightroom ROS Nodes
![Screenshot from 2022-10-18 15-28-52](https://user-images.githubusercontent.com/9346297/196557157-6aea706d-f41f-463e-9eb6-55b198826d7c.png)
## Setpoint Publisher State Machine
![Screenshot from 2022-10-18 12-33-56](https://user-images.githubusercontent.com/9346297/196526893-c3bb661b-4716-463d-99a1-7a201fd6bc73.png)

The PX4 is the low-level controller and at this level, there is little room and few tools for implementing novel robotics research. But you can expose it to a more high-level controller that can do those things. 

It's extremely useful to have a ground truth reference, both as an incremental development step (where the state estimation problem is solved) and as a safety net (to catch the drone if it does something wrong). \