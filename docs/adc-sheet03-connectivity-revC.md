# ADS1262 第03页电气连接审查 — Rev C

日期：2026-12-24  
器件：U301 ADS1262IPWR，TSSOP-28  
依据：TI ADS1262/ADS1263 数据手册 SBAS661C，图6-1、表6-1、§9.3.8、§10.3、§12。

> 本文件是供正式 KiCad 原理图录入的逐引脚连接基准，不代表 KiCad 图纸已完成或 ERC 已通过。

## 1. 本轮核查结论与修订

1. U301 pin 21/22 分别为 AIN0/AIN1，同时也是 ADC1 外部参考 REFP1/REFN1 输入。将 ADR4525 缓冲后的 VREF_2V5 接 pin 21、AGND_REF 接 pin 22，配置 ADC1 REFMUX 选择 REFP1/REFN1。**因此 AIN0/AIN1 不再作为普通测量输入使用。**
2. U301 pin 8 REFOUT 是内部 2.5 V 基准缓冲输出，不是外部基准输入。外部参考仍然从 AIN0/AIN1 进入。
3. 为避免未用模拟输入悬空，本版采用内部基准保持使能的方案：REFOUT(pin 8) 接 C302=1µF 到 AVSS，并接 AIN8(pin 1)、AIN9(pin 2)、AINCOM(pin 3) 及 AIN2–AIN5(pin 23–26) 作为未用模拟输入的中点偏置。ADC1 的转换参考仍选外部 REFP1/REFN1。固件必须保持 INTREF=1，并在内部基准启动稳定后才开始转换。该并用方案在整机噪声测试前仍属设计选择，若测得 REFOUT 噪声耦合，可改为单独低噪声偏置源并重新审查。
4. AIN6/AIN7 分别作为测量差分输入正/负端：AIN6(pin 27)=ADC_IN_P，AIN7(pin 28)=ADC_IN_N。DCV/DCI 通过互斥继电器送入 ADC_IN_P；ADC_IN_N 以 VMID_2V5 为基准。不得将 AIN7 直接接 AGND，否则与前端 0–5 V 中点偏置架构不符。
5. TI 的典型串行连接图建议 SPI 线串联小阻值电阻；本设计预留 R301–R304=47Ω，靠近 MCU/ADC 端择一布局，最终按波形确认是否装配。

## 2. U301 逐引脚网络表

