# VESC Tool 简单使用指南

## 0.写在前面

本文仅作为vesc使用经验建议总结，应以官方手册为准.电机使用过程中应自行注意安全问题

## 1. 从连接到转起来的基本流程

![图1 入口、推荐起转控件与急停](img/annotated/364CF61E3DB6FDA399D87EE87AEAF5F4.png)

- **红框①**：`Quick Configuration → Setup Motors FOC`，校准入口。
- **红框②**：底部 `ω` 速度目标 + 圆形 `▶` 发送键，**推荐用它第一次起转**（见第 5 节）。
- **红框③**：红色 `STOP / Esc`，停止、急停。

先点击autoconnect连接：上电后通常还要等数秒电调才会上线。经FOC校准后从最下面控制电机转动：
底部左侧 `D、ω、IB、I、P、HB` 是**命令设定值**，点各自右侧按钮才会发送。右下两条黑底 `Duty / Current` 才是实际回显，通常要打开实时流（第 6 节）才会刷新。

## 2. FOC 校准

单击Setup Motors FOC:入口打开后是右侧向导，标签顺序 **Usage → Motor → Battery → Setup → Direction**。

- 一打开会弹 **Load Default Parameters**：`YES` 会把本机及 CAN 上所有 VESC 恢复默认（旧配置会被清），已有调好的车选 `NO`
- **Usage** 按实际用途选（Generic / E-Skate / Balance / Propeller 等），它主要预设启动占空比门限、故障停机等保护风格，如没有特殊要求可遵循默认值 Generic ，是较保守的通用预设

### ① Motor：选尺寸接近的电机

![图2 电机型号选择](img/annotated/D5BC4E64ADF0E481276079D46CC7F545.png)

红框①是电机型号列表：选与实际尺寸/重量级最接近的一项；选大了可能导致电机损坏

- **Override (Advanced) **，下方只读的 Max Power Loss 20 W、Openloop ERPM 1400、Sensorless ERPM 4000、Motor Poles 14 都是该型号的**预设**，注意极对数（电极对数）应以电机实际为准，如要更改需更改 Override 选项后手动填写
- 点 Next 会弹 **Motor Selection** 确认框：确认即可，选得比实际大很多可能在检测时损坏电机。

### ② Battery：类型、串联数按实机

![图3 电池类型与串联数](img/annotated/C23EFEC381FC9A9E27B29E7F365A0D0E.png)

- **① Battery Type**：按实际化学体系选，；如 Li-ion 3.0–4.2 V/串、磷酸铁锂约 2.6–3.6 V/串等。
- **② Battery Cells Series**：实际**串联节数 S**（−/+ 调），不是并数。例如标称 24 V 的 7 串锂电应选实际化学体系并填 7；容量 Ah 也按实际填，主要用于电量/里程估算，不是过流保护。**图中的 1 串 Li-ion 只是演示，和后面实时读数 24 V 并不对应，不能照抄。**
- **advance一般用默认**：`Advanced (0 = defaults)` 保持不勾，Next 弹出 Battery Settings 提示时确认即可。Generic 会给常见锂电较保守的电压截止（Li-ion 约 3.4 V/串开始降流、3.0 V/串停止）；前提是上面的类型、串数别填错。BMS/电芯限流很小或接线能力有限时，才按规格填写 Advanced。
- **24 V 学生可调稳压电源**：确认电调允许 24 V、极性正确并设好电源限流；向导里可等价填 **6S Li-ion**（Generic 下约 20.4 V 开始降、18 V 停），其余保持默认。普通电源不能吸收回馈，也没有电池那样的保护，先轻载低速，避免主动大力制动；若检测时电源限流导致掉压/欠压，注意排查问题或更换电源。
- 注意相关配置并不保证电机电调会安全运行，需要自行注意安全
- 结束后单击 NEXT

### ③ Setup：检查换算项，然后 RUN DETECTION

![图4 启动检测按钮](img/annotated/979ACE8EBAFF2AA4790FADDB29FF64A3.png)

- 上半页按实际核对即可：**Gear Ratio**（直驱勾 Direct Drive，皮带/链传动按电机端/轮端齿数）、**Wheel Diameter**（轮胎外径 mm，只用于把电机转速换算成车速、里程，可以不管）、**Motor Poles**（极数，通常和先前填写的相同）。
- **红框① RUN DETECTION**：先确认底部已连接（截图为 Not connected，仅示意）。点击后会弹 `Detect FOC Parameters` 确认框，警告电机将转动，并有多机 `Detect all motors over CAN Bus` 选项（默认勾选，单机照默认继续即可）。
- 确认后自动完成电流偏置、电阻/电感、磁链等检测：可能先发出滋滋声、不转或抖动，过程中电机会转动，属正常。**期间不要碰电机。**
  
  > 根据经验，有编码器连接时校准时间可能会比无编码器连接时更长

### ④ Detection Result → OK → Direction → Finish

