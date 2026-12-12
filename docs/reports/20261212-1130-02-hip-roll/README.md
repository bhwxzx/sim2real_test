# 1130-02 双足实测 · 左髋和 Roll 补偿对照

2026 年 12 月 12 日，四轮均无吊绳受力、无人扶持。按先后顺序共录制 **4 份 bag、11,779 帧**。A1、A2 属于同一份 A 组录制。B、C 调整左髋零位，D 以 A 为基线，仅调整双足策略的重力投影。四轮都观察到左偏或左脚内收。**现有样本不足以确定哪种补偿能稳定改善收步。**

| 场次 | 首帧（北京时间） | 帧数 | 左髋补偿 | Roll 补偿 | 实验提交 | 数据 |
|---|---|---:|---:|---:|---|---|
| [B 组](../../../experiments/leg/20261212-163855-biped-walking-1130-02-b-hip-plus05/README.md) | 16:39:04.470 | 2,475 | 0.5° | 0° | `64ede87050f3` | [CSV](../../../experiments/leg/20261212-163855-biped-walking-1130-02-b-hip-plus05/exports/joint_states.csv) · [报告](../../../experiments/leg/20261212-163855-biped-walking-1130-02-b-hip-plus05/analysis/assessment.md) |
| [A 组](../../../experiments/leg/20261212-164906-biped-walking-1130-02-a-hip-zero/README.md) | 16:49:25.237 | 4,115 | 0° | 0° | `f9df49fd23bd` | [CSV](../../../experiments/leg/20261212-164906-biped-walking-1130-02-a-hip-zero/exports/joint_states.csv) · [报告](../../../experiments/leg/20261212-164906-biped-walking-1130-02-a-hip-zero/analysis/assessment.md) |
| [C 组](../../../experiments/leg/20261212-170452-biped-walking-1130-02-c-hip-plus10/README.md) | 17:05:11.363 | 2,653 | 1° | 0° | `b9a74b129010` | [CSV](../../../experiments/leg/20261212-170452-biped-walking-1130-02-c-hip-plus10/exports/joint_states.csv) · [报告](../../../experiments/leg/20261212-170452-biped-walking-1130-02-c-hip-plus10/analysis/assessment.md) |
| [D 组](../../../experiments/leg/20261212-172924-biped-walking-1130-02-d-roll-minus05/README.md) | 17:29:35.450 | 2,536 | 0° | -0.5° | `49d99f1e5659` | [CSV](../../../experiments/leg/20261212-172924-biped-walking-1130-02-d-roll-minus05/exports/joint_states.csv) · [报告](../../../experiments/leg/20261212-172924-biped-walking-1130-02-d-roll-minus05/analysis/assessment.md) |

## 等时比较

| 前推段 | 前推时长 s | 松杆前 0.80 s 平均输入 | 起步 1.88 s 最大左倾 | 松杆后 0.82 s 左髋最大内收 | 同窗横滚角速度 RMS（rad/s） |
|---|---:|---:|---:|---:|---:|
| B | 3.54 | 0.302 | 4.55° | 19.29° | 1.048 |
| A1 | 1.88 | 0.137 | 6.94° | 28.91° | 0.628 |
| A2 | 2.46 | 0.219 | 5.21° | 15.90° | 0.708 |
| C | 4.42 | 0.297 | 4.04° | 31.59° | 1.067 |
| D | 5.60 | 0.332 | 3.65° | 31.00° | 1.512 |

左髋统一使用电机角，横滚来自原始 IMU。A 组现场出现后退，C 组险些跌倒。D 组起步最大左倾较小，收步时左髋内收超过 10° 共 0.66 秒。按名义几何重建，A1 与 D 有疑似双脚干涉的时刻，缺少视频或接触数据确认。前推时间、输入和初态不同，航向不代表横移量。各场次只录制 /LW_joint_states，无法独立确认实际位移、支撑力或运行中二进制文件哈希。

[左髋 A/B 对照](AB/assessment.md) · [A/B/C 对照](../../../experiments/leg/20261212-170452-biped-walking-1130-02-c-hip-plus10/analysis/assessment.md) · [D 组及四组对照](../../../experiments/leg/20261212-172924-biped-walking-1130-02-d-roll-minus05/analysis/assessment.md) · [双脚几何重建](../../../experiments/leg/20261212-172924-biped-walking-1130-02-d-roll-minus05/analysis/foot_geometry.png) · [对照数据](../../../experiments/leg/20261212-172924-biped-walking-1130-02-d-roll-minus05/analysis/metrics.json)

![A 与 D 的起步和收步](../../../experiments/leg/20261212-172924-biped-walking-1130-02-d-roll-minus05/analysis/AD_windows.png)

每份场次清单记录原始来源、部署包清单、基础配置、双足模型和配置的哈希。A、B 的既有版本标记按原文保留。C、D 现场说明来自操作者在分析时的确认。跨目录链接已适配归档位置，修改过链接的报告另存原文。[A/B 报告原文](AB/report-revisions/assessment-original.txt) · [对照清单](manifest.json)
