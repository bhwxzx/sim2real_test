# 20261203-01 双足行走、偶发脚内收与航向变化

原始 bag 为 lw_real_20261203-154017，北京时间 15:40:31.236 至 15:41:59.584，共 4,419 帧。操作者确认使用 20261203-01 release，无吊绳受力、无人扶持，现场观察到机身抖动、偶尔脚内收，无明显倾倒。

两段前进指令峰值均约 0.35 m/s。首次松杆后有约 6.24 秒双髋和机身较安静，随后在零指令下再次起振。第一段最大左倾 9.69°。第二段左髋内收峰值为 13.19°，转向指令全程为零，机身航向首末变化 +31.47°。结束阶段按目标轨迹识别为 GetDown，触发原因未记录。

[原始 bag](raw/lw_real_20261203-154017/) · [分析报告](analysis/assessment.md) · [全程波形](analysis/overview.png) · [收步与内收波形](analysis/events.png) · [分段指标](analysis/metrics.json) · [全量 CSV](exports/joint_states.csv) · [字段说明](exports/README.md) · [逐值校验](exports/validation.json)

磁盘部署包的参考配置和模型均与发布标签逐字节一致。进程实际加载的模型哈希未随 bag 记录。[文件来源与校验清单](manifest.json)
