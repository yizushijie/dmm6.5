# 第04页 DCV_INPUT — 逐引脚连接与数值设计 Rev C

日期：2026-12-23。目标：±200mV、±2V、±20V、±100V、±200V；输入阻抗标称10MΩ；精度目标100ppm（待整机验证）。

> 本文是KiCad录图用电气连接规范，不是已完成的KiCad原理图，也未通过ERC。±200V仅限具备限能保护的实验室直流测量，禁止用于市电，未声明CAT等级。

## 1. 信号链
J1001 DCV_HI/DCV_LO → 输入保护（器件待选）→ 固定1GΩ分压串及抽头继电器K601–K604 → U401 ADA4530-1高阻缓冲 → U402 AD8628增益/偏置 → DCV_OUT → K612 → ADC_IN_P。

另一路：VMID_2V5 → 四组VZERO分压 → K605–K608 one-hot选择 → U403 AD8628跟随器 → U402 +IN偏置支路。DCV_LO本版接AGND_DCV（单点并入AGND），因此DCV不隔离、不浮地。

## 2. 1GΩ固定分压串
分压串从DCV_HI_DIV到VMID_2V5，标称总阻值1.000GΩ：

| Ref | 阻值 | 数量 | 连接 |
|---|---:|---:|---|
| R401A–R401F | 100MΩ | 6 | DCV_HI_DIV到TAP_600M |
| R402A–R402D | 80MΩ | 4 | TAP_600M到TAP_920M |
| R403A–R403D | 16MΩ | 4 | TAP_920M到TAP_984M |
| R404 | 8MΩ | 1 | TAP_984M到TAP_992M |
| R405 | 8MΩ | 1 | TAP_992M到VMID_2V5 |

| Tap | 对DCV_HI_DIV上段电阻 | 对VMID_2V5下段电阻 | 选择继电器 |
|---|---:|---:|---|
| TAP_600M | 600MΩ | 400MΩ | K601 |
| TAP_920M | 920MΩ | 80MΩ | K602 |
| TAP_984M | 984MΩ | 16MΩ | K603 |
| TAP_992M | 992MΩ | 8MΩ | K604 |

K601–K604常开触点一端分别接对应TAP，另一端并接DCV_DIV_OUT（U401 pin1）。必须one-hot，禁止两个抽头同时接通。±200mV和±2V共用TAP_600M；±20V使用TAP_920M；±100V使用TAP_984M；±200V使用TAP_992M。

分压关系：K=RB/1GΩ；Vtap=VMID+K×(VIN−VMID)。

## 3. 10MΩ输入阻抗网络（Rev C已计入保护串阻）
保护页 Rev A 的 R901A–R901J 当前预留为 10×1kΩ，总串联电阻约 10kΩ，位于 J1001.DCV_HI 与 DCV_HI_DIV 之间。该电阻不能忽略在端子输入阻抗计算之外。

为使外部端子看到的标称输入阻抗约为 10MΩ，R410A–R410J 与 R411 跨 DCV_HI_DIV / DCV_LO 的总值改为 10.0909MΩ：10×1MΩ + 90.9kΩ。该支路与 1.000GΩ 分压串（DCV_HI_DIV 至 VMID_2V5，按小信号等效回路计）并联，再与前端 10kΩ保护串阻相加：

\[R_{IN}=10kΩ+(10.0909MΩ\parallel1.000GΩ)=10.000091MΩ\]

名义值误差约 +9ppm。90.9kΩ可由精密电阻实现；10×1MΩ需使用有足够连续工作电压、TCR、VCR、脉冲额定和长期稳定性规格的高压电阻。200V输入时R410支路功耗约 3.96mW，单只1MΩ约20V/0.40mW（近似值）。

**边界条件：**上述数值假定 R901A–R901J 总值为10kΩ且 F901 为DNP；若保险丝装配、保护串阻改变或额外保护器件存在串联电阻，必须把其最大/最小阻值纳入端子输入阻抗重新求解。保护器件、继电器和PCB表面漏电会形成并联误差，最终需实测每个量程的端子输入阻抗。

## 4. U401 ADA4530-1ARZ（SOIC-8）逐脚

| Pin | 名称 | 网络 | 连接 |
|---:|---|---|---|
| 1 | +IN | DCV_DIV_OUT | K601–K604抽头公共输出 |
| 2 | GRD | GUARD | 驱动保护环/保护面，不接AGND |
| 3 | IC | AGND | 接pin4的V−；数据手册允许接V−或悬空 |
| 4 | V− | AGND | 单电源负端 |
| 5 | V+ | +12V_AFE | 受保护+12V模拟供电 |
| 6 | OUT | DCV_BUF | 缓冲输出 |
| 7 | GRD | GUARD | 与pin2同一guard网络 |
| 8 | −IN | DCV_BUF | 与pin6短接，电压跟随器反馈 |

C401=100nF、C402=1µF，从+12V_AFE到AGND，贴近pin5/4。ADA4530-1工作电源范围4.5–16V；输入共模范围V−至V+−1.5V。+12V_AFE时允许输入约0–10.5V，当前抽头范围0.70–4.08V满足要求。pin3必须接V−或悬空。pin2/7是内部guard buffer输出，不能接地。故障时输入脚不得超过电源轨约0.3V，输入保护须限制故障电流。

## 5. U403 AD8628ARZ（SOIC-8）— VZERO缓冲

| Pin | 名称 | 网络 |
|---:|---|---|
| 1 | NC | NC |
| 2 | −IN | VZERO_BUF（接pin6） |
| 3 | +IN | VZERO_SEL（K605–K608公共节点） |
| 4 | V− | AGND |
| 5 | NC | NC |
| 6 | OUT | VZERO_BUF |
| 7 | V+ | +5V_A |
| 8 | NC | NC |

