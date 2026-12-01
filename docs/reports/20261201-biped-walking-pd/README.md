# 2026 年 12 月 1 日双足行走实机测试

现场确认两轮均使用 20261201-01 release，无吊绳、无人扶持。两轮均出现抖动与左倾倒。

| 场次（北京时间） | 消息数 | 现场事件 |
|---|---:|---|
| [16:42 第一轮](../../../experiments/leg/20261201-164235-biped-walking-loose-power-cable/README.md) | 2,781 | 左小腿动作异常后电源线松动 |
| [16:55 第二轮](../../../experiments/leg/20261201-165540-biped-walking-left-fall-getdown/README.md) | 3,408 | 向左倾倒时操作者主动按下 GetDown |

第一轮在疑似左脚支撑的部分时段，左髋已有外展力矩仍继续内收，随后外展力矩增大。第二轮机身开始明显左倾时左髋正在打开。bag 缺少足底受力记录，单脚承重及策略是否低估载荷仍待验证。[两轮位置 PD 对照](assessment.md) · [左髋支撑分析](left-hip-support.md)

两轮共 6,189 帧。第一轮的原始 `metadata.yaml` 为空，消息数与起止时间用 SQLite 核对。第二轮归档报告按已有结构化指标将收步至 GetDown 前的样本数从 23 更正为 22，完整原文已保留。[对照报告原文](report-revisions/assessment-original.txt)

磁盘部署包的双足配置和模型已与标签 `lw-release-20261201-01`（`903ed4845711`）逐字节核对。测试版本由操作者确认，运行时模型哈希未随 bag 记录。[步行配置](context-reference/policy/LW/robot_lab/leg_loco/config.yaml) · [参考模型](context-reference/policy/LW/robot_lab/leg_loco/policy.onnx) · [来源与哈希清单](manifest.json)