![图5 检测成功结果（原图，无红框）](img/0BFB81BEADC5DBCFD9594ABA81A83251.png)

- 看到 **Detection Result → Success!** 才算检测完成；注意Encoder项，如果为sensorless说明没检测到编码器
- **自动检测成功会自动保存电机配置**，不用手填。点 **OK** 后进入 **Direction**：点 `FWD / REV` 会短暂点动约 2 秒帮助看方向；实际方向相反可以打开对应 **Inverted**。确认后点 **Finish** 退出。

## 3. Motor 页

![图6 FOC General 的读写图标](img/annotated/7FBEF00780B9ADC22DDFB868220353C7.png)

路径：**Motor Settings → FOC → General**。其余 Sensorless、Hall Sensors、Encoder、HFI、VSS、Filters、Offsets、Field Weakening、Advanced 等是进阶页，初学不改；带霍尔/编码器的电机才按实际传感器模式配置。

- **上方参数是当前生效配置，已成列显示，不再逐项画框。** `Sensor Mode=Sensorless` 表示无感；Motor Resistance R、Inductance L、Flux Linkage λ 是检测得到的物理参数；Current KP/KI 和 Observer Gain 是自动算出的控制增益。**通常不要手填猜测；** 官方仅提示运行不顺时观测器增益可尝试翻倍/减半微调。截图数值只是示例。
- **下方 `Detect and Calculate Parameters` 是手动复测/调参工具，自动向导成功后可不管。** 这里深红底、数值为 0 或 −1 的格子表示该项目前未测/无效；有效时会变绿。流程是 `测 R/L（发响不持续转）→ 测 λ（会转）→ Apply`。输入 `I` 启动电流、`D` 采样占空比、`α` 开环升速加速度，`T` 是算电流环增益用的时间常数；KP、KI、Observer Gain 由工具计算。`Apply` 只把结果写进电脑工作副本（编码器项还需要有效编码器），**要保存到电调仍须点 `↓M`**。
- **红框①：每行右侧三个小按钮**（第一排可见）：依次是**读取该项当前值 / 读取该项默认值 / 打开参数帮助**，只作用于该项的电脑配置，不直接写电调。

| 右侧工具栏（**红框②**） | 方向与作用 |
| --- | --- |
| **↑M** Read motor configuration | 电调→电脑，读当前电机配置；会覆盖工具里全部未保存的电机修改。 |
| **↻M** Read default motor configuration | 电调固件内的默认值→电脑；覆盖本地电机设置|
| **↓M** Write motor configuration | 电脑→电调，立即生效并存 Flash，掉电保持。**手工修改电机参数后点它。** |

### PID Controllers（Motor Settings → PID Controllers）

![PID Controllers 页面（原图，无红框）](img/7D7674D99FA78A990F5D25725D08666B.png)

这一页是电机配置的重要部分，分两个蓝色区块，为内部速度环和内部位置环

- **Speed Controller（速度环）**：底部 `ω + ▶` 速度闭环直接使用这一组参数。包含 Speed PID Kp / Ki / Kd、Kd Filter（滤波）、Minimum ERPM（速度环起作用的电转速门限）、Allow Braking（是否允许制动）、Ramp eRPMs per second（目标转速斜坡；图中 −1.00 为默认无额外斜坡）。图中 Kp=0.00400、Ki=0.00400、Kd=0.00010 只是默认值
- **Position Controller（位置环）**：可能用不上；Pos PID Kp / Ki / Kd、Kd Filter、Position Angle Division，只在做位置/角度控制时相关，通常需要编码器等位置反馈；普通无感电机用 ω 转速测试时不用改。底部 **Position Offset Calculator** 显示当前位置
- **读写同样走电机配置**：在 PID 页修改的是电脑里的电机工作副本，必须点右侧 **↓M Write Motor Configuration** 才写入电调 Flash；每行右侧三个小图标与 FOC General 相同（读当前值 / 读默认 / 帮助），可通过`↑M` 回读确认。

## 4. App Settings → General：输入/通讯配置与读写

![图7 App 配置的写入工具栏](img/annotated/D7B739489AF3A2845293676154B34F26.png)

这是独立的**输入/通讯配置**。只通过 USB/CAN 用 VESC Tool 底部按钮测试时，USB/CAN 控制本身始终可用，通常无需为起转而改它。图中 `PPM and UART` 等为示例取值，按实际接口填，似乎无需特定调整。

- **APP to Use**：外接油门/遥控/UART 才按实际接口选；只想工具手动点按无需特意启用它们。
- **VESC ID**：同一 CAN 总线的节点地址，多机共用CAN总线时必须不同；单机保持即可。**Timeout** 是控制指令/输入超时，**Timeout Brake Current** 是超时后的制动电流（0 A 即不施加主动制动）；工具底部点按会自动发心跳保活。
- **CAN Status Message Mode / Can Status Rate / CAN Baud Rate**：影响 CAN 总线上状态广播的种类、频率以及总线波特率（所有节点必须相同）
- `Pairing Done=False` 只是配对状态，不是故障；`Enable Permanent UART=True` 保持 UART 可用；`Shutdown Mode=OFF_AFTER_30M` 是硬件支持时的空闲自动关机；`CAN Mode=VESC` 保持常规 VESC CAN

