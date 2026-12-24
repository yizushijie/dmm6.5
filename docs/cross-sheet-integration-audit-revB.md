# Precision DMM 6.5 — 十页设计文件跨页整合审查 Rev B

日期：2026-12-24  
分支：main  
目标：统一第01～10页逐引脚设计规范、网络名称、接口编号和 BOM。  
状态：十页设计规范均已建立；跨页审查完成本轮一致性修订。正式 KiCad 元件符号/导线、ERC、PCB、DRC 与 PDF 仍未完成。

## 1. 十页设计文件索引

| 页码 | 功能页 | 当前设计文件 | 设计状态 |
|---:|---|---|---|
| 01 | POWER | `docs/power-sheet01-connectivity-revB.md` | Rev B；电源树和关键稳压器逐脚定义已整理，负载/热验证待做 |
| 02 | REFERENCE | `docs/reference-sheet02-connectivity-revB.md` | Rev B；ADR4525/OPA388引脚及电容、ADC参考接口已核对 |
| 03 | ADC | `docs/adc-sheet03-connectivity-revC.md` | Rev C；ADS1262逐脚、外部参考和未用输入偏置已修正 |
| 04 | DCV_INPUT | `docs/dcv-sheet04-connectivity-revC.md` | Rev C；端子输入阻抗已计入保护串阻，分压/增益路径已定义 |
| 05 | DCI_INPUT | `docs/dci-sheet05-connectivity-revC.md` | Rev C；五档分流器、INA190、Kelvin路径与非锁存继电器已对齐 |
| 06 | RANGE_SWITCH | `docs/range-switch-sheet06-connectivity-revC.md` and `docs/relay-contact-truth-table-revC.md` | Rev C；17路继电器控制、驱动和互锁要求已定义 |
| 07 | MCU | `docs/mcu-sheet07-connectivity-revC.md` | Rev C；LQFP64物理pad已核对，PB8-BOOT0与EEPROM总线冲突已消除 |
| 08 | DISPLAY | `docs/display-sheet08-connectivity-revC.md` | Rev C；STM32G474 LQFP64显示接口pad/AF已核对，模块待选 |
| 09 | PROTECTION | `docs/protection-sheet09-connectivity-revB.md` | Rev B；已与DCV 10MΩ端子阻抗计算对齐，保护器件/能量配合待验证 |
| 10 | CONNECTORS | `docs/connectors-sheet10-connectivity-revB.md` | Rev B；SWD/USB/TFT MCU pad已核对，机械型号待选 |

每个设计文件均是供正式 KiCad 录图的连接规范，不等于完成了实际元件符号和导线。

## 2. 全局连接器编号

| Ref | 归属页 | 功能 |
|---|---|---|
| J1001 | CONNECTORS | DCV HI/LO |
| J1002 | CONNECTORS | DCI HI/LO |
| J1003 | POWER | +12V 输入 |
| J1004 | CONNECTORS | 可选 USB-C 服务/数据 |
| J1005 | CONNECTORS | Cortex-M 10-pin SWD |
| J801 | DISPLAY | TFT 模块接口 |

每个物理连接器只允许一个唯一参考编号。其他页面通过全局网络标签/层级标签引用，不重复实例化。

## 3. 电源跨页网络

- J1003.1=+12V_IN，J1003.2=PGND。
- 输入保护后形成 +12V_PROT。
- +12V_AFE 从 +12V_PROT 供给 ADA4530-1 高压侧模拟前端。
- U101 TPS54302DDCR 产生 +6V4_AUX（标称约 6.439V，反馈电阻初始 100kΩ/10.2kΩ）。
- U102 TPS7A4700RGWT 从 +6V4_AUX 产生低噪声 +5V_A。
- U103 TPS62162DSGR 产生 +3V3_D。
- U104 TPS62163DSGR 产生 +5V_RELAY。
- +5V_RELAY 与 PGND_RELAY 的线圈脉冲回流不得穿过 AGND_REF、ADA4530 guard 或 ADC输入区域。
- TPS54302 EN 不能直接接 +12V；always-on 按数据手册允许悬空/适当逻辑控制。

