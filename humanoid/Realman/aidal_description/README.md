# Realman AIDAL Description

This package contains the description files for Realman AIDAL (**AI Dual Arm Lift**): a Woosh differential-drive AGV chassis, prismatic lift platform, 2-DoF head, and dual Realman RM75 arms. Default end effectors are Inspire EG2-4C2 grippers (`type:=eg2_4c2`), composed via `robot_common_launch` EEF templates (`type:=none` for bare flanges).

WBC uses `config/ocs2/mobile_base_tcp.info` (`manipulatorModelType 1`, 17 DOF, Pinocchio order `lift_joint | head_joint1..2 | left×7 | right×7`) with a virtual differential base (`vx`, `omega`) on `base_footprint`. Default mode is body vertical on a mobile base with head gaze (`HM_DUAL_RELATIVE_MOBILE_BASE`, `HEAD_GAZE` on `camera_link`). Chassis wheels and casters stay fixed (`chassis_joints_movable:=false`); split-body uses `config/ocs2/fixed_base.info` (`lift_joint | left×7 | right×7`, 15 DOF).

![Realman AIDAL](../../.images/realman_aidal.png)

## 1. Build

```bash
cd ~/ros2_ws
colcon build --packages-up-to aidal_description --symlink-install
```

## 2. Visualize

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch manipulator.launch.py robot:=aidal
```

| Argument | Description |
|----------|-------------|
| `type:=eg2_4c2` | Inspire EG2-4C2 grippers on both arms (**default**, also accepts `eg2-4c2` / `EG2-4C2`) |
| `type:=none` | Bare flanges (`left_eef` / `right_eef`) without grippers |
| `left_type:=` / `right_type:=` | Mixed end effectors per side (omit `type:=`), e.g. `left_type:=eg2_4c2 right_type:=none` |
| `chassis_joints_movable:=true` | Unlock chassis drive wheel and caster joints |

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

* Official OCS2 mobile manipulator

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch manipulator_ocs2.launch.py robot_name:=aidal
```

End-effector arguments from the visualize table apply to these launches as well (add `enable_gripper:=false` to omit tool controllers, or `hardware:=gz` for Gazebo).

## 4. Isaac Navigation

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch navigation_isaac_gt.launch.py robot:=aidal
```