C403=100nF从pin7到pin4。K605–K608各自常开触点一端接对应VZERO分压节点，另一端并接VZERO_SEL；必须one-hot。U403跟随器隔离VZERO分压器与U402负载。

## 6. VZERO分压与继电器选择
每组上电阻从VMID_2V5接到VZERO_x，下电阻从VZERO_x接AGND：

| Range group | Rtop | Rbottom | VZERO | K |
|---|---:|---:|---:|---|
| ±200mV / ±2V | 40kΩ | 60kΩ | 1.500V | K605 |
| ±20V | 8kΩ | 92kΩ | 2.300V | K606 |
| ±100V | 1.6kΩ | 98.4kΩ | 2.460V | K607 |
| ±200V | 800Ω | 99.2kΩ | 2.480V | K608 |

每组总阻值100kΩ。建议使用匹配薄膜电阻网络或经测量配对的低温漂电阻；分压比纳入校准。

## 7. U402 AD8628ARZ（SOIC-8）— 增益/偏置放大

| Pin | 名称 | 网络 | 连接 |
|---:|---|---|---|
| 1 | NC | NC | 不连接 |
| 2 | −IN | SUM_N | R1从VZERO_BUF接入；Rf从DCV_OUT反馈 |
| 3 | +IN | SUM_P | R3从DCV_BUF接入；R4从VMID_2V5接入 |
| 4 | V− | AGND | 单电源负端 |
| 5 | NC | NC | 不连接 |
| 6 | OUT | DCV_OUT | 输出，经K612选择到ADC_IN_P |
| 7 | V+ | +5V_A | 单电源正端 |
| 8 | NC | NC | 不连接 |

C404=100nF从pin7到pin4，贴近U402。差分/电平移位条件：Rf/R1=R4/R3=G；当比值匹配时，DCV_OUT=VMID_2V5+G×(DCV_BUF−VZERO_BUF)。

R1=R3=10kΩ；每个量程的Rf与R4成对匹配：

| Range | G | Rf | R4 |
|---|---:|---:|---:|
| ±200mV | 25 | 250kΩ | 250kΩ |
| ±2V | 2.5 | 25kΩ | 25kΩ |
| ±20V | 1.25 | 12.5kΩ | 12.5kΩ |
| ±100V | 1.25 | 12.5kΩ | 12.5kΩ |
| ±200V | 1.25 | 12.5kΩ | 12.5kΩ |

K609–K611负责三档增益，使用DPST/DPDT触点同步切换Rf与R4对应支路。实际触点拓扑须按选定继电器datasheet落实；本表定义功能，不代表已选定触点脚号。U402输出目标0.5–4.5V，零输入约2.5V。

## 8. K612 ADC模式选择
K612是DCV/DCI物理互斥选择器：DCV模式DCV_OUT→ADC_IN_P；DCI模式CURRENT_AMP_OUT→ADC_IN_P。ADC_IN_N由VMID_2V5的低噪声测量参考网络提供。必须break-before-make；切换期间停ADC、断开输入、改变模式、等待模拟稳定，再接通并丢弃滤波建立期样本。

## 9. 误差与校准
100ppm是整机目标，不是当前电阻网络保证值。优先使用匹配比值网络/同批低温漂器件；独立0.1%电阻不能自动满足100ppm。每档至少校准零点、负/正半量程、负/正满量程，并验证中间点。还需测量输入阻抗、极性对称性、继电器热电势、湿度漏电、温度漂移和过载恢复。

ADA4530-1低偏置优势无法消除PCB表面漏电。高阻区应guard ring/guard plane、严格清洗并控制湿度。Guard是缓冲后的输入共模电压，不是AGND。

## 10. 未冻结项目
1. 高压输入保险丝、限能串联电阻、瞬态保护与其对10MΩ输入阻抗的影响。
2. 1GΩ电阻串与10.0909MΩ链的具体MPN、额定工作电压、VCR、TCR、脉冲能力。
3. K601–K608低漏电继电器具体MPN、绝缘电阻、热电势、触点脚号。
4. K609–K611的DPST/DPDT触点真值表与线圈驱动。
5. U401 +12V_AFE上电/掉电期间的输入保护和失效状态。
6. PCB高压间距、污染等级、外壳、连接器、保险丝协调。
7. KiCad符号/封装、实际网络表、ERC/DRC与样机测试。

## 11. 数据手册
- ADI ADA4530-1 Rev.D: https://www.analog.com/media/en/technical-documentation/data-sheets/ada4530-1.pdf
- ADI AD8628 Rev.M: https://www.analog.com/media/en/technical-documentation/data-sheets/AD8628_29_30.pdf


## Rev C 修订记录（2026-12-24）

- 发现并修正输入阻抗计算边界：外部输入端到 DCV_HI_DIV 之间的 R901A–R901J 10kΩ 串联保护链必须计入端子输入阻抗。
- R410 网络由原 10.101MΩ 调整为 10.0909MΩ（10×1MΩ + 90.9kΩ）。在 1GΩ 分压支路并联后再串联 10kΩ 保护链，标称端子输入阻抗约 10.000091MΩ。
- 10kΩ 保护链造成的输入电压降必须纳入各档传递函数和整机多点校准；不可只用抽头空载比例作为端子到 ADC 的完整比例。
- 此修订只修正标称阻抗计算，不代表已验证保护能量、实际漏电、湿度影响或 100ppm 精度。


## Schematic conversion Rev A reconciliation

- VZERO divider taps now connect directly to K605_NO through K608_NO; each relay common joins `VZERO_SEL` and U403 input.
- DCV_LO is electrically tied to common `GND` (the former `AGND_DCV` label is retired); J1001 pin 2 is the grounded low terminal.
- U401 analog supply is `+12V_AFE`.
