# 第02页 REFERENCE — 逐引脚连接与网络定义 Rev A

日期：2026-12-23  
器件：U201 ADR4525BRZ、U202/U203 OPA388IDR  
状态：逐引脚设计基准；尚未录入正式 KiCad 符号/连线，未通过 ERC。

## 1. 功能架构

U201 提供 2.500V 精密基准原始输出 REF_RAW。U202、U203 分别以电压跟随器方式缓冲同一 REF_RAW：

- U202 输出 VREF_2V5：专供 ADS1262 外部参考正端以及参考监测点。
- U203 输出 VMID_2V5：专供 DCV/DCI 模拟前端的信号共模/零点网络。
- 两路电压标称值相同，但输出端保持独立，不可将 VREF_2V5 与 VMID_2V5 直接短接。
- 两个缓冲器的输入都来自 REF_RAW；不使用分压产生 1.25V 中点。这里的 VMID_2V5 是 2.5V 信号偏置电源，不是电源轨的二分之一。

## 2. U201 ADR4525BRZ（SOIC-8）逐脚

| Pin | 名称 | 网络 | 说明 |
|---:|---|---|---|
| 1 | NIC | NC | 不内部连接，焊盘按封装建议处理 |
| 2 | VIN | +5V_A | 输入供电；输入端就近 C201=100nF 到 AGND |
| 3 | NIC | NC | 不内部连接 |
| 4 | GND | AGND_REF | 参考源安静地回路，单点并入 AGND |
| 5 | NIC | NC | 不内部连接 |
| 6 | VOUT | REF_RAW | 2.5V 原始参考输出；就近 C202=1µF 到 AGND_REF |
| 7 | NIC | NC | 不内部连接 |
| 8 | DNC | No Connect | 严禁连接到任何网络，不铺铜、不走线 |

U201 输入供电 +5V_A 必须满足 ADR4525 的输入电压范围；+5V_A 经过低噪声 LDO，禁止直接使用有明显开关纹波的 +5V_AUX。C201/C202 的介质、容值和稳定性按 ADR4525 数据手册推荐值最终核实。

## 3. U202 OPA388IDR — VREF 缓冲

OPA388 D 封装 SOIC-8：

| Pin | 名称 | 网络 |
|---:|---|---|
| 1 | NC | NC |
| 2 | −IN | VREF_2V5 |
| 3 | +IN | REF_RAW |
| 4 | V− | AGND |
| 5 | NC | NC |
| 6 | OUT | VREF_2V5 |
| 7 | V+ | +5V_A |
| 8 | NC | NC |

连接方式：pin 6 与 pin 2 短接形成跟随器；pin 3 接 REF_RAW。U202 供电脚 pin 7 对 pin 4 放置 C203=100nF，尽量贴近器件。VREF_2V5 设置 TP202 测试点，测试点支路不应形成长支线。

## 4. U203 OPA388IDR — VMID 缓冲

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

连接方式：pin 6 与 pin 2 短接形成跟随器；pin 3 接 REF_RAW。U203 供电脚 pin 7 对 pin 4 放置 C204=100nF。VMID_2V5 设置 TP203 测试点。

## 5. 网络关系与使用规则

- REF_RAW 只作为 U202/U203 的高阻输入源，不作为大负载分配总线。
- VREF_2V5 → ADS1262 U301 pin 21（AIN0/REFP1）。
- AGND_REF → ADS1262 U301 pin 22（AIN1/REFN1）。
- C308=100nF 直接跨 U301 pin21/pin22，不能把它接成 VREF 到数字地的普通旁路。
- VMID_2V5 → U301 AIN7 测量负端的前端偏置网络、DCV 零点/偏置网络、INA190 REF pin 3。
- VREF_2V5 与 VMID_2V5 虽同为约2.5V，但必须保留各自独立的缓冲输出和回流路径。
- 不允许把继电器线圈、TFT 背光、数字接口回流引入 AGND_REF。

## 6. 负载与精度检查

1. 核对 ADR4525 输出端负载电流、输出电容和启动时间；U202/U203 输入偏置电流本身很小，但 REF_RAW 节点仍应保持短而干净。
2. OPA388 供电为 +5V_A / AGND。验证输出在实际电容负载和 ADC 参考瞬态电流下无振荡；如需隔离电阻，必须结合稳定性测试确定阻值和位置。
3. VREF_2V5 的温漂、初始误差、长期漂移、缓冲器失调/漂移、PCB 热梯度均进入 100ppm 误差预算。
4. ADR4525BRZ 的初始精度等级不能单独保证整机 100ppm；必须进行整机多点校准和温度验证。
5. VMID_2V5 的误差会影响输入共模和偏置，但在差分测量链中是否完全抵消取决于前端拓扑、输入共模范围和电阻比匹配，不能仅凭“同源”假设零误差。

## 7. 推荐布局

- U201、C201、C202 紧凑布置，REF_RAW 走线短，避免穿越继电器/数字区。
- U202/U203 各自靠近其负载区域，VREF_2V5 走线避开 VMID_2V5 的大电流/脉冲回流。
- AGND_REF 采用安静回流路径接入模拟地；保持完整参考平面，避免在 ADC/基准下方切割地平面。
- U202/U203 反馈线从输出脚直接回到反相输入脚，不与负载输出线共用长段。
- C203/C204 去耦电容靠近各自电源脚。

## 8. 采购/封装核对

- U201：ADR4525BRZ，SOIC-8；pin 8 为 DNC，必须保持完全不连接。
- U202/U203：OPA388IDR，SOIC-8；pin 1/5/8 为 NC，pin 2/3/4/6/7 按表连接。
- KiCad 符号必须明确标注 SOIC-8 顶视编号，并检查 pin 1 方向与 footprint 一致。

## 9. 数据手册依据

- Analog Devices, ADR4520/ADR4525/ADR4530/ADR4533/ADR4540/ADR4550 datasheet, Rev. G: https://www.analog.com/media/en/technical-documentation/data-sheets/adr4520_4525_4530_4533_4540_4550.pdf
- Texas Instruments, OPA388 datasheet SBOS777D: https://www.ti.com/lit/ds/symlink/opa388.pdf
