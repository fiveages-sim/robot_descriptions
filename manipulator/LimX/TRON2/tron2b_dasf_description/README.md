# TRON2B_DASF

逐际动力 TRON2B_DASF 人形机器人描述包。下躯干和两条 SF 脚足组成下身，过渡件连接 DACH 上躯干、头部和双臂。此包提供模型预览和仿真导入入口。

## 预览

在 ROS 2 工作空间中构建并加载本包及其依赖后运行：

```bash
ros2 launch robot_common_launch humanoid.launch.py robot:=tron2b_dasf
```

也可以直接展开 xacro：

```bash
share=$(ros2 pkg prefix --share tron2b_dasf_description)
xacro "$share/xacro/robot.xacro" > /tmp/tron2b_dasf.urdf
```

默认锁定现有夹爪模型的关节，整机有 26 个活动关节。传入 `eef_fixed_joints:=false` 可预览可动夹爪。传入 `isaac:=true` 可在导入时隐藏相机外壳网格，保留相机坐标系。站立、行走和 ROS 2 控制尚未接入。

## 组件与坐标系

- `base_link` 是下躯干根坐标系，两条腿复用 `tron2b_sf_description`。
- `transition_upper_Link` 与上下躯干固定连接，是本包唯一新增的网格。显示与碰撞均引用 `meshes/transition_humanoid_upperlink.glb`。
- `upper_base_link` 使用绕上游 `upper_base_Link` 的 X 轴旋转 180° 的 DACH 局部坐标系，便于直接复用躯干和双臂。头部按 DASF 安装位姿接入。
- 上下躯干各有一套 D435 和 IMU 坐标系。下身使用 `body_camera` 和 `base_imu`，上身使用 `upper_body_camera` 和 `upper_base_imu`，头部 D455 使用 `head_camera`。

过渡件几何和安装参数来自上游 LimX `tron2b/DASF_TRON2B`，源文件为 `meshes/transition_upper_Link.STL` 和 `urdf/robot.urdf`。许可见 [LICENSE](LICENSE)。
