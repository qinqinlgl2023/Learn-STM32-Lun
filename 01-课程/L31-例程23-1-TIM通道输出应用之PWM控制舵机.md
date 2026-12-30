# L31 · 例程 23-1《TIM 通道输出应用之 PWM 控制舵机》

> 对应例程：`2-配套程序\2-配套程序_20261113\[23-1]TIM通道输出应用之PWM控制舵机`
> 先修：L29（TIM 计数器）、L5（按键）
> 新学：**PWM** —— 用"高电平占多久"来控制舵机角度。

---

## 0. 今天学什么

定时器除了"数满响闹钟"，还能在数数的过程中**控制引脚输出高/低**。
**PWM（脉冲宽度调制）** = 固定周期里，高电平占的比例（占空比）可变。舵机就是靠这个比例决定转多少度。

**记忆锚**：**20ms 一帧，高电平 0.5ms→0°、1.5ms→90°、2.5ms→180°。**

---

## 1. 先看效果

1. 接线：SG90 舵机橙色信号线 → **PB0（TIM3_CH3）**，5V 与 GND 接好（舵机电流较大，建议外部供电共地）；
2. 按 KEY1（PA0）角度增加，按 KEY2（PC13）角度减小；
3. 舵机一格一格转到对应角度。

---

## 2. 引脚与关键配置

| 项 | 值 | 说明 |
|---|---|---|
| PWM 输出 | **PB0 = TIM3_CH3** | 舵机信号线 |
| PSC | `72 - 1` | 72MHz ÷ 72 = **1MHz**（每 1µs 数 1 下） |
| ARR（Period） | `20000 - 1` | 数 20000µs = **20ms = 50Hz**（舵机标准周期） |
| 舵机脉宽 | 500 ~ 2500（µs） | 0° ~ 180° |
| KEY1 / KEY2 | PA0 / PC13，按下高 | 加 / 减角度 |

**占空比 = 比较值 / ARR**，比如高电平 1500µs ÷ 20000µs = 7.5% → 舵机 90°。

---

## 3. 核心代码

### ① 启动（`USER CODE BEGIN 2`）

```c
HAL_TIM_PWM_Start(&htim3, TIM_CHANNEL_3);      // 让 TIM3 的 3 通道开始输出 PWM
```

### ② 按键改角度（`while(1)` 里）

```c
if (HAL_GPIO_ReadPin(GPIOA, KEY1_Pin) == GPIO_PIN_SET)          // KEY1：角度 +
{
    if (sg90_angle + SG90_STEP <= SG90_MAX)                     // 别超过 180°
        sg90_angle += SG90_STEP;
    __HAL_TIM_SET_COMPARE(&htim3, TIM_CHANNEL_3, sg90_angle);   // 改高电平宽度
    HAL_Delay(300);
    while (HAL_GPIO_ReadPin(GPIOA, KEY1_Pin) == GPIO_PIN_SET);  // 等松手
}
else if (HAL_GPIO_ReadPin(GPIOC, KEY2_Pin) == GPIO_PIN_SET)     // KEY2：角度 -
{
    if (sg90_angle - SG90_STEP >= SG90_MIN)                     // 别小于 0°
        sg90_angle -= SG90_STEP;
    __HAL_TIM_SET_COMPARE(&htim3, TIM_CHANNEL_3, sg90_angle);
    HAL_Delay(300);
    while (HAL_GPIO_ReadPin(GPIOC, KEY2_Pin) == GPIO_PIN_SET);
}
```

### 逐词拆英文

| 片段 | 英文 | 中文 |
|---|---|---|
| `HAL_TIM_PWM_Start` | PWM = Pulse Width Modulation（脉冲宽度调制） | 启动 PWM 输出 |
| `TIM_CHANNEL_3` | Channel 通道 | 用第 3 通道（对应 PB0） |
| `__HAL_TIM_SET_COMPARE` | Set **Compare**（比较值） | 设定"数到几时把电平翻回低" → 决定高电平宽度 |
| `sg90_angle` | SG90 舵机角度 | 这里直接存的就是脉宽微秒数（500~2500） |
| `SG90_MIN / MAX` | | 下限 500 / 上限 2500 |

---

## 4. 原理只留 3 点

### ① PWM 是"固定周期 + 可调高电平宽度"

定时器从 0 数到 19999：数到 `Compare` 之前输出高，到 `Compare` 翻转成低，数满归零重新开始。
- `Compare = 500` → 高 0.5ms → 0°
- `Compare = 1500` → 高 1.5ms → 90°
- `Compare = 2500` → 高 2.5ms → 180°

### ② 舵机认的是"脉宽"，不是占空比百分比

所以设 PSC 让 1 个计数 = 1µs，Compare 就能**直接填微秒数**，最直观。

### ③ 限幅 + 等松手

`if (角度 ± STEP 在范围内)` 防止舵机转到机械限位卡死；`while(... == SET);` 防按一下连跳好几格。

---

## 5. 动手

1. 接线 SG90：信号→PB0、5V→5V（或外部 5V 且与板子共地）、GND→GND；
2. 编译下载 `[23-1]`；
3. 按 KEY1/KEY2 看舵机转动，注意别超过 0°/180° 机械极限。

---

## 6. 小挑战

- 把 `SG90_STEP` 改大，转得更快更粗。
- 上电让舵机先自动转到 90°（在 `BEGIN 2` 里设 `sg90_angle=1500` 并 `__HAL_TIM_SET_COMPARE`）。

---

## 7. 闭卷验收

**A 级**
1. PWM 的英文全称是什么？
2. 本例 PSC=72-1、ARR=20000-1，PWM 周期是多少？为什么舵机用这个周期？
3. `__HAL_TIM_SET_COMPARE(&htim3, TIM_CHANNEL_3, 1500)` 会让舵机转到多少度？

---

## 8. 故障速查

| 现象 | 原因 | 怎么办 |
|---|---|---|
| 舵机完全不动 | 没 `HAL_TIM_PWM_Start` / PB0 没配 TIM3_CH3 | CubeMX 配 PB0 为 TIM3_CH3 并启动 PWM |
| 舵机抖、乱转 | 供电不足或未共地 | 外部 5V 供电且与 STM32 共 GND |
| 转不到 180° 就卡住 | 超过机械限位 | 限值设 2500 以内 |
| 按一下跳很多格 | 没等松手 | 补 `while(读KEY == SET);` |

---

## 9. 今日一句话

**"PWM = 固定 20ms 周期里改高电平宽度；`__HAL_TIM_SET_COMPARE` 填 500~2500（微秒）就直接对应舵机 0°~180°。"**
