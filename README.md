# sim2real_test

LW 机器人实机测试数据与离线分析归档。按模式和测试场次保存原始 ROS 2 bag、既有分析与证据，不替代控制代码仓库。

## 目录规划

```text
sim2real_test/
├── README.md
├── catalog.json                     # 场次索引、结果及限制
├── SHA256SUMS                       # 归档文件完整性校验
├── docs/
│   └── ARCHIVING_CN.md               # 命名、归档和新增场次规范
├── templates/
│   └── EXPERIMENT_README.md          # 新场次说明模板
└── experiments/
    ├── wheel/                       # 双轮模式
    │   └── YYYYMMDD-HHMMSS-<场景>/
    │       ├── README.md
    │       ├── manifest.json        # 原路径、大小和 SHA-256
    │       ├── raw/<原始bag目录>/    # metadata.yaml 与全部 db3 分片
    │       ├── exports/             # 全量 CSV、字段说明与逐值校验
    │       ├── context/             # 有可靠来源时保存配置、模型及部署清单快照
    │       └── analysis/            # 既有报告、指标、图表、解码数据
    └── leg/                         # 双足模式，采用相同结构
```

场次名称取原始 bag 目录时间，时区为 Asia/Shanghai；准确采样起点以 metadata.yaml 为准；原始录制缺少该文件时，以 SQLite 消息时间为准并在场次说明中注明。场次清单见 [catalog.json](catalog.json)。同场连续录制保留完整 bag，阶段范围记入说明，不为前进、后退复制两份相同数据。

## 使用

```bash
git clone https://github.com/bhwxzx/sim2real_test.git
cd sim2real_test
sha256sum -c SHA256SUMS
# 加载 ROS 2 Humble 后检查某场次的 raw/<bag目录>：
# ros2 bag info experiments/<模式>/<场次>/raw/<bag目录>
```

现有数据仅含 `/LW_joint_states`（sensor_msgs/msg/JointState）。FSM、实际机身位移/速度、硬件总线原始帧等未被直接录制；各分析报告的推断边界应一并阅读。

原始数据来自 Jetson 的 `/home/nvidia/debug_bags/`，分析来自 `/home/nvidia/rl_sar/build/lw_diagnostics/`。源文件保持原样，逐文件校验后复制。历史报告和 source.json 中的绝对路径按原文保留，换机器时使用 manifest.json 的仓库内相对路径。

2026-09-19 首批归档时控制代码仓库 HEAD 为 `a6e330a55ac0aef001799a9b24d1fa85d7c79f1e`；这不是那两场测试发生时版本的证明。首批未归档实际部署资源。2026-09-24、2026-09-28、2026-09-29 和 2026-09-30 场次另附用户确认的部署标识及与清单匹配的配置、模型快照；各场版本证据和限制以场次 README、manifest.json 为准。部分资源快照不能替代完整实机部署包或证明闭环可复现。

2026-10-02 两场归档另含短运动记录与运动中反复髋部振荡记录。实际加载版本未确认；第二场 context 明确标为现有部署包参考快照。第一场原始录制缺少 metadata.yaml，保留原状，未重建元数据。

2026-10-03 场次归档1003-01双轮运动改善与持续髋部偏斜记录，并附启动前人工扶稳条件、启动前后髋角度对比和长腿刚性几何估算。测试时进程文件哈希与支撑释放时刻未独立记录；本场不作为机械对齐或一般稳定性验收通过的证据。

2026-10-09 场次归档1009-01在吊绳松弛、启动后松手的自主双轮运动与双髋逐渐外偏记录。精确松手时刻和测试进程哈希未录制，短时平稳运动不等于髋姿态/受力问题解决。

2026-10-09 双足场次归档1009-01无辅助零指令站立，包含纯PD与策略接管对照、关节静差、IMU航向慢变和悬空轮响应。短时姿态平稳不代表传感器标定、姿态跟踪或步行验收通过。

## 本次归档

