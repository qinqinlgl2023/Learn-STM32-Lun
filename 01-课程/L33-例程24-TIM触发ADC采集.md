# L33 · 例程 24《TIM 触发 ADC 采集》

> 对应例程：`2-配套程序\2-配套程序_20261113\[24]TIM触发ADC采集`
> 先修：L29（TIM）、L24（ADC）
> 新学：**定时器当"节拍器"自动触发 ADC** —— 不用 CPU 每次手动喊 Start，也不靠 `HAL_Delay` 定采样周期。

---

## 0. 今天学什么

之前采样间隔是 `HAL_Delay(500)` 靠 CPU 数着时间。今天让 **TIM3 到点发一个硬件触发信号（TRGO）给 ADC**：
> 时间到 → TIM 自动喊 ADC"采一次" → CPU 只需等在回调/轮询里取结果。采样节拍**完全精准、不受代码执行快慢影响**。

本例采的是 **STM32 内部温度传感器**（ADC 通道 `ADC_CHANNEL_TEMPSENSOR`），所以不用外接任何传感器就能看到芯片温度。

---

## 1. 先看效果

串口助手 115200 8-N-1：
`当前芯片内部温度: 36.2 C` —— 每 500ms 刷新一次，用手捂住芯片温度会上升。

---

## 2. 关键配置

| 项 | 值 | 说明 |
|---|---|---|
| TIM3 PSC | `7200 - 1` | 10kHz（0.1ms 一跳） |
| TIM3 ARR | `5000 - 1` | 500ms 触发一次 |
| TIM3 TRGO | Update Event | 数满归零时发触发信号 |
| ADC 触发源 | TIM3 TRGO（常规转换外部触发） | 由定时器启动转换 |
| ADC 通道 | `ADC_CHANNEL_TEMPSENSOR` | 芯片内部温度 |

---

## 3. 核心代码

### ① 启动（`USER CODE BEGIN 2`）

```c
HAL_ADCEx_Calibration_Start(&hadc1);    // ADC 校准
HAL_ADC_Start(&hadc1);                  // 使能 ADC（等 TIM 来触发）
HAL_TIM_Base_Start(&htim3);             // 启动 TIM3 节拍器（注意：不是 Start_IT！）
HAL_Delay(3000);                        // 等 3 秒让内部温度稳定
```

### ② 取结果（`while(1)` 里）

```c
if (HAL_ADC_PollForConversion(&hadc1, HAL_MAX_DELAY) == HAL_OK)  // 等一次转换完成
{
    adc_val = HAL_ADC_GetValue(&hadc1);                 // 读原始值
    voltage = (float)adc_val / 4095 * 3.3f;             // 换算电压
    tem = (1.43f - voltage) / 0.0043f + 25;             // 数据手册给的公式 → 摄氏度
    printf("当前芯片内部温度: %.3f C\r\n", tem);
}
```

### 逐词拆英文

| 片段 | 英文 | 中文 |
|---|---|---|
| `TRGO` | Trigger Output | 触发输出（硬件连线：TIM → ADC） |
| `HAL_TIM_Base_Start` | 不带 `_IT` | 只让定时器跑，不开中断（触发靠硬件信号，不靠中断） |
| `HAL_MAX_DELAY` | 最大等待 | 一直等到转换完成为止 |
| `ADC_CHANNEL_TEMPSENSOR` | Temperature Sensor | 内部温度传感器通道 |
| `1.43f`、`0.0043f` | | F103 数据手册：25°C 时电压约 1.43V，斜率约 4.3mV/°C |

---

## 4. 原理只留 3 点

1. **硬件触发 vs 软件触发**：手动 `HAL_ADC_Start` 每次都要 CPU 参与；TIM TRGO 是芯片内部连好的"电线"，定时自动触发，节拍极准。
2. **内部温度要校准和公式**：每颗芯片有偏差，公式给的是典型值（适合看趋势，不是精密温度计）。
3. **`HAL_TIM_Base_Start` 没 `_IT`**：我们不要中断，只要它按时发出 TRGO 脉冲。

---

## 5. 动手

1. 打开 `[24]` 的 `.ioc`，看 TIM3 的 `Trigger Output (TRGO)` = Update Event，ADC1 的 External Trigger Conversion Source = TIM3 TRGO；
2. 串口助手 115200 8-N-1，编译下载；
3. 等 3 秒后看温度，用手捂芯片看数值上升。

---

## 6. 小挑战

- 把 TIM3 ARR 改成 `10000-1`（1s 采样一次），刷新变慢。
- 想想：为什么换一颗新板子，同样温度读数可能差几度？（芯片个体差异，需要单点校准）

---

## 7. 闭卷验收

**A 级**
1. TIM 触发 ADC 的好处是什么？
2. 本例为什么用 `HAL_TIM_Base_Start` 而不是 `HAL_TIM_Base_Start_IT`？
3. 温度换算公式 `(1.43 - voltage)/0.0043 + 25` 中 1.43 和 0.0043 来自哪里？

---

## 8. 故障速查

| 现象 | 原因 | 怎么办 |
|---|---|---|
| 一直卡在 PollForConversion | ADC 触发源没配对 / TIM 没启动 | 查 CubeMX ADC External Trigger = TIM3 TRGO、`HAL_TIM_Base_Start(&htim3)` |
| 温度值离谱 | 没校准或供电电压不是 3.3V | 先 `HAL_ADCEx_Calibration_Start`，核对 VDDA |
| 串口没输出 | 波特率 | 115200 8-N-1 |

---

## 9. 今日一句话

**"TIM 当节拍器、TRGO 当电线：定时器到点硬件自动触发 ADC，采样周期由 PSC/ARR 精确决定，不靠 CPU 死等。"**
