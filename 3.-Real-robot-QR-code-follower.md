# Introduction

<a href="https://github.com/USanz/follow_beacon/blob/zenoh_nodes/doc/node_data_flow_scheme_3.png">
<img src="https://github.com/USanz/follow_beacon/blob/zenoh_nodes/doc/node_data_flow_scheme_3.png" align="right" width="600"
     alt="Quicksort code in Carbon. Follow the link to read more.">
</a>

All the nodes in this section were tested using ROS2 Foxy Fitzroy distro and a turtlebot3 burger model. It's recommended to see a [previous page](https://github.com/USanz/follow_beacon/wiki/Simulation-color-follower) to make it work in the simuation and the color follower nodes first.

The image on the right is a scheme of the nodes and the communications between them using ROS2 topics (DDS by default).

# Getting started

First of all you will first have to clone this repository in your ROS2 workspace src folder, change your branch to the tag v1.0_qr_code_follower and build it:
```
cd <your_workspace_path>/src
git clone https://github.com/USanz/follow_beacon.git
git checkout v1.0_qr_code_follower
cd <your_workspace_path>
colcon build --symlink-install --packages-select follow_beacon
source <your_workspace_path>/install/setup.bash
```
> Note: It's strongly recommended to see the [previous page](https://github.com/USanz/follow_beacon/wiki/Real-robot-color-follower) before trying to run these nodes.

In this case we are using a turtlebot3 burger model with a camera plugged in. We'll need to do the same for the robot but in this case you will have to change the branch to cam_img_pub_v0.2:

```
cd <your_workspace_path>/src
git clone https://github.com/USanz/follow_beacon.git
git checkout cam_img_pub_v0.2
cd <your_workspace_path>
colcon build --symlink-install --packages-select follow_beacon
source <your_workspace_path>/install/setup.bash
```

***

Once these steps have been done you can run the nodes one by one using the following commands:

 * In the robot (you can and should open a ssh session to run the commands):

    1. Run the bringup:

    ```
    ros2 launch turtlebot3_bringup robot.launch.py
    ```

    2. Run the image publisher:

    ```
    ros2 run follow_beacon camera_image_pub --ros-args --params-file <your_workspace_path>/src/follow_beacon/config/params.yaml
    ```
    > Note: you won't have to run this node if your turtlebot3 model already has a camera as the waffle model.

 * In the computer:

   1. Run the QR code detector node:
   ```
   ros2 run follow_beacon qr_code_detector --ros-args --params-file /home/usanz/zs_t3/t3_ws/src/follow_beacon/config/params.yaml
   ```
   > Note 1: remember to adjust the parameters in the [config/params.yaml](https://github.com/USanz/follow_beacon/blob/v1.0_qr_code_follower/config/params.yaml) before and change its values. It's recommended to set the parameter "only_rotation_mode" to True to make the tests, in order not to move the robot, then it will only rotate so it can keep looking the QR code.

   > Note 2: you can also set the "display_gui" parameter in the [config/params.yaml](https://github.com/USanz/follow_beacon/blob/v1.0_qr_code_follower/config/params.yaml) file to True and run only this node to test the detector until you get the right values, then you can save them in the [config/params.yaml](https://github.com/USanz/follow_beacon/blob/v1.0_qr_code_follower/config/params.yaml) file and set the "display_gui" parameter to False again. You will have to stop the node and run it again order to apply the changes.

   2. Run the velocity publisher:
   ```
   ros2 run follow_beacon sink_motors --ros-args --params-file <your_workspace_path>/src/follow_beacon/config/params.yaml
   ```