| 模式 | 场次 | 现场结果与范围 |
|---|---|---|
| 双轮 | [20260918-163736](experiments/wheel/20260918-163736-oscillation/README.md) | 接管后振荡，原因未确定 |
| 双轮 | [20260924-170019](experiments/wheel/20260924-170019-right-turn-instability/README.md) | 右转时左髋先振荡、随后双髋放大及机身失稳；用户主动 GetDown 后 Ctrl+C，原因未确定 |
| 双轮 | [20260928-151044](experiments/wheel/20260928-151044-turn-transition-oscillation/README.md) | 0928-01 左转后恢复前进阶段出现双髋振荡，幅度减轻但仍未稳定；后段右转前已起振，GetDown 后绳子介入 |
| 双轮 | [20260929-193808](experiments/wheel/20260929-193808-startup-oscillation-manual-support/README.md) | 0929-01 同版测试，期间人工扶持且有短暂前进指令；不作为自由运动对照 |
| 双轮 | [20260929-194212](experiments/wheel/20260929-194212-zero-command-startup-oscillation/README.md) | 0929-01 无手动触碰、全程零指令，接管后轮速与俯仰往复，GetDown 后绳子介入 |
| 双轮 | [20260930-213510](experiments/wheel/20260930-213510-hip-oscillation-body-instability/README.md) | 0930-01 前进指令回零后双髋目标快速放大、机身失稳；GetDown 未进入已保存的记录，原因尚未唯一确定 |
| 双轮 | [20261002-120757](experiments/wheel/20261002-120757-short-motion-recording/README.md) | 仅覆盖约3秒策略运动，原录制缺少metadata.yaml；不足以判断整场表现 |
| 双轮 | [20261002-121836](experiments/wheel/20261002-121836-motion-hip-oscillation-imu-stale/README.md) | 运动中两组明显双髋振荡及末段短振荡；GetDown后另发生IMU过期停机，根因未定 |
| 双轮 | [20261003-155617](experiments/wheel/20261003-155617-stable-motion-hip-bias/README.md) | 1003-01运动中未出现此前机身抖动崩溃，持续髋偏斜尤其左侧；启动前人工扶稳，机械形状与承载变形贡献待核实 |
| 双轮 | [20261009-163704](experiments/wheel/20261009-163704-autonomous-motion-hip-outward-drift/README.md) | 1009-01启动后松手自主运动，短时未复现剧烈髋抖动；双髋缓慢外偏、目标跟踪误差与报告力矩增大 |
| 双足 | [20260918-113020](experiments/leg/20260918-113020-forward-backward/README.md) | 用户确认对应前进、后退完成测试；保留末尾反馈异常与失稳分析，不标为整场稳定性验收通过 |
| 双足 | [20261009-194732](experiments/leg/20261009-194732-zero-command-standing-pd-policy/README.md) | 1009-01无辅助零指令站立平稳；膝踝承载静差、IMU航向慢变、悬空轮非零目标仍待核查 |
| 双足→双轮 | [20261010-203035](experiments/leg/20261010-203035-leg-to-wheel-jump-forward-surge/README.md) | a5736756腿转轮跳跃；用户10月12日确认异常由中途吊绳拉拽导致，旧分析原文保留，最新补充见场次说明 |
| 双足→双轮 | [20261012-151931](experiments/leg/20261012-151931-leg-to-wheel-no-rope-zero-command/README.md) | 无绳、全程零指令，完成转换及约4.92秒双轮接管，末端衔接较好；均无非预期前冲，主动GetDown |
| 双足→双轮 | [20261012-152441](experiments/leg/20261012-152441-leg-to-wheel-no-rope-forward-input/README.md) | 无绳、含主动前进输入，完成转换及约8.07秒双轮控制，仍有右踝瞬态；均无非预期前冲，主动GetDown |
| 双轮→双足 | [20261111-163120](experiments/wheel/20261111-163120-wheel-to-leg-takeoff-oscillation/README.md) | 起跳阶段双髋约9–10Hz振荡并失稳，之后绳拉保护及主动GetDown；转换未完成，与旧双轮抖动有共同机制线索，根因未唯一确定 |
| 双轮→双足 | [20261112-154546](experiments/wheel/20261112-154546-wheel-to-leg-success-zero-command/README.md) | 全程零指令，轮切足约 3.40 秒完成，双足运行约 11.18 秒；接管初期约 1 秒调整后收敛。接管 2 秒后约 9.16 秒较安静站立。 |
| 双轮→双足→双轮 | [20261112-160713](experiments/wheel/20261112-160713-roundtrip-success-power-disconnection/README.md) | 第一次轮切足、足切轮成功；随后第二次轮切足时倾倒，用户后续确认电机电源线脱落。右小腿三项反馈冻结先于明显侧倾，旧反馈持续传播机制仍待定位；该段归类为硬件电源连接故障条件下的事件，不直接计为策略自身失败。 |
| 双轮→双足→双轮 | [20261112-162712](experiments/wheel/20261112-162712-bidirectional-transition-success/README.md) | 轮切足、足切轮均成功，返回双轮后继续运行约 5.14 秒；双足阶段仅约 1.04 秒。录制程序关闭后 metadata.yaml 已实际生成并核对，数据库哈希未变。 |

