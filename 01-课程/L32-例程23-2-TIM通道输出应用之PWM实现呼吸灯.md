# L32 · 例程 23-2《TIM 通道输出应用之 PWM 实现呼吸灯》

> 对应例程：`2-配套程序\2-配套程序_20261113\[23-2]TIM通道输出应用之PWM实现呼吸灯`
> 先修：L31（PWM 与 `__HAL_TIM_SET_COMPARE`）
> 新学：**用循环渐变 Compare 值做呼吸灯**；顺便记住板载 LED 是"低电平亮"，PWM 极性要留意。

---

## 0. 今天学什么

舵机是"固定脉宽对应角度"，呼吸灯是"**让亮度慢慢变亮再慢慢变暗**"：
> 每 5ms 把 Compare 值加/减一点，到顶就反向，高电平占空比渐变 → 亮度渐变 → 像呼吸。

---

## 1. 先看效果

上电后红、绿、蓝三盏板载 LED **一起缓缓变亮、再缓缓变暗**，循环往复（如果极性设置合适，是渐亮渐暗；否则是反着来）。

---

## 2. 关键配置

| 项 | 值 | 说明 |
|---|---|---|
| 定时器 | **TIM2** | CH2→PA1(LED_R)、CH3→PA2(LED_G)、CH4→PA3(LED_B) |
| PSC | `72 - 1` | 1MHz，1 计数 = 1µs |
| ARR | `1000 - 1` | 周期 1000µs = 1ms（1kHz，肉眼不闪） |
| PWM 模式 | `TIM_OCMODE_PWM1` | 计数 < Compare 时有效电平 |

> **注意极性**：板载 LED 低电平亮。例程在 `.ioc` 里把 CH2/3/4 的 `OCPolarity` 设为 Low（或代码取反），使 Compare 增大时灯变亮；自己配时要留意这一点，不然会"反着呼吸"。

---

## 3. 核心代码

### ① 启动三路（`USER CODE BEGIN 2`）

```c
HAL_TIM_PWM_Start(&htim2, TIM_CHANNEL_2);    // PA1 红灯
HAL_TIM_PWM_Start(&htim2, TIM_CHANNEL_3);    // PA2 绿灯
HAL_TIM_PWM_Start(&htim2, TIM_CHANNEL_4);    // PA3 蓝灯
```

### ② 渐变（`while(1)` 里）

```c
int16_t pwm_val = 0;
int8_t  dir = 10;                             // 每次加 10，到顶改 -10

while (1)
{
    __HAL_TIM_SET_COMPARE(&htim2, TIM_CHANNEL_2, pwm_val);
    __HAL_TIM_SET_COMPARE(&htim2, TIM_CHANNEL_3, pwm_val);
    __HAL_TIM_SET_COMPARE(&htim2, TIM_CHANNEL_4, pwm_val);

    pwm_val += dir;
    if (pwm_val >= 1000) dir = -10;           // 到最亮，转向变暗
    if (pwm_val <= 0)    dir =  10;           // 到最暗，转向变亮
    HAL_Delay(5);                             // 每 5ms 调一次，约 0.5 秒一个呼吸
}
```

### 逐词拆英文

| 片段 | 英文 | 中文 |
|---|---|---|
| `pwm_val` | PWM value | 占空比数值（0~1000） |
| `dir` | Direction（方向） | +10 变亮 / -10 变暗 |
| `__HAL_TIM_SET_COMPARE` | Set Compare | 把三路通道的比较值一起设成 `pwm_val` |
| `HAL_Delay(5)` | | 步进间隔，决定呼吸快慢 |

---

## 4. 原理只留 3 点

1. **占空比 = 亮的时间占比**：高电平占比越大 → 灯越亮（在有效极性下）。一个周期内人眼看到的是"平均亮度"（视觉暂留）。
2. **三角波扫 Compare**：0 → 1000 → 0 来回扫，亮度就"呼吸"；`dir` 到边界取反就是三角波。
3. **1kHz 不闪**：周期 1ms，远快于肉眼 24~60Hz 的闪烁阈值，所以看到的是平滑亮度。

---

## 5. 动手

1. 打开 `[23-2]`，CubeMX 看 TIM2 CH2/CH3/CH4 的 PWM 配置与极性；
2. 编译下载 → 三灯呼吸；
3. 改 `HAL_Delay(5)` 为 `HAL_Delay(20)`，呼吸变慢四倍。

---

## 6. 小挑战

- 让红、绿、蓝错开相位（各自用不同 `pwm_val`，如相差 333），做出"流动彩虹"效果。
- 把 `dir` 的步长从 10 改成 1，观察更细腻但更慢。

---

## 7. 闭卷验收

**A 级**
1. 呼吸灯为什么改 Compare 值就能改亮度？
2. `pwm_val >= 1000` 时为什么要 `dir = -10`？
3. 为什么 ARR 设 1000-1、周期 1ms 而不是 20ms？

---

## 8. 故障速查

| 现象 | 原因 | 怎么办 |
|---|---|---|
| 灯常亮/常灭不变 | 没 `HAL_TIM_PWM_Start` 或通道和 LED 引脚不对应 | 查 PA1/2/3 对应 TIM2_CH2/3/4 |
| 呼吸方向反了 | PWM 极性与低电平亮不匹配 | CubeMX 改 `OCPolarity` 为 Low 或代码取反 |
| 灯肉眼闪 | PWM 频率太低 | 周期改小（如 ARR=1000-1、PSC=72-1 → 1kHz） |

---

## 9. 今日一句话

**"呼吸灯 = 每 5ms 把 Compare 按三角波 0↔1000 扫一遍，占空比渐变 → 平均亮度渐变；三路通道各设一次就能一起呼吸。"**
