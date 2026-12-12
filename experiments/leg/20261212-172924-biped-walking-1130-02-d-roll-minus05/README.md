# 1130-02 双足实测 · D 组 Roll −0.5°

2026-12-12 北京时间 17:29:35.450–17:30:26.152，共 2,536 帧。行走时无吊绳受力、无人扶持。现场仍观察到左脚内收。操作者确认主动 GetDown。

松杆后左髋内收达 31.00°，随后 0.54 秒内机头左转 29.30°。按名义几何重建有两帧双足网格相交，缺少实物碰撞证据。

## 阶段与版本

- D 前推 17:30:05.311–17:30:10.912，持续 5.60 秒。
- 根据目标轨迹推断 GetDown 从 17:30:13.772 开始，收腿后的姿态未计入行走。
- 基准为 `lw-release-20261130-02`。实验分支为 `experiment/1130-02-roll-minus05`，对应部署清单提交 `49d99f1e56595ce3a783cb57c9fd31c4b8d435b4`。
- 左髋补偿 0°，策略 Roll 补偿 -0.5°。各组使用相同双足模型，版本依据为操作者确认、匹配的部署资源和离线复算。bag 没有独立记录运行中程序哈希、固件版本或地面位姿。

原始 IMU 和角速度保持不变。仅在双足策略的重力投影中使用 Roll −0.5°。请结合足部重建图理解疑似干涉，不能判定实物碰撞。

## 数据与分析

[完整 bag](raw/lw_real_20261212-172924/) · [全量 CSV](exports/joint_states.csv) · [字段说明](exports/README.md) · [逐值校验](exports/validation.json) · [解码 NPZ](analysis/decoded.npz)

[本场分析](analysis/assessment.md) · [波形](analysis/D_timeline.png) · [指标](analysis/metrics.json) · [四组对照](../../../docs/reports/20261212-1130-02-hip-roll/README.md)

[部署清单](context/deployment-manifest.yaml) · [基础配置](context/policy/LW/base.yaml) · [双足模型与配置](context/policy/LW/robot_lab/leg_loco/) · [来源与校验清单](manifest.json)

[报告原文](analysis/report-revisions/assessment-original.txt) 已保留，阅读版仅调整跨目录链接。