**读写（红框①）**：`↑A` 读当前 App 配置（电调→电脑，覆盖本地）；`↻A` 读固件默认 App 配置到电脑；`↓A` 写 App 配置到电调（立即生效并存 Flash）。**手工改完 App 点 `↓A`。** 每行右侧的小图标也是读当前值/读默认/帮助。App 与电机配置分开存储，需分别下发

## 5. 底部控制栏

改输入框数字本身不会动；点右侧按钮才发送并开始保活，电机会持续执行直到重新给目标、STOP 或超时。

| 控件 | 作用 | 建议 |
| --- | --- | --- |
| **D + ▶** | 占空比开环控制，0.20=20%；不是恒速，空载也会向对应高速加速。 | 首次别用，除非明确知道安全小占空比。 |
| **ω + ▶**（红框②） | 速度闭环目标。界面标 RPM，但6.06固件疑似按**电转速 ERPM**处理；机械转速≈ERPM÷(极数÷2)，车轮转速还要除传动比。 | **推荐第一次用它。** 建议初次先填较低目标，不要直接照抄预设5000。 |
| **IB + 制动图标** | 制动电流（Brake current），绝对值越大制动力越强；不是输入电流。 | 需要主动减速时用，从低值了解；高速大力制动有冲击/回灌风险。 |
| **I + ▶** | 电机电流/转矩开环给定，空载会持续加速，不自行限速。 |  |
| **P + ▶** | 位置/角度闭环，需要有效转子位置反馈（如编码器） | 基础转轮不用。 |
| **HB + 制动图标** | 手刹电流，给很低速/静止电机施加固定电流矢量保持位置。 | 不当行车制动；只在静止或很低速用。 |
| **锚形按钮** | Full Brake 全力制动，发送占空比0并保持保活。 | 避免高速突然使用。 |
| **红色 STOP**（红框③） | 先电流清零再发急停，默认约5秒内忽略后续电机控制并取消保活；`Esc` 同效。 | **异常、异响、手靠近立即按。** 急停后等几秒再操作|

**第一次推荐步骤**

1. 确认轮子架空、已检测成功、实时页无故障、温度正常。
2. 在 `ω` 输入一个**较低且适合该电机/传动的 ERPM 目标**（截图5000只是默认预设），点旁边 **▶**。
3. 观察右下 Duty/Current 回显和实时 ERPM：轮子应平稳慢转；想加速就小幅提高 ω 并再次点 ▶。一次只用一种模式。
4. 结束按 **STOP / Esc**，异常直接断电。若没反应或抖动，查 Fault/温度/连接等

## 6. Realtime Data

![图8 RT 实时数据](img/annotated/77EBB78CB3701F5592DB2F9915780F32.png)

- 左侧 **Data Analysis → Realtime Data**，并点击右侧工具栏 **RT** 让它变蓝（**红框①**，图中已激活），才会持续轮询实时数据。顶部标签可切 `Current / Temperature / RPM / FOC / Rotor Position`，Rotor Position页面可检查编码器工作反馈。
- 底部三列是遥测读数，成列显示无需加框：左边 **Power**（母线输入功率≈V×I）、**Duty** 实际占空比、**ERPM** 电转速、**I Batt** 电池侧电流、**I Motor** 电机电流；中间 **T FET / T Motor** 为功率管/电机温度、**Fault** 应为 `NONE`、**Tac / Tac ABS** 是累计转数计数（不是实时转速）；右边 **Ah/Wh Draw、Charge** 是累计放电/回充，**Volts In** 是母线输入电压。
- **正常验证**：点 ω 转动后，Duty/Current、I Motor、ERPM 应出现合理上升/变化，Fault `NONE`，温度接近环境并缓慢上升。拍图时 ERPM 目标/曲线与读数应一致。
- **本图只用于认界面**：注意到图中 ERPM 曲线在约 −5～+6 剧振，但底部 ERPM 为 `0.0`、电流/功率全为0；`T Motor=-81.30°C` 也不可能是真实温度

## 7.上机使用中常见问题与建议

- ERPM 非 0 会导致低速不转

- pid controller 中某选项未正确配置，仍然使用 observer 等模式而没有设置为 Corrected Position，导致编码器闭环异常

- id 配置，波特率与 mcu 侧代码不符

- 使用vesctool时板子仍然在工作并通过can控制电调，导致控制权混乱

- 校准中选择加载默认参数导致先前配置异常

- 极对数不符合实际

- 编码器与磁铁安装异常
  
- 更多神秘问题

- 控制变量法是对的：可以通过左上角file下拉选项导出配置文件，便于备份、与其他配置对比等