## 无 ROS 2 读取全量数据

每场的 `exports/joint_states.csv` 一条消息一行，包含全部 78 个数值通道以及时间、行号和 frame_id，共 85 列。Excel、MATLAB、Python 或 PlotJuggler 可直接读取，无需 ROS 2。绘图选择 `time_s`；Excel 导入纳秒时间戳列时请选择文本类型以保留精度。

| 场次 | 全量 CSV | 行数 | 字段说明与校验 |
|---|---|---:|---|
| 双足前进、后退 | [joint_states.csv](experiments/leg/20260918-113020-forward-backward/exports/joint_states.csv) | 5491 | [字段说明](experiments/leg/20260918-113020-forward-backward/exports/README.md)、[验证结果](experiments/leg/20260918-113020-forward-backward/exports/validation.json) |
| 双轮振荡 | [joint_states.csv](experiments/wheel/20260918-163736-oscillation/exports/joint_states.csv) | 3613 | [字段说明](experiments/wheel/20260918-163736-oscillation/exports/README.md)、[验证结果](experiments/wheel/20260918-163736-oscillation/exports/validation.json) |
| 双轮右转后失稳 | [joint_states.csv](experiments/wheel/20260924-170019-right-turn-instability/exports/joint_states.csv) | 3235 | [字段说明](experiments/wheel/20260924-170019-right-turn-instability/exports/README.md)、[验证结果](experiments/wheel/20260924-170019-right-turn-instability/exports/validation.json) |
| 双轮转向后前进振荡 | [joint_states.csv](experiments/wheel/20260928-151044-turn-transition-oscillation/exports/joint_states.csv) | 3930 | [字段说明](experiments/wheel/20260928-151044-turn-transition-oscillation/exports/README.md)、[验证结果](experiments/wheel/20260928-151044-turn-transition-oscillation/exports/validation.json) |
| 双轮启动摆动（人工扶持） | [joint_states.csv](experiments/wheel/20260929-193808-startup-oscillation-manual-support/exports/joint_states.csv) | 4538 | [字段说明](experiments/wheel/20260929-193808-startup-oscillation-manual-support/exports/README.md)、[验证结果](experiments/wheel/20260929-193808-startup-oscillation-manual-support/exports/validation.json) |
| 双轮零指令启动摆动 | [joint_states.csv](experiments/wheel/20260929-194212-zero-command-startup-oscillation/exports/joint_states.csv) | 4905 | [字段说明](experiments/wheel/20260929-194212-zero-command-startup-oscillation/exports/README.md)、[验证结果](experiments/wheel/20260929-194212-zero-command-startup-oscillation/exports/validation.json) |
| 双轮前进减速后髋部失稳 | [joint_states.csv](experiments/wheel/20260930-213510-hip-oscillation-body-instability/exports/joint_states.csv) | 3508 | [字段说明](experiments/wheel/20260930-213510-hip-oscillation-body-instability/exports/README.md)、[验证结果](experiments/wheel/20260930-213510-hip-oscillation-body-instability/exports/validation.json) |
| 1002双轮短运动记录 | [joint_states.csv](experiments/wheel/20261002-120757-short-motion-recording/exports/joint_states.csv) | 2490 | [字段说明](experiments/wheel/20261002-120757-short-motion-recording/exports/README.md)、[验证结果](experiments/wheel/20261002-120757-short-motion-recording/exports/validation.json) |
| 1002双轮运动髋部振荡 | [joint_states.csv](experiments/wheel/20261002-121836-motion-hip-oscillation-imu-stale/exports/joint_states.csv) | 3533 | [字段说明](experiments/wheel/20261002-121836-motion-hip-oscillation-imu-stale/exports/README.md)、[验证结果](experiments/wheel/20261002-121836-motion-hip-oscillation-imu-stale/exports/validation.json) |
| 1003-01双轮运动与髋偏斜 | [joint_states.csv](experiments/wheel/20261003-155617-stable-motion-hip-bias/exports/joint_states.csv) | 8892 | [字段说明](experiments/wheel/20261003-155617-stable-motion-hip-bias/exports/README.md)、[验证结果](experiments/wheel/20261003-155617-stable-motion-hip-bias/exports/validation.json) |
| 1009-01自主双轮运动与髋外偏 | [joint_states.csv](experiments/wheel/20261009-163704-autonomous-motion-hip-outward-drift/exports/joint_states.csv) | 5179 | [字段说明](experiments/wheel/20261009-163704-autonomous-motion-hip-outward-drift/exports/README.md)、[验证结果](experiments/wheel/20261009-163704-autonomous-motion-hip-outward-drift/exports/validation.json) |
| 1009-01双足零指令站立 | [joint_states.csv](experiments/leg/20261009-194732-zero-command-standing-pd-policy/exports/joint_states.csv) | 4277 | [字段说明](experiments/leg/20261009-194732-zero-command-standing-pd-policy/exports/README.md)、[验证结果](experiments/leg/20261009-194732-zero-command-standing-pd-policy/exports/validation.json) |
| 腿转轮跳跃与落地前冲 | [joint_states.csv](experiments/leg/20261010-203035-leg-to-wheel-jump-forward-surge/exports/joint_states.csv) | 4055 | [字段说明](experiments/leg/20261010-203035-leg-to-wheel-jump-forward-surge/exports/README.md)、[验证结果](experiments/leg/20261010-203035-leg-to-wheel-jump-forward-surge/exports/validation.json) |
| 1012腿转轮零指令对照 | [joint_states.csv](experiments/leg/20261012-151931-leg-to-wheel-no-rope-zero-command/exports/joint_states.csv) | 8195 | [字段说明](experiments/leg/20261012-151931-leg-to-wheel-no-rope-zero-command/exports/README.md)、[验证结果](experiments/leg/20261012-151931-leg-to-wheel-no-rope-zero-command/exports/validation.json) |
| 1012腿转轮主动输入测试 | [joint_states.csv](experiments/leg/20261012-152441-leg-to-wheel-no-rope-forward-input/exports/joint_states.csv) | 4443 | [字段说明](experiments/leg/20261012-152441-leg-to-wheel-no-rope-forward-input/exports/README.md)、[验证结果](experiments/leg/20261012-152441-leg-to-wheel-no-rope-forward-input/exports/validation.json) |
| 1111轮转腿起跳抖动 | [joint_states.csv](experiments/wheel/20261111-163120-wheel-to-leg-takeoff-oscillation/exports/joint_states.csv) | 1410 | [字段说明](experiments/wheel/20261111-163120-wheel-to-leg-takeoff-oscillation/exports/README.md)、[验证结果](experiments/wheel/20261111-163120-wheel-to-leg-takeoff-oscillation/exports/validation.json) |
| 1112-01 154546 零指令轮切足成功及双足站立 | [joint_states.csv](experiments/wheel/20261112-154546-wheel-to-leg-success-zero-command/exports/joint_states.csv) | 1946 | [字段说明](experiments/wheel/20261112-154546-wheel-to-leg-success-zero-command/exports/README.md)、[验证结果](experiments/wheel/20261112-154546-wheel-to-leg-success-zero-command/exports/validation.json) |
| 1112-01 160713 成功往返及电源线脱落倾倒 | [joint_states.csv](experiments/wheel/20261112-160713-roundtrip-success-power-disconnection/exports/joint_states.csv) | 2182 | [字段说明](experiments/wheel/20261112-160713-roundtrip-success-power-disconnection/exports/README.md)、[验证结果](experiments/wheel/20261112-160713-roundtrip-success-power-disconnection/exports/validation.json) |
| 1112-01 162712 双向切换成功 | [joint_states.csv](experiments/wheel/20261112-162712-bidirectional-transition-success/exports/joint_states.csv) | 2098 | [字段说明](experiments/wheel/20261112-162712-bidirectional-transition-success/exports/README.md)、[验证结果](experiments/wheel/20261112-162712-bidirectional-transition-success/exports/validation.json) |