| Pin | Symbol pin | Net | 连接说明 |
|---:|---|---|---|
| 1 | AIN8 | REFOUT_2V5_ADC | 接 pin 8 REFOUT，未用模拟输入偏置 |
| 2 | AIN9 | REFOUT_2V5_ADC | 接 pin 8 REFOUT，未用模拟输入偏置 |
| 3 | AINCOM | REFOUT_2V5_ADC | 接 pin 8 REFOUT，未用模拟输入/共模脚偏置 |
| 4 | CAPP | ADC_PGA_CAP_P | C301=4.7nF C0G 接 pin 5 |
| 5 | CAPN | ADC_PGA_CAP_N | C301=4.7nF C0G 接 pin 4 |
| 6 | AVDD | +5V_A | C303=100nF、C304=1µF 到 AGND，紧贴供电脚 |
| 7 | AVSS | AGND | 模拟地参考 |
| 8 | REFOUT | REFOUT_2V5_ADC | C302=1µF 到 AVSS；接 pin 1/2/3 |
| 9 | START | ADC_START | MCU PB1；R305=100k 下拉到 DGND，确保复位期间停止态 |
| 10 | CS | ADC_CS_N | MCU PA4；R306=10k 上拉到 +3V3_D |
| 11 | SCLK | ADC_SCLK | MCU PA5，经 R301=47Ω 预留串联 |
| 12 | DIN | ADC_MOSI | MCU PA7，经 R302=47Ω 预留串联 |
| 13 | DOUT/DRDY | ADC_MISO | MCU PA6，经 R303=47Ω 预留串联 |
| 14 | DRDY | ADC_DRDY_N | MCU PB0 中断输入，经 R304=47Ω 预留串联；必要时加弱上拉 |
| 15 | XTAL1/CLKIN | DGND | 使用内部振荡器时直接接 DGND |
| 16 | XTAL2 | NC | 内部振荡器模式悬空 |
| 17 | BYPASS | ADC_BYPASS | C305=1µF 到 DGND，紧贴 pin 17 |
| 18 | DGND | DGND | 数字地 |
| 19 | DVDD | +3V3_D | C306=100nF、C307=1µF 到 DGND，紧贴供电脚 |
| 20 | RESET/PWDN | ADC_RESET_N | MCU PA8；R307=10k 上拉到 +3V3_D，复位时保持高 |
| 21 | AIN0 / REFP1 | VREF_2V5 | 外部参考正端；配置 REFMUX.P=REFP1 |
| 22 | AIN1 / REFN1 | AGND_REF | 外部参考负端；配置 REFMUX.N=REFN1 |
| 23 | AIN2 | REFOUT_2V5_ADC | 未用模拟输入偏置到中点，降低输入漏电 |
| 24 | AIN3 | REFOUT_2V5_ADC | 未用模拟输入偏置到中点，降低输入漏电 |
| 25 | AIN4 | REFOUT_2V5_ADC | 未用模拟输入偏置到中点，降低输入漏电 |
| 26 | AIN5 | REFOUT_2V5_ADC | 未用模拟输入偏置到中点，降低输入漏电 |
| 27 | AIN6 | ADC_IN_P | 通过 K612 互斥路径选择 DCV_OUT 或 CURRENT_AMP_OUT |
| 28 | AIN7 | ADC_IN_N | 接 VMID_2V5 的低噪声参考回路；与 ADC_IN_P 构成差分输入 |

## 3. 外部参考网络

- U201 ADR4525BRZ → U202 OPA388 缓冲 → VREF_2V5 → U301 pin 21 AIN0/REFP1。
- U201/U203 独立缓冲生成 VMID_2V5；VMID 不得与 VREF_2V5 短接。
- C308=100nF C0G/低介质吸收电容直接跨 AIN0(pin21) 与 AIN1(pin22)，回路最短。R203=100kΩ 跨接 VREF_2V5 与 AGND_REF，靠近参考引脚，按 TI 低参考监测建议提供差分泄放路径。
- AGND_REF 在参考负端附近单点汇入模拟地回流；不得让继电器线圈或 TFT 背光电流流经此处。
- 参考源输出阻抗、瞬态驱动能力和 C308 稳定性需按 ADR4525/OPA388 数据手册及实测确认。

## 4. 电源、地与去耦

- AVDD=+5V_A，AVSS=AGND；DVDD=+3V3_D，DGND=DGND。
- 系统为单电源工作，AVSS 与 DGND 在 ADC 附近按总体地规划低阻连接；不要把模拟地与数字地割裂成没有连续回流路径的孤岛。
- 每个电源脚的 100nF 去耦应尽量贴近引脚，电容地端使用最短过孔/回路；1µF bulk 紧邻。
- C301 4.7nF C0G 跨 CAPP/CAPN；C305 1µF 接 BYPASS/DGND。
- REFOUT 的 C302 只有在 INTREF=1 时必需；本版选择 INTREF=1 以提供未用模拟输入的静态偏置。

## 5. 固件初始化要求（初始建议）

1. MCU 上电后保持 ADC_RESET_N 为低至少满足数据手册复位时序，再释放为高。
2. 初始化 SPI，CS 默认高；START 维持低，先配置寄存器。
3. POWER.INTREF=1，使能内部参考缓冲，等待内部参考稳定时间。
4. REFMUX 选择 ADC1 外部 REFP1/REFN1（AIN0/AIN1），REFREV=0。
5. PGA 初始旁路/增益设置按前端 0.5–4.5V 输出范围确定；本机优先验证 PGA=1。
6. 配置数据率、数字滤波器、DRDY 模式和校准寄存器；读取寄存器回读校验。
7. START 拉高或按选定转换模式启动；每次量程/继电器切换后等待模拟前端稳定，再丢弃滤波器建立期数据。
8. DRDY(pin14) 是独立数据就绪输出；DOUT/DRDY(pin13) 仍承担 SPI MISO。两脚不要在原理图上直接短接。

