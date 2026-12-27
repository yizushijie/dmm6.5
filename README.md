# Precision DMM 6.5 — 六位半直流电压/电流表

KiCad 硬件设计项目。目标为单 +12V 供电、无负电源轨、STM32G474RET6 + ADS1262 的六位半 DCV/DCI 仪表。

## 1. 目标规格

| 项目 | 目标 |
|---|---|
| DCV量程 | ±200mV、±2V、±20V、±100V、±200V |
| DCV输入阻抗 | 10MΩ |
| DCV精度 | 100ppm（校准后目标，尚未验证） |
| DCI量程 | ±200µA、±2mA、±20mA、±200mA、±2A |
| DCI公共端 | 当前拓扑为浮置回路，但不构成电气隔离 |
| 电源 | 单路 +12V DC 输入；内部 +5V_A、+3V3_D、+5V_RELAY |
| MCU | STM32G474RET6，LQFP64 |
| ADC | ADS1262IPWR，TSSOP-28 |
| 精密基准 | ADR4525BRZ，2.5V |
| 显示 | 2.4英寸 ILI9341兼容 SPI TFT，模块型号待定 |

## 2. 十页当前设计文件

十页逐引脚设计规范及跨页约束以 [十页跨页整合审查 Rev B](docs/cross-sheet-integration-audit-revB.md) 为总索引。

| 页码 | 功能 | 当前有效设计文件 |
|---:|---|---|
| 01 | POWER | [power-sheet01-connectivity-revB.md](docs/power-sheet01-connectivity-revB.md) |
| 02 | REFERENCE | [reference-sheet02-connectivity-revB.md](docs/reference-sheet02-connectivity-revB.md) |
| 03 | ADC | [adc-sheet03-connectivity-revC.md](docs/adc-sheet03-connectivity-revC.md) |
| 04 | DCV_INPUT | [dcv-sheet04-connectivity-revC.md](docs/dcv-sheet04-connectivity-revC.md) |
| 05 | DCI_INPUT | [dci-sheet05-connectivity-revC.md](docs/dci-sheet05-connectivity-revC.md) |
| 06 | RANGE_SWITCH | [range-switch-sheet06-connectivity-revC.md](docs/range-switch-sheet06-connectivity-revC.md)；[relay-contact-truth-table-revC.md](docs/relay-contact-truth-table-revC.md) |
| 07 | MCU | [mcu-sheet07-connectivity-revC.md](docs/mcu-sheet07-connectivity-revC.md) |
| 08 | DISPLAY | [display-sheet08-connectivity-revC.md](docs/display-sheet08-connectivity-revC.md) |
| 09 | PROTECTION | [protection-sheet09-connectivity-revB.md](docs/protection-sheet09-connectivity-revB.md) |
| 10 | CONNECTORS | [connectors-sheet10-connectivity-revB.md](docs/connectors-sheet10-connectivity-revB.md) |

## 3. 关键跨页设计结论

- 电源树：+12V_PROT → +12V_AFE；TPS54302 产生约 +6.439V_AUX；TPS7A4700 产生 +5V_A；TPS62162 产生 +3V3_D；TPS62163 产生 +5V_RELAY。
- 基准源：ADR4525BRZ → REF_RAW；两颗独立 OPA388 分别产生 VREF_2V5 与 VMID_2V5，二者不得短接。
- ADC：ADS1262 AIN0/AIN1 使用外部 VREF_2V5；REFOUT 仅用于未用模拟输入中点偏置。AIN2–AIN5、AIN8、AIN9、AINCOM接 REFOUT_2V5_ADC。
- DCV输入阻抗：在 R901 10kΩ保护串阻、R410A–R410J/R411=10.0909MΩ、1GΩ分压支路及 F901 DNP 的假设下，名义端子输入阻抗约 10.000091MΩ。实际值仍需测量并计入保护器件/PCB漏电。
- MCU：SPI1连接ADS1262，SPI2连接TFT；EEPROM改用PC8/PC9的I2C3。PB8为PB8-BOOT0，保留10kΩ下拉，不再挂I2C上拉。
- 继电器：K601–K617当前统一采用常开、单线圈、非锁存架构；K612为物理SPDT、break-before-make选择器。具体MPN和触点脚号仍需按数据手册选定。
- BOM：包含DCV 1GΩ分压串、10MΩ输入网络、VZERO/增益电阻、DCI五档分流器、ADC/基准外围器件及电源器件；尚有若干高压、继电器、保险丝、保护和连接器料号待选。

## 4. 关键未决工程事项

1. **100ppm精度未得到证明。** ADR4525B初始误差可达±200ppm；DCI当前INA190A1增益初始误差也与100ppm目标冲突。需要完整误差预算、多点校准、温漂验证；DCI放大器架构可能需要重新选型。
2. DCV 10MΩ是当前名义计算值，仍需验证保护器件漏电、保险丝装配、继电器关断漏电、湿度和表面污染。
3. K617、2A分流器、连接器、保险丝、PCB铜箔和焊点必须完成连续电流、温升和故障电流验证。
4. 继电器具体型号、线圈电流、触点DC额定、绝缘电阻、热电势、寿命及封装尚未冻结。
5. ADS1262参考缓冲稳定性、ADC输入共模、PGA配置、START/CS/SCLK时序仍需实测。用户示波器实测DRDY下降沿间隔250ms（约4Hz事件），不能据此直接认定ADC内部数据率。
6. STM32G474RET6 LQFP64 pad与主要SPI/I2C AF已核对；仍需用最终KiCad符号、CubeMX和实物封装复核USB及调试配置。
7. TFT模块、电源电压、背光驱动和J801机械针脚尚未确定。
8. ±200V仅限适当保护的低能量实验室直流测量；禁止市电用途，不声明CAT等级或IEC 61010认证。

## 5. KiCad工程状态（重要）

当前开发分支 `schematic-conversion` 已把十页文字框架转换为包含自定义KiCad符号、器件引脚编号/名称、网络标签、连接线和NC标记的电气原理图草稿。转换说明：[docs/kicad-schematic-conversion-revA.md](docs/kicad-schematic-conversion-revA.md)。

- 十页电气原理图符号与网络连接：已录入开发分支。
- 自定义符号库：`symbols/DMM_Custom.kicad_sym`，由 `sym-lib-table` 注册。
- BOM：已扩充，部分高压电阻、分流器、继电器、保护器件和连接器仍待选型。
- KiCad 9.0.9 CI已成功导出层级网表和11页PDF。
- ERC：0 errors、305 warnings；其中302项来自自定义符号未指定电气引脚类型，3项为Q101_GATE_TBD、INVALID_STATE、TFT_LED_RETURN_TBD待完成网络。
- PCB/DRC/制造文件：尚未开始。

**注意：** 当前是已通过KiCad 9解析、网表和PDF导出的电气原理图草稿，但仍不是可直接投板的制造版本。ERC尚有305项警告；器件封装、继电器实际料号、Q101栅极保护、硬件互锁、TFT背光和100ppm精度仍需完成。请检查 [转换状态与未决项](docs/kicad-schematic-conversion-revA.md)，再以KiCad 9打开项目复核。

## 6. 相关设计资料

- [100ppm精度预算与校准计划](docs/accuracy-budget-and-calibration.md)
- [固件上电与量程切换时序](docs/firmware-sequencing.md)
- [硬件发布检查清单](docs/release-checklist.md)
- [BOM.csv](BOM.csv)
