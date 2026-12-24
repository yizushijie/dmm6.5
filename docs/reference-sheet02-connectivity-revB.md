# 第02页 REFERENCE — 逐引脚连接与网络定义 Rev B

日期：2026-12-24  
器件：U201 ADR4525BRZ、U202/U203 OPA388IDR  
状态：数据手册核对后的设计基准；尚未录入正式 KiCad 符号/连线，未通过 ERC。

## 1. Rev B 核查结论

- ADR4525BRZ 的 SOIC-8 引脚定义经 ADI Rev.G 数据手册核对，与 Rev A 表格一致：Pin 2=VIN、Pin 4=GND、Pin 6=VOUT、Pin 8=DNC。Pin 8 必须完全不连接。
- ADR4525 输入范围为 3V～15V，+5V_A 供电满足范围要求。
- ADR4525 输出端稳定性要求至少 1.0µF；输入端建议 1µF～10µF，并联 100nF 陶瓷电容以改善电源瞬态/噪声。因此 Rev B 增加 C205=1µF 输入旁路，保留 C201=100nF；C202=1µF 输出电容必须紧贴 U201。
- OPA388 SOIC-8 引脚定义经 TI SBOS777D 核对：1/5/8=NC，2=−IN，3=+IN，4=V−，6=OUT，7=V+。
- ADS1262 外部参考输入为高阻差分输入，TI 要求在外部参考输入引脚之间放置 100nF 旁路电容；本设计保留 C308=100nF C0G，并增加 R203=100kΩ 直接跨接 VREF_2V5 与 AGND_REF，用于低参考监测失效时偏置参考输入。
- VREF_2V5 与 VMID_2V5 仍由两个独立 OPA388 缓冲器驱动，禁止短接。

## 2. 功能架构

U201 输出 2.500V REF_RAW。U202、U203 分别以电压跟随器方式缓冲同一 REF_RAW：

- U202 输出 VREF_2V5：专供 ADS1262 外部参考正端。
- U203 输出 VMID_2V5：专供模拟前端偏置/零点网络。
- 两路标称值相同，但输出端独立，回流路径分开。
- VMID_2V5 是 2.5V 信号共模/偏置，不是电源轨二分之一。
- REF_RAW 仅连接两个运放的高阻输入，不作为系统负载总线。

## 3. U201 ADR4525BRZ（SOIC-8）逐脚

| Pin | 名称 | 网络 | 说明 |
|---:|---|---|---|
| 1 | NIC | NC | 内部不连接，保持不接 |
| 2 | VIN | +5V_A | 输入供电；C201=100nF 与 C205=1µF 到 AGND_REF |
| 3 | NIC | NC | 内部不连接，保持不接 |
| 4 | GND | AGND_REF | 参考源安静地回路 |
| 5 | NIC | NC | 内部不连接，保持不接 |
| 6 | VOUT | REF_RAW | 2.5V 原始基准输出；C202=1µF 到 AGND_REF |
| 7 | NIC | NC | 内部不连接，保持不接 |
| 8 | DNC | No Connect | 严禁连接到任何网络，不铺铜、不走线 |

C201/C205 并联放在 VIN-GND 附近，C202 放在 VOUT-GND 附近。C202 采用低漏电、低介质吸收陶瓷电容；介质与直流偏压下有效容量需核实。不得把 C202 放在长走线末端。

## 4. U202 OPA388IDR — VREF 缓冲

| Pin | 名称 | 网络 |
|---:|---|---|
| 1 | NC | NC |
| 2 | −IN | VREF_2V5 |
| 3 | +IN | REF_RAW |
| 4 | V− | AGND_REF |
| 5 | NC | NC |
| 6 | OUT | VREF_2V5 |
| 7 | V+ | +5V_A |
| 8 | NC | NC |

Pin 6 与 pin 2 直接反馈构成跟随器；pin 3 接 REF_RAW。C203=100nF 从 +5V_A 到 AGND_REF，贴近 pin 7/4。U202 输出经短走线送至 ADS1262 U301 pin 21 AIN0/REFP1。不得将大容量电容直接挂在运放输出端，ADC 端 C308 的驱动稳定性必须通过实测确认；如振铃或过冲，评估输出隔离电阻 R202（默认 0Ω/DNP 调试位），同时检查参考动态误差。

## 5. U203 OPA388IDR — VMID 缓冲

| Pin | 名称 | 网络 |
|---:|---|---|
| 1 | NC | NC |
| 2 | −IN | VMID_2V5 |
| 3 | +IN | REF_RAW |
| 4 | V− | AGND |
| 5 | NC | NC |
| 6 | OUT | VMID_2V5 |
| 7 | V+ | +5V_A |
| 8 | NC | NC |

Pin 6 与 pin 2 直接反馈构成跟随器；pin 3 接 REF_RAW。C204=100nF 从 +5V_A 到 AGND，贴近 pin 7/4。VMID_2V5 送 DCV 零点/偏置网络、DCI 放大器 REF 端及 ADC_IN_N 偏置网络。VMID 的负载回流不得穿过 AGND_REF 的基准源地回路。

## 6. ADS1262 外部参考接口

