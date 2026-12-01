# 第一轮双足行走与左小腿电源线松动

2026 年 12 月 1 日，北京时间 16:42:46.496 至 16:43:42.095，共 2,781 条 `/LW_joint_states` 消息。现场确认两轮均使用 20261201-01 release，无吊绳、无人扶持。现场观察到行走抖动、机身向左倾倒。

前进收步时左小腿驱动反馈达到 +153.89 N·m，随后机身左倾并一度回正。距这次大力矩 7.10 秒、转向操作结束后，左小腿反馈开始冻结，连续 53 帧保持同一组值，首末间隔 1.04 秒。这次倾倒时机身横滚最低 −96.79°。操作者确认当时左小腿动作异常导致电源线松动。具体失电时刻缺少独立的电压记录。

原录制的 `metadata.yaml` 为 0 字节，归档保留空文件。起止时间与消息数取自 SQLite。 版本由操作者确认，对应标签为 `lw-release-20261201-01`。测试进程未记录实际加载的模型哈希。

[原始 bag](raw/lw_real_20261201-164235/) · [本场评估](analysis/assessment.md) · [波形](analysis/overview.png) · [全量 CSV](exports/joint_states.csv) · [字段说明](exports/README.md) · [逐值校验](exports/validation.json) · [文件清单](manifest.json)

[两轮位置 PD 对照](../../../docs/reports/20261201-biped-walking-pd/assessment.md) · [疑似左脚支撑期的左髋分析](../../../docs/reports/20261201-biped-walking-pd/left-hip-support.md)

归档版已更新跨场报告链接。[分析时的报告原文](context/assessment-original.txt)