注意：用户测得 DRDY 相邻下降沿间隔 250ms，只能说明该测量状态下 DRDY 事件周期约 4Hz。必须同时记录 START、DRDY、CS、SCLK 和寄存器配置，才能确定是连续转换、单次转换还是 MCU 触发节奏造成的 250ms。

## 6. 版图规则

- U301、C301、C302、C305、C308 组成紧凑模拟核心区。
- VREF_2V5、AGND_REF、AIN6/AIN7 差分输入避免与 SCLK、TFT SPI、继电器线圈走线并行。
- AIN6/AIN7 差分走线等长不是硬性高速要求，但应相邻、短、对称，避免大面积环路。
- ADC 输入保护串联电阻放在输入侧，钳位器件漏电必须纳入 100ppm/高阻设计误差预算。
- DGND/AGND采用连续参考平面和功能分区控制回流；不要在 ADC 下方开槽切断信号回流。

## 7. 仍需关闭的项目

- 确认 REFOUT 同时偏置 AIN8/AIN9/AINCOM 后的噪声和启动稳定性；必要时改为单独低噪声偏置。
- AIN2–AIN5 已按 TI 未用输入建议接入 REFOUT_2V5_ADC 中点偏置；仍需实测确认该节点噪声和漏电。
- 核查 ADS1262 数据率、滤波器、START 模式和 DRDY 4Hz 实测现象。
- 将本连接表录入 KiCad 符号/连线，导出 netlist，与此表逐项 diff，再执行 ERC。
- 所有模拟输入的保护电阻/钳位和 ADC 绝对最大额定值须在故障分析后冻结。

## 8. 参考资料

- TI, ADS1262/ADS1263 datasheet SBAS661C: https://www.ti.com/lit/ds/symlink/ads1262.pdf
  - Figure 6-1 / Table 6-1: TSSOP-28 pin map
  - §9.3.8: ADC1 internal/external reference
  - §10.3: typical application and serial interface
  - §12: PCB layout example; unused inputs tie to REFOUT for lowest leakage current


## Rev C 修订记录（2026-12-24）

1. 根据 TI ADS1262/ADS1263 SBAS661C §10.1.7 与 §12 的未用输入建议，将 AIN2–AIN5(pin 23–26) 从 NC 改接 REFOUT_2V5_ADC（内部 2.5V REFOUT 中点偏置），降低未用输入漏电。AIN8/AIN9/AINCOM 同样由 REFOUT 偏置。
2. 与 REFERENCE Rev B 对齐：C308=100nF 跨 AIN0/AIN1；增加 R203=100kΩ 跨 VREF_2V5/AGND_REF，满足低参考监测的外部偏置建议。
3. VREF_2V5 仍是外部 ADC1 转换参考；REFOUT_2V5_ADC 仅用于未用输入中点偏置，二者功能不同，禁止直接短接。
4. AIN2–AIN5 不得被误用于外部参考2/3或测量通道，固件应将对应 IDAC/GPIO 功能关闭。
5. 本版仍是逐引脚设计基准，正式 KiCad 符号、导线、ERC 与 netlist diff 尚未完成。


## Schematic conversion Rev A reconciliation

- ADS1262 AIN6 receives `ADC_IN_P` through R903; AIN7 receives `ADC_IN_N` through R904 from `VMID_2V5`. R903/R904 are DNP pending input settling/noise verification.
- All analog/digital ground pins share the common `GND` electrical net; use controlled return routing in the PCB.
