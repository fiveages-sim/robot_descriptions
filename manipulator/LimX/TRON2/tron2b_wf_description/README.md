# LimX Dynamics TRON2B_WF Description

逐际动力 TRON2B_WF 双腿描述包，包含躯干、左右腿和轮足。整机模型由 `xacro/robot.xacro` 生成。

## Build

在已加载 ROS 2 Jazzy 的 Open 工作空间中构建。

```bash
cd ~/open-deploy-ws
colcon build --packages-up-to tron2b_wf_description --symlink-install
source install/setup.bash
```

## Visualize

```bash
ros2 launch robot_common_launch humanoid.launch.py robot:=tron2b_wf
```

在 RViz 使用 `base_link` 作为 Fixed Frame。

### Isaac Sim

```bash
xacro "$(ros2 pkg prefix --share tron2b_wf_description)/xacro/robot.xacro" isaac:=true > /tmp/tron2b_wf.urdf
```

`isaac:=true` 隐藏机身相机的显示网格并保留相机坐标系。

## Model and Configuration

| 文件 | 用途 |
| --- | --- |
| [`xacro/robot.xacro`](xacro/robot.xacro) | 躯干与双腿装配 |
| [`xacro/components/lower.xacro`](xacro/components/lower.xacro) | 通过 `side` 参数生成单侧腿的关节、惯量和碰撞 |
| [`meshes/lower/`](meshes/lower/) | 腿足的米制 Z-up GLB 网格 |

- 躯干和髋部前两级使用 DACH 的 [躯干](../tron2b_dach_description/meshes/body/base.glb)、[pitch](../tron2b_dach_description/meshes/arm/proximal_pitch.glb) 和 [roll](../tron2b_dach_description/meshes/arm/proximal_roll.glb) 网格。
- 引用 [SF 大腿](../tron2b_sf_description/meshes/lower/proximal_yaw.glb) 显示网格。WF 左侧绕连杆局部 Z 轴旋转 180°，右侧额外沿局部 Y 镜像。左右关节参数仍取各自上游定义。
- 小腿和足端各用一份左侧网格（`meshes/lower/knee.glb`、`meshes/lower/wheel.glb`），右侧沿连杆局部 Y 轴镜像。SF 与 WF 各自保留小腿网格。

腿部关节名称、轴向、限位和惯量沿用上游。髋部和小腿使用网格碰撞，
足端保留上游的碰撞基元，躯干沿用 DACH 的碰撞配置。本包用于模型预览和导入。
