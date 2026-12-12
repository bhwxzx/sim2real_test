# 全量 JointState CSV

本场含 2,536 行数据，按 bag 记录时间排序。每行有 7 个时间及标识字段，以及 26 个名称各自的 position、velocity、effort，共 85 列。数值列名为 `<name>.<field>`。

## 时间与精度

`row_index` 从 0 起算。`bag_timestamp_ns` 是 SQLite 记录时间，`header_stamp_sec`、`header_stamp_nanosec` 和 `header_stamp_ns` 来自原消息头，`frame_id` 保留原文。`time_s` 以第一条 bag 消息为零点，先求整数纳秒差，再换算为秒，保留 9 位小数。在电子表格中读取整型纳秒列时应使用文本类型，避免丢失低位。

## 数值含义

| 名称 | position | velocity | effort |
|---|---|---|---|
| hip/thigh/shank/foot_now | 反馈位置 rad | 反馈速度 rad/s | 驱动估计力矩 Nm |
| wheel_now | 占位 0 | 反馈轮速 rad/s | 驱动估计力矩 Nm |
| hip/thigh/shank/foot_target | 目标位置 rad | 占位 0 | 发布器使用 RL 增益计算的 PD 估算值 |
| wheel_target | 占位 0 | 目标轮速 rad/s | 发布器 PD 估算值 |
| imu_ang_vel | 陀螺仪 x rad/s | y rad/s | z rad/s |
| imu_quat_w/x/y/z | 对应四元数分量 | 占位 0 | 占位 0 |
| cmd_vel | 前进输入 | 侧移输入 | 转向输入 |

`foot` 对应踝关节，`cmd_vel` 记录操作输入。步行时角差乘以位置增益给出比例力矩，阻尼项与实测速度有关。解读固定站姿和 GetDown 阶段需使用对应状态的增益。

四元数保留原始姿态。只有双足策略的重力投影使用绕机体 X 轴 −0.5° 的修正，陀螺和左髋未补偿。

## 校验

导出复用已有 NPZ 的全部 197,808 个数值，逐行回读后与原 float64 位模式一致。bag 时间、消息头时间和 frame_id 均逐条与原 SQLite 核对。[逐值校验结果](validation.json) · [本场评估](../analysis/assessment.md)