历史场次 CSV 从原 bag 直接解码并与 NPZ 交叉核对；2026-11-12 三场为避免重复解码，复用已有 NPZ 数值，逐值核对 CSV 位模式，并单独读取原 bag 时间与消息头校验。各场具体方法见 validation.json；均不重采样、不插值、不滤波。bag、NPZ 和既有专题 CSV 均保留。[导出脚本](tools/export_joint_states_csv.py)的转换端需要 ROS 2，读取已导出的 CSV 不需要。

2026-10-12 两轮无吊绳干扰腿转轮测试及PD力矩控制解释见[对照总报告](docs/reports/20261012-leg-to-wheel-no-rope/README.md)。PD目标与实际角之差用于生成力矩，不单独作为运动跟踪质量判断；当前参考资源与实测版本证据分开记录。

2026-11-11 轮转腿实测见[完整评估](docs/reports/20261111-wheel-to-leg-takeoff-oscillation/README.md)及[与历史双轮髋抖动的共同机制对照](docs/reports/20261111-wheel-to-leg-takeoff-oscillation/shared-hip-oscillation-review-archive.md)。仅归档163120场次，同日较早准备记录按用户要求未纳入；当前部署资源仅作参考，不冒充测试时版本证据。

## 2026-11-12 归档补充

[1112-01 三场总览](docs/reports/20261112-1112-01-transitions/README.md)：15:46 零指令轮切足成功、16:08 成功往返后电源线脱落倾倒、16:27 双向切换成功。三份 bag 共 6226 帧，均已包含真实 metadata.yaml；16:08 现场故障补充和 16:27 录制关闭后的元数据补充已写入更新版报告，分析时原文仍保留。

