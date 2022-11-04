4. **Why PixRacer?**: Has an SD logger, a WiFi hat and it's small form factor is pretty close in size to the flight controllers used on race quads. Which means you can use race quad frames without having to print out any adapters. The hardware on it is also pretty beefy for an FMU. There are more powerful boards on the market nowadays but I feel those are overkill given that algo development and execution should really be on the companion computer.
5. **Why PX4 Pro Stable Release v1.13.1?**: Easy to acquire, feature rich, low-level accessible controller with an active community. One can test algorithms in ROS+Gazebo and then easily port the code over to ROS+(real life). Sometimes the documentation can be vague/require some deep digging but that's where the active community is really powerful. Lots of nice people willing to help. Why v1.13.1? That's the latest stable release at time of writing.

# Setting Up the PX4
We use firmware **v1.13.1**. This was the latest stable release at time of writing.
1. Install the firmware using QGroundcontrol
2. Run through the setup steps in QGroundcontrol (calibration, failsafe etc.). These fill up the PX4 parameters according to your specific hardware setup. Some of these will need a reboot to appear. The important ones are:
    * [Parameters] MAV_1_CONFIG = TELEM 2
    * [Parameters] MAV_1_MODE = onboard
    * [Parameters] SER_TEL2_BAUD = 921600 8N1
    * [Parameters] EKF2_HGT_MODE = 3 (Vision Position + Vision Yaw Fusion)
    * [Parameters] EKF2_AID_MASK = 24 (Vision
    * [Parameters] BAT_N_CELLS = 4S Battery (our quad runs on 4S)
    * [Safety] Low Battery Failsafe Trigger: Land mode
    * [Safety] RC Loss Failsafe Trigger: Land mode
    * [Safety] Return To Launch Settings: Climb to Altitude of: 2\

The first three enable control via the Upboard. The next two allow MoCap data fusion. The sixth is because our quadcopter uses 4S batteries and the last 3 ensure that should a px4 level failsafe event occurs, the drone won't launch itself into the ceiling.

3. For flight modes, I do the following:
    * Mode Channel = Channel 6 (three way [because there weren't anymore two ways left]): Stabilized -> Stabilized -> Position
    * Emergency Kill Switch Channel = Channel 5 (two way)
    * Offboard switch Channel = Channel 7 (two way)

With 'down' defined to be switch position that is away from the pilot and 'up' to be the switch position towards the pilot. So at startup all switches should be down (stabilized mode, kill switch on and offboard off) These provides a pretty straightforward setup that even inexperienced pilots can use. With the Trajbridge code running (see the tutorials):
1. You disengage the kill switch (up) and arm (throttle/yaw to 0): The motors spin up
2. You set the mode channel to Position mode (up): Nothing happens. But don't wait too long here (you can actually do this and step 3 almost simultaneously).
3. You set the offboard channel switch to on (up): The drone will takeoff and hover at 1.0m.
4. If something bad happens, hit the offboard switch (down). The drone should stop what its doing and land gracefully. This is a soft kill because this assumes the stuff you are running in ROS is not stuck. Usually fine in most cases.
5. If bad stuff is still happening, hit the kill switch (down). This is an absolute kill because it goes directly from the transmitter to the PX4. So EVEN IF bad things are happening in your ROS stuff, this will still work. Thing of it as an e-stop button. The downside of this switch is.. well... the drone will drop like a brick. So save it only for the worst case scenarios.

A general tip for new users: Put the offboard switch and kill switch at opposite ends of the transmitter. Then, once you're in offboard mode, have HAND1 hold the offboard switch and HAND2 hold the kill switch. If you see something bad, HAND1 down (soft kill). If bad things continue to happen, HAND2 down (hard kill). This is because, when you're flying, especially if it's your first time flying a drone, you will be nervous; these things are essentially flying shurikens. You will be stressed. So keep the failsafe procedure simple.