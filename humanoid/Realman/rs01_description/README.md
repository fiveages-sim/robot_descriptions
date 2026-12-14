# Realman RS-01 Description

This package contains the description files for Realman RS-01: a differential-drive chassis, 5-DoF articulated torso, 2-DoF head, and dual Realman RM75 arms. Default end effectors are Changingtek AG2F120S grippers (`type:=ag2f120s`), composed via `robot_common_launch` EEF templates (`eg2_4c2` or `type:=none` for bare flanges).

WBC uses `config/ocs2/mobile_base_tcp.info` (`manipulatorModelType 1`, 21 DOF, Pinocchio order `body_joint1..5 | head_joint1..2 | left×7 | right×7`) with a virtual differential base (`vx`, `omega`) on `base_footprint`. Default mode is body vertical on a mobile base with head gaze (`HM_DUAL_RELATIVE_MOBILE_BASE`, `HEAD_GAZE` on `head_camera_link`). Chassis wheels and casters stay fixed (`chassis_joints_movable:=false`); split-body uses `config/ocs2/task.info` (`topology:=dual`, 14 DOF arms on `arm_base`) with `body_joint_controller` and `head_joint_controller`.

![Realman RS01](../../.images/realman_rs01.png)

## 1. Build

```bash
cd ~/ros2_ws
colcon build --packages-up-to rs01_description --symlink-install
```

## 2. Visualize

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch manipulator.launch.py robot:=rs01
```

| Argument | Description |
|----------|-------------|
| `type:=ag2f120s` | Changingtek AG2F120S grippers on both arms (**default**, also accepts `AG2F120S`) |
| `type:=eg2_4c2` | Inspire EG2-4C2 grippers on both arms (also accepts `eg2-4c2`) |
| `type:=none` | Bare flanges (`left_eef` / `right_eef`) without grippers |
| `left_type:=` / `right_type:=` | Mixed end effectors per side (omit `type:=`), e.g. `left_type:=ag2f120s right_type:=eg2_4c2` |
| `topology:=dual` | Arms-only tree rooted at `arm_base` (used by split-body arm MPC) |
| `collider:=simple` / `convex` | Simple collision (default) or convex gripper meshes |
| `chassis_joints_movable:=true` | Unlock chassis drive wheel and caster joints |

### Component

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch component.launch.py robot:=rs01 type:=chassis
```

| `type` | Description |
|--------|-------------|
| `chassis` | Differential-drive chassis (base + 2 drive wheels + 4 casters) |
| `body` | 5-DoF torso + 2-DoF head (no chassis, no arms) |
| `left` / `right` | Single RM75 arm |

## 3. Control

* Split-body

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch ocs2_arm_controller split_body.launch.py robot:=rs01
```

* Full-body WBC

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch ocs2_arm_controller full_body.launch.py robot:=rs01
```

* Full-body WBC + Isaac

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch ocs2_arm_controller full_body.launch.py robot:=rs01 hardware:=isaac
```

* Official OCS2 mobile manipulator

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch manipulator_ocs2.launch.py robot_name:=rs01
```

End-effector arguments from the visualize table apply to these launches as well (add `enable_gripper:=false` to omit tool controllers, or `hardware:=gz` for Gazebo).

## 4. Isaac Navigation

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch navigation_isaac_gt.launch.py robot:=rs01
```
