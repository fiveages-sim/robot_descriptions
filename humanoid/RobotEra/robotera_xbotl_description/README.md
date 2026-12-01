# RobotEra Xbot-L Description

This package contains the description files for RobotEra Xbot-L humanoid. The origin models could be found at [humanoid_gym](https://github.com/roboterax/humanoid-gym). End effectors use local `xacro/eefs.xacro` (XHand1, no flange) mounting onto `left_tcp` / `right_tcp`. Default EEF is XHand1 (`type:=xhand1`).

Default topology is upper body + waist (`variant:=upper`); use `variant:=full` for legs. WBC uses `config/ocs2/fixed_base_tcp.info` (18 DOF, Pinocchio order waist×2 | left×7 | right×7 | neck×2) with free body + head gaze.

![Xbot-L](../.images/robotera_xbotl.png)

## 1. Build

```bash
cd ~/ros2_ws
colcon build --packages-up-to robotera_xbotl_description --symlink-install
```

## 2. Visualize

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch visualize.launch.py robot:=robotera_xbotl
```

| Argument | Description |
|----------|-------------|
| `variant:=upper` | Upper body + waist (default) |
| `variant:=full` | Full body with legs |
| `collider:=simple` / `convex` | Simplified collision / visual meshes |

### Component

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch component.launch.py robot:=robotera_xbotl type:=upper
```

| `type` | Description |
|--------|-------------|
| `upper` | Upper body + waist |
| `left` / `right` | Single arm (with hand) |
| `left_hand` / `right_hand` | Single hand |
| `left_leg` / `right_leg` | Single leg |

## 3. Control

* Split-body

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch ocs2_arm_controller split_body.launch.py robot:=robotera_xbotl
```

* Upper-body WBC

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch ocs2_arm_controller full_body.launch.py robot:=robotera_xbotl
```

* Upper-body WBC + Isaac

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch ocs2_arm_controller full_body.launch.py robot:=robotera_xbotl hardware:=isaac
```
