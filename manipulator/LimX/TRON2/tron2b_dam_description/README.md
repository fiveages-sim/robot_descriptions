# LimX Dynamics TRON2B_DAM Description

逐际动力 TRON2B_DAM 移动双臂描述包。升降机构安装在 AgileX Ranger Air 底盘上，躯干、头部、双臂和夹爪复用 `tron2b_dach_description`。整机由 `xacro/robot.xacro` 组装，目前提供模型预览和 Isaac Sim 导入。

## Build

在已加载 ROS 2 Jazzy 的 Open 工作空间中构建。以下以 `~/open-deploy-ws` 为例。

```bash
cd ~/open-deploy-ws
colcon build --packages-select sensor_models tron2b_dach_description tron2b_dam_description --symlink-install
source install/setup.bash
```

## Visualize

```bash
ros2 launch robot_common_launch manipulator.launch.py robot:=tron2b_dam
```

在 RViz 将 Fixed Frame 设为 `chassis_Link`，以底盘为基准观察升降。躯干坐标系为 `base_link`，`lift_Joint` 从低位 0 向上运动至 0.611 m。和以上身为根的官方 URDF 相比，升降读数满足 `q_dam = 0.611 - q_upstream`。

默认预览固定转向和车轮。需要检查转向与滚动时，传入 `xacro_enable_wheel_joints:=true`。

### Isaac Sim

以下命令展开导入用 URDF。`isaac:=true` 默认启用底盘关节，并隐藏 DACH 上身的相机显示网格。

```bash
xacro "$(ros2 pkg prefix --share tron2b_dam_description)/xacro/robot.xacro" isaac:=true > /tmp/tron2b_dam.urdf
```

## Model and Configuration

| 文件 | 用途 |
| --- | --- |
| [`xacro/robot.xacro`](xacro/robot.xacro) | 整机组装及 DACH 上身复用 |
| [`xacro/components/lift.xacro`](xacro/components/lift.xacro) | 升降支架、平台和上身安装接口 |
| [`xacro/components/ranger_air.xacro`](xacro/components/ranger_air.xacro) | Ranger Air 底盘、四角轮组和底盘传感器安装 |
| [`xacro/components/ranger_air/wheel_module.xacro`](xacro/components/ranger_air/wheel_module.xacro) | 共用转向和车轮宏 |
| [`meshes/base/`](meshes/base/) | 升降支架和平台，各自用同一份 GLB 做显示和碰撞 |
| [`meshes/ranger_air/`](meshes/ranger_air/) | 底盘外壳、转向件和车轮 GLB |

转向件和车轮各共用一份网格。右侧显示网格绕 Z 轴旋转 180°，左前转向显示网格有亚毫米平移补偿。四角关节按各自的安装位姿和惯量装配。底盘前后雷达和底盘相机通过 `sensor_models` 分别引用 SLAMTEC RPLIDAR C1 和 Orbbec `Dabai_Agilex`。

## 来源与验证

DAM 模型取自逐际动力 [TRON2 官方描述仓库 `72450f9`](https://github.com/limxdynamics/tron2-robot-description/tree/72450f9/tron2b/DAM_TRON2B)。LimX 的 Apache-2.0 授权见 [LICENSE](LICENSE)，Ranger Air 网格的来源和 BSD-3-Clause 条款见下文。

五份本包网格由上游 STL 转为 Z-up GLB，保留可编辑子部件和内嵌材质。底盘参考 [松灵 Ranger Air 产品图](https://www.agilex.ai/product/69251cf057cc0dee5a4d1e40)，升降件沿用 DACH 的深灰、黑色和银色配色。共享 C1 网格来自 [INESC TEC 托管的 STEP](https://oss.inesctec.pt/inesctec_mrdt_hangfa_discovery_q2/content/sensors/lidar2d/slamtec_rplidar_c1/)。共享传感器网格的显示位姿在底盘 Xacro 中对齐。

默认和 Isaac 导入版均通过 `check_urdf`。Isaac 中的物理接触和关节运动待实测。

## AgileX Ranger Air meshes (BSD-3-Clause)

The Ranger Air GLB meshes in this package are adapted from the STL meshes
in LimX Dynamics' [DAM_TRON2B model](https://github.com/limxdynamics/tron2-robot-description/tree/72450f9/tron2b/DAM_TRON2B).
LimX attributes the underlying geometry to AgileX Robotics'
[`ugv_gazebo_sim` Ranger Air description](https://github.com/agilexrobotics/ugv_gazebo_sim/tree/27633a956c845903ee630538afeb17fe70afdd84/ranger_air/ranger_air_description).
The meshes were converted to GLB, split into named parts, and assigned
materials. The steering and wheel meshes are reused at all four corners.

| Mesh in this package | Source mesh in DAM_TRON2B |
| --- | --- |
| `meshes/ranger_air/chassis.glb` | `chassis_Link.STL` |
| `meshes/ranger_air/steering.glb` | `steering_L_B_Link.STL` |
| `meshes/ranger_air/wheel.glb` | `wheel_L_B_Link.STL` |

The following BSD 3-Clause text and attribution are retained from
[LimX's third-party notice](https://github.com/limxdynamics/tron2-robot-description/blob/72450f9/THIRD_PARTY_NOTICES.md).

```
Copyright (c) AgileX Robotics. All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice,
   this list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright notice,
   this list of conditions and the following disclaimer in the documentation
   and/or other materials provided with the distribution.

3. Neither the name of the copyright holder nor the names of its
   contributors may be used to endorse or promote products derived from
   this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE
ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE
LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR
CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF
SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS
INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN
CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE)
ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE
POSSIBILITY OF SUCH DAMAGE.
```
