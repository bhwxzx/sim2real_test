# 1130-02 双足实测 · B 组 左髋 +0.5°

2026-12-12 北京时间 16:39:04.470–16:39:53.953，共 2,475 帧。行走时无吊绳受力、无人扶持。现场仍有左偏和左脚内收。结束原因未单独确认。

前推 3.54 秒，最大左倾 13.04°，松杆后 0.82 秒左髋内收达 19.29°。

## 阶段与版本

- B 前推 16:39:33.592–16:39:37.132，持续 3.54 秒。
- 根据目标轨迹推断 GetDown 从 16:39:41.712 开始，收腿后的姿态未计入行走。
- 基准为 `lw-release-20261130-02`。实验分支为 `experiment/1130-02-left-hip-plus05`，对应部署清单提交 `64ede87050f3530faf55b4d2b9d55ab3b38f71f9`。
- 左髋补偿 0.5°，策略 Roll 补偿 0°。各组使用相同双足模型，版本依据为操作者确认、匹配的部署资源和离线复算。bag 没有独立记录运行中程序哈希、固件版本或地面位姿。

[原始版本标记](context/operator-marker.txt) 早于现场补充。支撑情况和现象以随后确认的场次记录为准。原报告同时使用两种左髋坐标，控制器侧 19.79° 对应电机侧 19.29°。

## 数据与分析

[完整 bag](raw/lw_real_20261212-163855/) · [全量 CSV](exports/joint_states.csv) · [字段说明](exports/README.md) · [逐值校验](exports/validation.json) · [解码 NPZ](analysis/decoded.npz)

[本场分析](analysis/assessment.md) · [波形](analysis/hip_detail.png) · [指标](analysis/metrics.json) · [四组对照](../../../docs/reports/20261212-1130-02-hip-roll/README.md)

[部署清单](context/deployment-manifest.yaml) · [基础配置](context/policy/LW/base.yaml) · [双足模型与配置](context/policy/LW/robot_lab/leg_loco/) · [来源与校验清单](manifest.json)