## 2026-11-23 无支撑实物测试

- [无支撑足切轮与主跳前连续小跳](experiments/leg/20261123-161150-leg-to-wheel-unsupported-pre-jump/README.md)。全程速度输入为零，足切轮约 3.40 秒，双轮接管后持续约 4.36 秒。现场观察到主跳前连续小跳，遥测可分辨五次踝关节摆动；实际离地次数与跳高未知。
- [无支撑双足行走与机身左倾](experiments/leg/20261123-162458-biped-walking-left-lean/README.md)。四段正向输入期间均出现机器人自身左倾，平均横滚 −3.13°，最大左倾 11.22°。左髋部分时刻内收；左右小腿构型与跟踪差异对机身左倾的贡献见专题分析，足底受力及起因仍待验证。

## 2026-11-30 无支撑实物测试

- [01 版无支撑足切轮](experiments/leg/20261130-144856-leg-to-wheel-release-01/README.md)。成功完成足切轮，随后记录到约 9.08 秒可辨认的双轮姿态。
- [02 版无支撑足切轮](experiments/leg/20261130-150656-leg-to-wheel-release-02/README.md)。成功完成足切轮，随后记录到约 7.70 秒可辨认的双轮姿态。
- [02 版连续双向切换](experiments/leg/20261130-151417-repeated-bidirectional-transitions/README.md)。现场确认重复测试 11 次，遥测辨认 11 次足切轮和 11 次轮切足，最后回到足式。
- [02 版双足行走与左偏](experiments/leg/20261130-152338-biped-walking-left-lean/README.md)。后两段左脚相对抬升约 35、32 mm，右脚均约 72 mm；末段最大左倾 14.69°，约 0.46 秒后左髋内收达 36.0°。

