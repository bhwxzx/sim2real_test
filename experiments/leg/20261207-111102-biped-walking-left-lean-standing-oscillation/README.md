# 20261207-02 无支撑双足实测中的左倾与站立抖动

北京时间 2026-12-07 11:11:21.495–11:13:02.952，共 5,074 帧。操作者确认无吊绳受力、无人扶持，现场观察到机头左转、整机向自身左侧横移、左倾和站立不稳，因机身抖动结束测试。

唯一一段前进持续 2.46 秒，指令峰值为 0.206 m/s，侧移和转向输入全程为零。推杆期最大左倾 7.02°，松杆后 0.38 秒达到 10.99°。收步后段仍有约 9 Hz 的双髋和机身振荡。航向有一段 1.90 秒的向左转回，幅度 11.40°；从推杆到结束动作前净右转 1.20°。整机横移量缺少外部位姿测量。

[原始数据库与录制目录](raw/lw_real_20261207-111102/) · [完整分析报告](analysis/assessment.md) · [全程波形](analysis/overview.png) · [收步时髋角和力矩](analysis/hip_detail.png) · [分段指标](analysis/metrics.json)

原始 metadata.yaml 为 0 字节，已按原样保存。[重建的 metadata](analysis/metadata.reindexed.yaml) 由 ROS 2 Humble 在数据库副本上生成，时间、帧数与分片名已核对。如需按 bag 目录打开，将原始 db3 和重建文件复制到同一新目录，并将该目录中的重建文件命名为 metadata.yaml。

[全量 CSV](exports/joint_states.csv) · [字段说明](exports/README.md) · [逐值校验](exports/validation.json) · [源文件与 SHA-256 清单](manifest.json)
