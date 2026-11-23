# 无支撑双足行走与机身左倾

2026-11-23 实机测试，无吊绳、无人扶持。四段正向输入期间均出现机器人自身左倾，平均横滚 −3.13°，最大左倾 11.22°。左髋部分时刻内收；左右小腿构型与跟踪差异对机身左倾的贡献见专题分析，足底受力及起因仍待验证。

[测试分析](analysis/assessment.md)。另见[机身左倾原因分析](analysis/left-lean.md)和[第一、三段波形对照](analysis/left-lean.png)。

录制起止时间为北京时间 16:25:23.857～16:26:58.159，共 4,716 帧，话题为 /LW_joint_states。测试进程加载的模型及版本未知。

[原始 bag](raw/lw_real_20261123-162458/) · [全量 CSV](exports/joint_states.csv) · [字段说明](exports/README.md) · [逐值校验](exports/validation.json) · [文件清单](manifest.json)