## 2026-12-01 无支撑双足行走实机测试

两轮均使用 20261201-01 release，无吊绳、无人扶持，共 6,189 条消息。

- 第一轮行走中抖动并向左倾倒。现场确认左小腿动作异常后电源线松动，对应反馈连续冻结 1.04 秒。[16:42 场次与原始 bag](experiments/leg/20261201-164235-biped-walking-loose-power-cable/README.md)
- 第二轮收步时机身已向左倾倒，操作者主动按下 GetDown，切换前记录到横滚 −20.12°。[16:55 场次与原始 bag](experiments/leg/20261201-165540-biped-walking-left-fall-getdown/README.md)

[两轮位置 PD 对照](docs/reports/20261201-biped-walking-pd/assessment.md) · [疑似左支撑期的左髋内收与外展力矩](docs/reports/20261201-biped-walking-pd/left-hip-support.md)

## 2026-12-02 无支撑双足行走实机测试

两轮均使用 20261202-01 release，共 7,002 条消息。

- 首次给速前双髋较安静。前进回零后，双髋目标、实测髋速度及机身横滚角速度出现约 7.5 Hz 的振荡，持续约 9.3 秒。[17:08 场次与数据](experiments/leg/20261202-170832-biped-walking-post-stop-hip-oscillation/README.md)
- 首次给速前已有约 5 Hz 的双髋振荡。操作者确认，机器人即将倾倒时主动按下 GetDown，随后出现大幅翻转。[17:13 场次与数据](experiments/leg/20261202-171332-biped-walking-zero-command-hip-oscillation/README.md)

[双髋振荡、位置 PD 与左倾对照报告](docs/reports/20261202-biped-walking-hip-oscillation/assessment.md)

## 2026-12-03 无支撑双足行走实机测试

20261203-01 完成两段前进。现场无明显倾倒，机身抖动并偶有脚内收。首次松杆短时安静后再次起振。[15:40 原始数据、报告与波形](experiments/leg/20261203-154017-biped-walking-hip-oscillation-foot-adduction/README.md)

## 2026-12-04 无支撑双足行走与航向偏差

- 首次前进时转向指令为零，最大左倾 8.08°，机头净左转 8.35°。[16:30，02 版](experiments/leg/20261204-163043-biped-walking-left-lean-heading/README.md)
- 首次前进时转向指令为零，最大左倾 5.54°，机头净左转 11.79°。后续另有一次负向转向输入，该段航向变化 −14.42°。[16:41，01 版](experiments/leg/20261204-164111-biped-walking-left-lean-heading/README.md)
- 首次前进时转向指令为零，最大左倾 7.69°，机头净左转 15.10°。[16:44，02 版](experiments/leg/20261204-164414-biped-walking-left-lean-heading/README.md)

[三轮对照报告](docs/reports/20261204-biped-walking-left-lean-heading/assessment.md) · [首次直行波形](docs/reports/20261204-biped-walking-left-lean-heading/comparison.png)

## 2026-12-05 无支撑双足行走与小碎步

