# 1130-02 双足实测 · A 组 未补偿对照

2026-12-12 北京时间 16:49:25.237–16:50:47.519，共 4,115 帧。行走时无吊绳受力、无人扶持。现场观察到左偏、左倾，甚至无法前进并出现后退。结束原因未单独确认。

同一份录制中有两段前推，分别持续 1.88 秒和 2.46 秒。第一段左髋内收达到 29.54°。没有后退指令，实际位移未直接测得。

## 阶段与版本

- A1 前推 16:50:24.419–16:50:26.299，持续 1.88 秒。
- A2 前推 16:50:28.959–16:50:31.419，持续 2.46 秒。
- 根据目标轨迹推断 GetDown 从 16:50:32.239 开始，收腿后的姿态未计入行走。
- 基准为 `lw-release-20261130-02`。实验分支为 `experiment/1130-02-left-hip`，对应部署清单提交 `f9df49fd23bdf3c0d6b00ae832ab21e5a843e538`。
- 左髋补偿 0°，策略 Roll 补偿 0°。各组使用相同双足模型，版本依据为操作者确认、匹配的部署资源和离线复算。bag 没有独立记录运行中程序哈希、固件版本或地面位姿。

[原始版本标记](context/operator-marker.txt) 与分析记录一致。A1 和 A2 共用一份完整 bag。

## 数据与分析

[完整 bag](raw/lw_real_20261212-164906/) · [全量 CSV](exports/joint_states.csv) · [字段说明](exports/README.md) · [逐值校验](exports/validation.json) · [解码 NPZ](analysis/decoded.npz)

[本场分析](analysis/assessment.md) · [波形](analysis/overview.png) · [指标](analysis/metrics.json) · [四组对照](../../../docs/reports/20261212-1130-02-hip-roll/README.md)

[部署清单](context/deployment-manifest.yaml) · [基础配置](context/policy/LW/base.yaml) · [双足模型与配置](context/policy/LW/robot_lab/leg_loco/) · [来源与校验清单](manifest.json)

[报告原文](analysis/report-revisions/assessment-original.txt) 已保留，阅读版仅调整跨目录链接。
