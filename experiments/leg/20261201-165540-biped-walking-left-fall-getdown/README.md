# 第二轮双足行走、左倾倒与主动 GetDown

2026 年 12 月 1 日，北京时间 16:55:55.521 至 16:57:03.690，共 3,408 条 `/LW_joint_states` 消息。现场确认两轮均使用 20261201-01 release，无吊绳、无人扶持。现场观察到行走抖动、机身向左倾倒。

第三段前进收步时机身已经左倾，进入 GetDown 前横滚达到 −20.12°。从前进指令首次回零到 GetDown 前，左小腿反馈在 22 帧中持续变化。操作者确认在倾倒时主动按下 GetDown。

原录制的 `metadata.yaml` 与 SQLite 的消息数、起点和时长一致。 版本由操作者确认，对应标签为 `lw-release-20261201-01`。测试进程未记录实际加载的模型哈希。

[原始 bag](raw/lw_real_20261201-165540/) · [本场评估](analysis/assessment.md) · [波形](analysis/overview.png) · [全量 CSV](exports/joint_states.csv) · [字段说明](exports/README.md) · [逐值校验](exports/validation.json) · [文件清单](manifest.json)

[两轮位置 PD 对照](../../../docs/reports/20261201-biped-walking-pd/assessment.md) · [疑似左脚支撑期的左髋分析](../../../docs/reports/20261201-biped-walking-pd/left-hip-support.md)

归档版已更新跨场报告链接，并更正收步样本数。首次回零的帧号为 1982，进入 GetDown 前的末帧为 2003，两端计入共 22 帧。原文写为 23 帧。[分析时的报告原文](context/assessment-original.txt)