20261205-01 本轮未见明显左倾或脚内收。两段前进均出现浅幅且间隔不均的足高交替，小腿目标快速变化，两次松杆约 3 秒后趋于安静。[17:17 场次与原始数据](experiments/leg/20261205-171740-biped-walking-rapid-shuffling/README.md) · [分析与波形](experiments/leg/20261205-171740-biped-walking-rapid-shuffling/analysis/assessment.md)

## 2026-12-05 晚间双足测试中的起步左倾与左髋内收

20261205-02 无支撑实测。现场观察到向左横移，两次推杆均只有前进指令。首次松杆后左髋内收达到 11.07°，随后机身最深左倾 8.64°。[21:54 场次与数据](experiments/leg/20261205-215406-biped-walking-left-hip-adduction/README.md) · [起步时序分析](experiments/leg/20261205-215406-biped-walking-left-hip-adduction/analysis/assessment.md)

## 2026-12-07 双足实测中的左倾、左偏与机身抖动

20261207-01 无支撑行走。松杆后最深左倾 12.43°，主动 GetDown 前的零指令阶段机头净左转 24.66°，横滚角速度主峰约 9.38 Hz。[10:30 场次与数据](experiments/leg/20261207-103025-biped-walking-left-drift-oscillation/README.md) · [位置 PD 和抖动分析](experiments/leg/20261207-103025-biped-walking-left-drift-oscillation/analysis/assessment.md)

## 2026-12-07 02 版双足实测与站立抖动

松杆后最深左倾 10.99°，零指令站立后段双髋及横滚角速度均有约 9 Hz 的振荡。原始 metadata 为空，场次中另附已校验的重建件。[11:11 场次与数据](experiments/leg/20261207-111102-biped-walking-left-lean-standing-oscillation/README.md) · [分析报告](experiments/leg/20261207-111102-biped-walking-left-lean-standing-oscillation/analysis/assessment.md)

## 2026-12-07 03 版双足实测中的收步左倾和左转

从低速前进开始到结束动作前机头净左转 12.11°，松杆后最深左倾 11.04°，随后站姿趋于平静。[14:18 录制场次](experiments/leg/20261207-141843-biped-walking-left-turn-and-lean/README.md) · [分析报告与波形](experiments/leg/20261207-141843-biped-walking-left-turn-and-lean/analysis/assessment.md)

## 2026-12-08 两轮无支撑双足实机测试

- 推杆期间机头净左转 13.06°，松杆后又左转 16.77°。松杆后 0.30 秒机身最深左倾 10.65°，操作者因左倾严重主动 GetDown。[11:22，20261208-02](experiments/leg/20261208-112233-biped-walking-left-lean-release-02/README.md)
- 推杆前较静，松杆后横滚角速度 RMS 升至 1.27 rad/s，最深左倾 6.68°。操作者因松杆后抖动主动 GetDown。[11:39，20261208-01](experiments/leg/20261208-113916-biped-walking-left-lean-release-01/README.md)

## 2026-12-12 八轮无支撑双足实测

本批共 7 个版本、8 轮测试。四轮在首次推杆前已明显抖动。1209-02 在 15:30 和 15:35 两轮的最深左倾分别为 14.21° 和 8.66°，1201-01 第二次收步达到 16.90°。1209-04、05、06 收步时机身和双髋都出现约 9 Hz 的振荡。[八轮指标、分析报告与原始数据入口](docs/reports/20261212-biped-walking/README.md)

## 2026-12-12 1130-02 左髋与 Roll 补偿对照

四轮无支撑双足实测共 11,779 帧。A 为无补偿对照，B、C 分别将左髋零位补偿设为 +0.5°、+1°，D 仅对策略重力投影施加 Roll −0.5°。D 起步左倾较小，但收步时仍出现 31.00° 左髋内收。[四组对照、原始 bag 与 CSV 入口](docs/reports/20261212-1130-02-hip-roll/README.md)
