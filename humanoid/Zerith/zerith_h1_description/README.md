# Zerith H1 Description

This package contains the description files for Zerith H1: a wheeled dual-arm platform
with differential-drive chassis, prismatic lift + pitch/yaw body, yaw/pitch head and
dual 7-DoF arms. Upstream models: [Zerith_Model](https://github.com/inFpZero/Zerith_Model).
End effectors are built into the arm xacro; default EEF is the built-in parallel
gripper (`type:=gripper`).

<details>
<summary>Topology, EEF &amp; WBC</summary>

- **Topology**: differential-drive chassis (drive wheels locked by default) + body
  (prismatic lift, pitch, yaw) + head (yaw/pitch) + dual 7-DoF arms.
- **EEF**: built-in parallel gripper (**default**, empty `type` also falls back to
  `gripper`); `type:=none` for bare wrists; `type:=revo1` / `type:=revo2` for BrainCo
  hands; per-side `left_type` / `right_type`; wrist D405 camera via `xacro_camera:=d405`
  (default on gripper) or `none`.
- **WBC**: `config/ocs2/mobile_base_tcp.info` (`manipulatorModelType 1`, 19 DOF;
  Pinocchio order `body×3 | head×2 | left×7 | right×7`) with a virtual SE(2) base on
  `base_footprint`; default mode `HM_DUAL_RELATIVE_MOBILE_BASE`, head `HEAD_GAZE`.
- **Split-body**: `config/ocs2/task.info` (14 DOF arms) + body/head controllers;
  fixed-base fallback `config/ocs2/fixed_base_tcp.info`
  (`HM_DUAL_CUSTOM_LOCK_FIXED_BASE`).

</details>

![Zerith H1](../../.images/zerith_h1.png)

## 1. Build

```bash
cd ~/ros2_ws
colcon build --packages-up-to zerith_h1_description --symlink-install
```

## 2. Visualize

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch visualize.launch.py robot:=zerith_h1
```

| Argument | Description |
|----------|-------------|
| `type:=gripper` | Built-in parallel gripper + D405 wrist camera (**default**) |
| `type:=none` | Bare wrist / flange only |
| `type:=revo1` | BrainCo Revo1 hand |
| `type:=revo2` | BrainCo Revo2 hand |
| `left_type:=…` / `right_type:=…` | Per-side EEF override (same keys as `type`) |
| `xacro_camera:=d405` / `xacro_camera:=none` | Wrist camera on/off |

### Component

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch component.launch.py robot:=zerith_h1 type:=base
```

| `type` | Description |
|--------|-------------|
| `base` | Chassis + body/head + dual arms (**default**) |
| `chassis` | Chassis with movable wheels/casters |
| `body` | Body/head only |
| `arms` | Dual arms only |
| `left_arm` / `right_arm` | Single arm |

## 3. Control

* Split-body

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch ocs2_arm_controller split_body.launch.py robot:=zerith_h1
```

* Full-body WBC

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch ocs2_arm_controller full_body.launch.py robot:=zerith_h1
```

* Full-body WBC + Isaac

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch ocs2_arm_controller full_body.launch.py robot:=zerith_h1 hardware:=isaac
```
