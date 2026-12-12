# 1130-02 双足实测 · C 组 左髋 +1°

2026-12-12 北京时间 17:05:11.363–17:06:04.404，共 2,653 帧。行走时无吊绳受力、无人扶持。现场观察到左偏、脚内收，险些跌倒。操作者确认主动 GetDown。

松杆后 0.26 秒和 2.62 秒，左髋分别内收至 31.59° 和 36.47°。两次均早于 GetDown。

## 阶段与版本

- C 前推 17:05:46.644–17:05:51.064，持续 4.42 秒。
- 根据目标轨迹推断 GetDown 从 17:05:54.284 开始，收腿后的姿态未计入行走。
- 基准为 `lw-release-20261130-02`。实验分支为 `experiment/1130-02-left-hip-plus10`，对应部署清单提交 `b9a74b129010a5110614516c612d015c5f3c9172`。
- 左髋补偿 1°，策略 Roll 补偿 0°。各组使用相同双足模型，版本依据为操作者确认、匹配的部署资源和离线复算。bag 没有独立记录运行中程序哈希、固件版本或地面位姿。

左髋实测和目标都以电机坐标记录。还原控制器坐标时各加 1°。

## 数据与分析

[完整 bag](raw/lw_real_20261212-170452/) · [全量 CSV](exports/joint_states.csv) · [字段说明](exports/README.md) · [逐值校验](exports/validation.json) · [解码 NPZ](analysis/decoded.npz)

[本场分析](analysis/assessment.md) · [波形](analysis/C_timeline.png) · [指标](analysis/metrics.json) · [四组对照](../../../docs/reports/20261212-1130-02-hip-roll/README.md)

[部署清单](context/deployment-manifest.yaml) · [基础配置](context/policy/LW/base.yaml) · [双足模型与配置](context/policy/LW/robot_lab/leg_loco/) · [来源与校验清单](manifest.json)

[报告原文](analysis/report-revisions/assessment-original.txt) 已保留，阅读版仅调整跨目录链接。