## 4. 基准源与 ADC 参考跨页网络

- U201 ADR4525BRZ：Pin2=+5V_A，Pin4=AGND_REF，Pin6=REF_RAW，Pin8=DNC。
- U202 OPA388：REF_RAW→+IN，OUT反馈至−IN，输出 VREF_2V5。
- U203 OPA388：REF_RAW→+IN，OUT反馈至−IN，输出 VMID_2V5。
- VREF_2V5 与 VMID_2V5 不能短接。
- U301 ADS1262 pin21 AIN0/REFP1=VREF_2V5；pin22 AIN1/REFN1=AGND_REF。
- C308=100nF 跨 AIN0/AIN1；R203=100kΩ 跨 VREF_2V5/AGND_REF。
- REFOUT(pin8)保持使能并通过 C302=1µF 到 AVSS，作为未用模拟输入偏置源。
- AIN2–AIN5、AIN8、AIN9、AINCOM接 REFOUT_2V5_ADC 中点偏置；AIN6/AIN7为测量差分输入。
- VREF_2V5 是外部转换参考，REFOUT_2V5_ADC 是未用输入偏置源，二者功能不同。

## 5. 测量信号路径

### DCV
J1001 → 保护网络 → 1GΩ分压串/抽头继电器 K601–K604 → ADA4530-1 U401 → AD8628 U402/U403 增益与零点网络 → DCV_OUT → K612 → ADC_IN_P。DCV_LO当前参考 AGND_DCV，不是隔离/浮地输入。

### DCI
J1002 → 选定分流器 K613–K617 → Kelvin sense → INA190 U501 → CURRENT_AMP_OUT → K612 → ADC_IN_P。DCI返回端在当前架构中不构成电气隔离。

### ADC差分
ADC_IN_P由 K612 选择 DCV_OUT 或 CURRENT_AMP_OUT；ADC_IN_N使用 VMID_2V5 偏置。必须检查 ADC PGA=1 时共模范围、输入差分范围和保护器件漏电。

## 6. 继电器与控制跨页约束

- K601–K604：DCV 高阻分压抽头选择，优先低漏电 reed relay。
- K605–K608：VZERO网络 one-hot 选择。
- K609–K611：DCV增益电阻配对切换。
- K612：DCV/DCI ADC输入物理选择，SPDT、normally-open、非锁存、break-before-make；BOM已修正原DPDT/锁存描述。
- K613–K617：五档分流器选择；K617必须通过2A连续电流、故障电流、温升和触点压降验证。
- U601–U603：三片74HC595D；U604–U606：ULN2803A驱动继电器线圈。
- PB2=RELAY_DATA、PB3=RELAY_SHIFT_CLK、PB4=RELAY_LATCH_CLK；PC3=RELAY_MASTER_EN；PB6= CURRENT_AMP_EN；PB7=MODE_I。
- 74HC595/ULN2803本身不提供安全one-hot保证。硬件必须对非法码、上电/掉电、MCU复位和电源欠压实施线圈总使能关断。
- 所有量程切换需停止ADC转换；DCI换档需先移除或安全中断被测电流，避免切换触点带载。

## 7. MCU、显示和外部接口

- MCU物理pad与AF分配以 `docs/mcu-sheet07-connectivity-revC.md` 为准；PB8-BOOT0保留10kΩ下拉，EEPROM改用PC8/PC9 I2C3。
- PB3用于继电器移位时钟，因此SWD连接器J1005 pin6/SWO保持NC，除非重新分配GPIO。
- J1004 USB-C为可选服务/数据接口，不作为仪表电源；CC电阻、USB D+/D−映射、VBUS检测和ESD仍待核实。
- J801 TFT连接器是暂定2×5接口；必须根据最终模块核对供电、SPI逻辑电平、背光电流和针脚。
- TFT刷新任务不能阻塞ADS1262 DRDY采集和ADC数据读取。