- U301 pin 21 AIN0/REFP1 = VREF_2V5。
- U301 pin 22 AIN1/REFN1 = AGND_REF。
- C308=100nF C0G，直接跨 U301 pin 21 与 pin 22，回路最短。
- R203=100kΩ，直接跨 VREF_2V5 与 AGND_REF，靠近 ADC 参考引脚，用于参考丢失时将输入端偏置到安全的近零差分状态；其正常负载约 25µA。
- 固件 REFMUX 必须选择 REFP1/REFN1，REFREV=0。确认 ADC1 外部参考正负输入选择寄存器值与此连线一致。
- ADC 参考输入是高阻但存在动态参考电流；源阻抗会造成加载误差。U202 缓冲器的输出阻抗、R202 是否装配、C308 的瞬态响应必须通过实测验证。
- ADS1262 REFOUT 是 ADC 内部基准输出，不是外部基准输入。外部参考来自 AIN0/AIN1。

## 7. 网络使用规则

- REF_RAW 只驱动 U202/U203 的 +IN。
- VREF_2V5 只服务 ADC 外部参考、参考测试点和 R203/C308 网络。
- VMID_2V5 服务模拟偏置/零点网络，不得与 VREF_2V5 短接。
- AGND_REF 在 ADC 参考负端附近接入模拟地参考平面；不得让继电器线圈、TFT 背光、数字接口回流流经参考源与 ADC 参考旁路回路。
- 不将 AGND_REF 与 DGND 通过细长走线串接；地平面应连续，按回流路径和噪声源分区管理。

## 8. 精度与验证

ADR4525B 级的初始输出误差最大值为 ±0.02%（±200ppm），温度系数最大 2ppm/°C（−40°C～+125°C，box method）。因此：
1. 100ppm 是整机校准后的目标，不是基准源初始精度直接保证值。
2. 需记录基准源初始误差、温漂、长期漂移、热迟滞、焊接热影响和电路板温度梯度。
3. 整机至少进行多点 DCV/DCI 校准，并在目标温度范围内复测；不能只做单点零点校准。
4. 需实测 +5V_A 上电稳定、REF_RAW 启动时间、VREF_2V5/VMID_2V5 噪声、负载瞬态、OPA388 输出稳定性和 ADC 参考动态误差。
5. 100ppm 预算还必须纳入 ADC 增益/偏置/INL、分压比、分流器温漂、继电器热电势、漏电和保护网络误差。

## 9. PCB 布局

- U201 与 C201/C205/C202 紧凑布置，REF_RAW 不穿越开关电源、继电器或 TFT 数字区。
- U202 靠近 ADC 参考输入；C308/R203 紧靠 U301 pin21/pin22。
- U202/U203 反馈从 OUT 直接回 −IN，避免与负载输出线长距离并行。
- U202、U203 的电源去耦分别就近放置。
- 参考源与高阻输入区域避免助焊剂残留、潮气、污染和指纹；高阻区域采用清洁工艺及必要的 guard。
- 不在基准源下方布置高电流脉冲回路或开关节点。

## 10. 采购与设计状态

| Ref | Part | Package | Status |
|---|---|---|---|
| U201 | ADR4525BRZ | SOIC-8 | 型号确定；供电/电容按 Rev B |
| U202/U203 | OPA388IDR | SOIC-8 | 型号确定；稳定性与负载待实测 |
| C201 | 100nF X7R | 0603 | 输入高频旁路 |
| C205 | 1µF X7R | 0805 | 输入储能/瞬态旁路 |
| C202 | 1µF | 0805 | ADR4525 必需输出电容 |
| C203/C204 | 100nF X7R | 0603 | 两路 OPA388 去耦 |
| C308 | 100nF C0G | 0603 | ADC 外部参考差分旁路 |
| R202 | 0Ω，预留改值 | 0603 | VREF 输出隔离调试位，默认 0Ω/DNP按布局选择 |
| R203 | 100kΩ 0.1% | 0603 | ADC 外部参考输入差分泄放/监测偏置 |

所有电容的有效容量、耐压、介质和封装最终需按供应商偏压曲线核实。器件符号与封装的 Pin 1 方向必须复核。

## 11. 数据手册依据

- Analog Devices, ADR4520/ADR4525/ADR4530/ADR4533/ADR4540/ADR4550, Rev. G: https://www.analog.com/media/en/technical-documentation/data-sheets/adr4520_4525_4530_4533_4540_4550.pdf
  - Pin configuration: Figure 1 / Table 9
  - Input/output capacitors: Applications Information, Input and Output Capacitors
  - ADR4525 input range, initial error, temperature coefficient: specifications
- Texas Instruments, OPA388/OPA2388/OPA4388, SBOS777D: https://www.ti.com/lit/ds/symlink/opa388.pdf
  - Pin configuration: Figure 5-2
  - Supply range and capacitive-load response: Sections 6 and 6.8
- Texas Instruments, ADS1262/ADS1263, SBAS661C: https://www.ti.com/lit/ds/symlink/ads1262.pdf
  - External reference inputs and 100nF differential bypass: Section 9.3.8


## Schematic conversion Rev A reconciliation

- U202 output/feedback use `VREF_BUF_RAW`; R202 (0Ω tuning/isolation position) connects this buffer output to the `VREF_2V5` ADC reference bus.
- `AGND_REF` and other return labels are unified to the common `GND` electrical net in the schematic; precision routing/guarding remains a PCB layout requirement.
