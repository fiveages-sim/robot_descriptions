# RobotEra STAR1 Description

This package contains the description files for RobotEra STAR1 humanoid (upstream internal code L3). Both wrists reuse the shared [`xhand1_description`](../../../common/dexhands/xhand1_description) (XHand1).

Default topology is upper body + waist (`variant:=upper`); use `variant:=full` for legs. Default EEF is XHand1 (`type:=xhand1`). WBC uses `config/ocs2/fixed_base_tcp.info` (waist×3 + dual 7-DoF arms + neck×2 = 19 DOF) with free body + head gaze.

![STAR1](../.images/robotera_star1.png)

## 1. Build

```bash
cd ~/ros2_ws
colcon build --packages-up-to robotera_star1_description --symlink-install
```

## 2. Visualize

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch visualize.launch.py robot:=robotera_star1
```

| Argument | Description |
|----------|-------------|
| `variant:=upper` | Upper body + waist (default) |
| `variant:=full` | Full body with legs |
| `collider:=simple` / `convex` | Simplified collision / visual meshes |

### Component

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch component.launch.py robot:=robotera_star1 type:=upper
```

| `type` | Description |
|--------|-------------|
| `upper` | Upper body + waist |
| `left` / `right` | Single arm (with hand) |
| `left_leg` / `right_leg` | Single leg |
| `lower` | Pelvis stub + both legs (Assembler) |

## 3. Control

* Split-body

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch ocs2_arm_controller split_body.launch.py robot:=robotera_star1
```

* Full-body WBC

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch ocs2_arm_controller full_body.launch.py robot:=robotera_star1
```

* Full-body + Isaac

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch ocs2_arm_controller full_body.launch.py robot:=robotera_star1 hardware:=isaac
```