## 8. BOM本轮修正

1. 加入REFERENCE页 C201–C205、C308、R202/R203。
2. 加入ADC页 C301–C307、R301–R307。
3. K612统一为SPDT、常开、非锁存、break-before-make信号继电器；具体MPN和触点针脚仍待选。
4. 删除重复的K613–K617 BOM行，统一由高电流量程继电器条目描述。
5. 其余继电器、分流器、高压电阻、保险丝、保护器件、连接器和TFT模块均保留TBD状态，不虚构料号。

## 9. 设计冻结前必须完成的工程验证

| ID | 项目 | 当前状态 / 必须动作 |
|---|---|---|
| G01 | DCV 10MΩ输入阻抗 | Rev C名义值约10.000091MΩ（10kΩ保护串阻、10.0909MΩ支路、1GΩ分压支路、F901 DNP）；仍需计入实际保险丝/保护漏电并实测 |
| G02 | DCV比例与线性 | 对加载后的1GΩ网络逐档求解传递函数；核对VZERO和增益档的真实比例，不以空载抽头比代替 |
| G03 | DCI 100ppm精度 | INA190A1增益误差/偏置与100ppm目标存在冲突；需重新选增益器件/校准架构并建立温漂误差预算 |
| G04 | 200µA量程负担电压 | 400Ω分流器本身满量程压降80mV；连接器、保险丝、继电器和走线附加压降需实测 |
| G05 | 2A量程热设计 | 分流器、K617、连接器、保险丝、铜箔和焊点按连续电流及短路故障能量校核 |
| G06 | 继电器型号 | 冻结每个继电器触点形式、线圈电压/电流、额定DC负载、绝缘电阻、热电势、寿命和封装 |
| G07 | ADC参考/输入 | 测试OPA388对C308及ADC动态参考电流的稳定性；确认REFOUT偏置噪声、所有输入绝对电压和PGA共模 |
| G08 | ADC时序 | 用户实测DRDY下降沿间隔250ms（约4Hz事件）；仍需同时测START/CS/SCLK并读取寄存器，不能直接推断ADC内部数据率 |
| G09 | MCU物理引脚 | LQFP64 pad和SPI1/SPI2/I2C3 AF已核对；仍需CubeMX/实际封装复核USB和SWD配置 |
| G10 | 电源热/负载 | 复核TPS54302电感峰值电流、纹波、稳定性；TPS7A4700功耗和散热；3V3与继电器轨负载预算 |
| G11 | 输入保护 | 根据最大工作电压、瞬态能量、源阻抗和故障电流确定保险丝/钳位器件；高阻漏电和负担误差需计入 |
| G12 | 安全等级 | ±200V仅低能量实验室直流；禁止市电用途，不声明CAT等级，PCB间距和防触电结构需单独安全评审 |

## 10. KiCad正式图纸完成标准

- 每页建立真实元件符号、封装字段、引脚号和电气导线；网络标签与本审查表一致。
- 建立唯一且无重复的物理参考编号；跨页连接使用全局标签或层级标签。
- 导出KiCad原理图网表，与十页逐引脚连接规范自动/人工diff。
- 执行ERC并逐条处理错误；不得通过批量忽略错误来制造“通过”结果。
- 元件封装与数据手册机械尺寸、焊盘编号和Pin 1方向一致。
- 生成PCB后执行DRC、爬电/电气间隙、热设计和高阻清洁度审查。
- PDF必须由同一已验证的KiCad项目版本导出。

## 11. 发布声明

本 Rev B 审查已统一本轮发现的参考源、ADC未用输入偏置、参考输入电容/泄放和继电器BOM定义。十页逐引脚设计文档已形成可供录图的设计基线，但当前仓库中的 `.kicad_sch` 仍为功能框架页，尚无完整元件符号/引脚连线/可验证电气网表。因此不能宣称原理图ERC通过、PCB可制造或100ppm性能已经实现。
