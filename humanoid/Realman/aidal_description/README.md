# Realman AIDAL Description

This package contains the description files for Realman AIDAL (**AI Dual Arm Lift**):
a Woosh differential-drive AGV, a prismatic lift platform, dual Realman RM75 arms and a
2-DoF head.

<details>
<summary>Topology, EEF &amp; WBC</summary>

- **Topology**: full wheeled platform — Woosh AGV + lift platform + head + dual RM75
  (no leg joints). `base_link` is the CAD frame; `base_footprint` is the ROS frame
  (`base_link` sits +90° yaw / +0.238 m above it).
- **EEF**: Inspire **EG2-4C2** on both wrists, **default** (`type:=eg2_4c2`).
  `type:=empty` leaves the bare flange. The Isaac asset keeps the gripper selected inside
  the arm payload (`RM75_Left.Right.EE = EG2_4C2`), so the in-process CM receives
  `type=eg2_4c2` and loads `config/ros2_control/eg2_4c2.yaml`.
- **WBC**: `config/ocs2/mobile_base_tcp.info` (`manipulatorModelType 1`, 17 DOF;
  Pinocchio order `lift_joint | head_joint1 | head_joint2 | left×7 | right×7`) with a
  virtual differential base; default mode `HM_DUAL_RELATIVE_MOBILE_BASE`.
- **Split-body**: `config/ocs2/fixed_base.info` (lift + dual arms, 15 DOF).
- **Chassis**: `left_wheel_joint` / `right_wheel_joint` differential graph,
  `wheelDistance 0.366` / `wheelRadius 0.085`. `world→odom` is latched at Play and
  `odom→base_footprint` is the relative displacement from Play.

</details>

## 1. Build

```bash
cd ~/ros2_ws
colcon build --packages-up-to aidal_description --symlink-install
source ~/ros2_ws/install/setup.bash
```

## 2. Visualize

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch manipulator.launch.py robot:=aidal
```

![Realman AIDAL](../../.images/realman_aidal.png)

| Argument | Description |
|----------|-------------|
| `type:=eg2_4c2` | Inspire EG2-4C2 on both wrists (**default**) |
| `type:=empty` | Bare flange, no gripper |
| `type:=eg2-4c2` | Accepted spelling; the xacro normalizes `-` / `_` / upper case |

### Component

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch component.launch.py robot:=aidal type:=woosh_agv
```

| `type` | Description |
|--------|-------------|
| `woosh_agv` | Woosh differential AGV chassis (base + 2 drive wheels + 4 casters) |
| `body` | Lift platform + head + arm mounts (no chassis, no arms) |

## 3. Control

* Split-body

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch ocs2_arm_controller split_body.launch.py robot:=aidal
```

* Full-body WBC

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch ocs2_arm_controller full_body.launch.py robot:=aidal
```

* Full-body WBC + Isaac

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch ocs2_arm_controller full_body.launch.py robot:=aidal hardware:=isaac
```

## 4. Navigation (Isaac Sim ground-truth odom)

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch navigation_isaac_gt.launch.py robot:=aidal
```
