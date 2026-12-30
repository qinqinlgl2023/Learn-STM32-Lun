# L27 · 例程 21-4《ADC 多通道采集空气、烟雾传感器（DMA 传输）》

> 对应例程：`2-配套程序\2-配套程序_20261113\[21-4] ADC多通道采集空气、烟雾传感器（DMA传输）`
> 先修：L24（ADC 轮询）、L25（多通道）、L23（DMA 概念）
> 新学：**ADC + DMA 多通道自动采集** —— 一次启动，硬件自己轮流把两路传感器搬进内存。

---

## 0. 今天学什么

L25 读三路 ADC 时，CPU 要一遍遍 `Start → Poll → GetValue`。今天换成 **DMA**：
> 你只喊一次"开始搬"，DMA 就自动把 2 个通道的结果轮流搬进数组 `adc_val[2]`，搬完才回调通知你。

**记忆锚**：`HAL_ADC_Start_DMA(&hadc1, (uint32_t *)adc_val, 2);` 三个参数 = **哪个 ADC、搬到哪、搬几个**。

---

## 1. 先看效果

1. 接线：MQ135_AO → PA4（ADC1_IN4）、MQ2_AO → PA5（ADC1_IN5），两个模块 5V/GND 接好（MQ135 要预热）；
2. 串口助手 115200 8-N-1；
3. 烧 `[21-4]`，每 0.5 秒打印两路电压；吹烟/靠近酒精，数值变化。

---

## 2. 引脚与宏

| 引脚 | ADC 通道 | 传感器 | main.h 宏 |
|---|---|---|---|
| PA4 | ADC1_IN4 | MQ135 空气质量 | `MQ135_AO_Pin` (GPIO_PIN_4) |
| PA5 | ADC1_IN5 | MQ2 烟雾 | `MQ2_AO_Pin` (GPIO_PIN_5) |

---

## 3. 核心代码

### ① 启动（`USER CODE BEGIN 2`）

```c
HAL_ADCEx_Calibration_Start(&hadc1);                   // 校准，提高精度
```

### ② 启动一次 DMA（`while(1)` 里）

```c
HAL_ADC_Start_DMA(&hadc1, (uint32_t *)adc_val, 2);     // 启动 ADC + DMA，连续搬 2 个通道
HAL_Delay(500);                                         // 每 500ms 打印一次
voltage[0] = (float)adc_val[0] / 4095 * 3.3f;
voltage[1] = (float)adc_val[1] / 4095 * 3.3f;
printf("\r\nMQ135 空气质量电压: %.3f V, MQ2 烟雾电压: %.3f V\r\n", voltage[0], voltage[1]);
```

### ③ 回调（DMA 搬完自动调）

```c
void HAL_ADC_ConvCpltCallback(ADC_HandleTypeDef *hadc)
{
    if (hadc->Instance == ADC1)
    {
        voltage[0] = (float)adc_val[0] / 4095 * 3.3f;
        voltage[1] = (float)adc_val[1] / 4095 * 3.3f;
    }
}
```

### 逐词拆英文

| 片段 | 英文 | 中文 |
|---|---|---|
| `HAL_ADC_Start_DMA` | Start + **DMA** | 用 DMA 方式启动 ADC（自动搬运） |
| `(uint32_t *)adc_val` | cast to uint32_t pointer | 把数组地址按 32 位指针传给 DMA（DMA 寄存器是 32 位的） |
| `, 2` | Length | 搬 **2 个**数据（对应 2 个通道） |
| `HAL_ADC_ConvCpltCallback` | Conversion Complete | 转换完成回调 |

---

## 4. 原理只留 3 点

### ① DMA 搬运的"三方分工"

- **ADC**：负责把模拟电压变成数字；
- **DMA**：负责把 ADC 的结果自动写进 `adc_val` 数组；
- **CPU**：只在"搬完了"时被回调一次，然后打印。

### ② 为什么要 `(uint32_t *)` 强转

`adc_val` 是 `uint16_t` 数组（ADC 结果是 12 位，放 16 位里够），但 `HAL_ADC_Start_DMA` 的形参类型是 `uint32_t *`，C 语言要求类型匹配，所以要**强制类型转换**（不改变数组本身，只是换个"视角"传地址）。

### ③ DMA 与轮询对比

| | 轮询 L25 | DMA 今天 |
|---|---|---|
| 谁读结果 | CPU 自己 `GetValue` | DMA 自动写入数组 |
| CPU | 一个个等 | 只在完成时回调 |

---

## 5. 动手

1. 接线 MQ135_AO→PA4、MQ2_AO→PA5；
2. CubeMX：ADC1 勾选 IN4、IN5，开 DMA（ADC1 的 DMA 通道，循环模式或每次重开），`GENERATE CODE`；
3. 编译下载，串口看两路电压；
4. MQ135 上电后先预热几十秒再读数才稳。

---

## 6. 小挑战

- 观察预热前后 MQ135 电压的变化；
- 把 `HAL_Delay(500)` 改成 1000，打印慢一倍。

---

## 7. 闭卷验收

**A 级**
1. `HAL_ADC_Start_DMA(&hadc1, (uint32_t *)adc_val, 2)` 三个参数分别是什么意思？
2. 为什么要 `(uint32_t *)` 强转？
3. ADC+DMA 和 ADC 轮询比，CPU 省在哪里？

---

## 8. 故障速查

| 现象 | 原因 | 怎么办 |
|---|---|---|
| 两路值一样 | DMA 长度或通道数配错 | CubeMX 里 ADC1 勾 IN4+IN5，NumberOfConversion=2 |
| 只有一路变化 | 另一路 AO 没接 / 没供电 | 查 PA4/PA5 接线和 5V |
| 数值全 0 | ADC 没启动 / DMA 没开 | 确认 `HAL_ADC_Start_DMA` 与 CubeMX DMA 配置 |
| MQ135 飘 | 未预热 | 通电预热几十秒再读数 |

---

## 9. 今日一句话

**"ADC+DMA：一次 `HAL_ADC_Start_DMA(ADC, 数组地址, 通道数)`，硬件自动把多路电压搬进数组，搬完回调一次。"**
