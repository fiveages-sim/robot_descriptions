# TRON2B_DASF2

逐际动力 TRON2B_DASF2 半人马机器人描述包。前后各复用一套 SF 双腿和躯干。前躯干通过上身过渡件连接 DACH 上躯干、头部和双臂，通过中部过渡件连接后躯干。

## 预览

在 ROS 2 工作空间中构建并加载本包及依赖后运行：

```bash
ros2 launch robot_common_launch humanoid.launch.py robot:=tron2b_dasf2
```

```bash
share=$(ros2 pkg prefix --share tron2b_dasf2_description)
xacro "$share/xacro/robot.xacro" > /tmp/tron2b_dasf2.urdf
```

默认锁定夹爪关节，整机有 36 个活动关节。可用 `eef_fixed_joints:=false` 预览可动夹爪。传入 `isaac:=true` 可隐藏相机外壳网格并保留坐标系。行走和 ROS 2 控制尚未接入。

## 装配与资源

- `base_link` 对应上游前躯干安装基准，`back_base_frame` 和 `upper_base_frame` 对应后躯干与上躯干基准。各基准下的躯干实例沿用 DACH 局部坐标。四条腿使用 `_F` 和 `_B` 区分前后。
- 前、后和上躯干各有 D435 和 IMU 坐标系。头部保留 D455。
- `meshes/transition_centaur_rearlink.glb` 连接前后躯干。`meshes/transition_centaur_upperlink.glb` 连接前躯干和上身。两份网格都保留上游局部原点和比例，各拆为 5 个零件。DASF 和 DASF2 的上身过渡件各存于自己的描述包。

过渡件几何和安装参数来自上游 LimX `tron2b/DASF2_TRON2B` 的 `meshes/transition_*_Link.STL` 和 `urdf/robot.urdf`。许可见 [LICENSE](LICENSE)。
