# HY7 Description

This package contains the description files for the HY7 single and dual-arm manipulator.
The mechanical model is based on the manufacturer-provided HY7 URDF.

## 1. Build

```bash
cd ~open-deploy-ws
source /opt/ros/jazzy/setup.bash
colcon build --packages-up-to hy7_description --symlink-install
source install/setup.bash
```

## 2. Visualize the robot

Use the shared visualization entry point after sourcing the workspace.

### 2.1 Full Robot

```bash
ros2 launch robot_common_launch manipulator.launch.py robot:=hy7
```
![HY7 dual-arm manipulator](../../.images/hy7.png)

The default configuration is dual-arm (`type:=dual`), with a stand and bare end flanges.
No gripper is included. Use `type:=left` / `type:=right` to select a single arm.

### 2.2 Components

- Left arm

```bash
ros2 launch robot_common_launch manipulator.launch.py robot:=hy7 type:=left
```

- Right arm

```bash
ros2 launch robot_common_launch manipulator.launch.py robot:=hy7 type:=right
```

## 3. OCS2 Demo

Close the visualization instance before starting control.

### 3.1 Official OCS2 Mobile Manipulator Demo

- Dual-arm

```bash
ros2 launch robot_common_launch manipulator_ocs2.launch.py robot_name:=hy7
```

- Single arm left (use `type:=right` for the right arm)

```bash
ros2 launch robot_common_launch manipulator_ocs2.launch.py robot_name:=hy7 type:=left task_file:=single
```

### 3.2 OCS2 Arm Controller Demo

- Mock Components

```bash
ros2 launch ocs2_arm_controller demo.launch.py robot:=hy7 hardware:=mock_components enable_gripper:=false
```


For a single arm, use `type:=left variant:=single` (or `type:=right`):

```bash
ros2 launch ocs2_arm_controller demo.launch.py robot:=hy7 type:=left variant:=single hardware:=mock_components enable_gripper:=false
```

- Isaac Sim

```bash
ros2 launch ocs2_arm_controller demo.launch.py robot:=hy7 hardware:=isaac enable_gripper:=false
```

- Real Hardware

Not integrated yet. The current HY7 control description does not support `hardware:=real`.
