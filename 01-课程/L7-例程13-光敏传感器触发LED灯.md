# L7 · 例程 13《光敏传感器触发 LED 灯》

> 对应例程：`2-配套程序\2-配套程序_20261113\[13] 光敏传感器触发LED灯`
> 先修：L5（按键输入 `ReadPin`、`if/else if`、上下拉）、L6（蜂鸣器/`TogglePin`）
> 新学：**传感器也是"输入"** —— 你只是把"按键"换成了一颗"会看光的开关"。

---

## 0. 今天学什么

前两课输入来自按键。今天输入来自**光敏传感器**：光变强，它输出低电平；光变弱，输出高电平。你用 `HAL_GPIO_ReadPin` 读它，再控制一颗 LED。

**核心概念只有一个：传感器模块的 `DO`（数字输出）本质上就是一个"电子按键"。**

---

## 1. 先看效果

烧 `[13]` 后：
- **光照强** → 传感器 DO 变低 → LED_G_PB5 被写 `SET`（灭）
- **光照弱** → 传感器 DO 变高 → LED 被写 `RESET`（亮）
- 用手遮住光敏电阻 → 灯亮；手拿开 → 灯灭。

---

## 2. 引脚与接线（readme 原文）

| 模块 | 引脚 | 说明 |
|---|---|---|
| 光敏 DO（数字输出） | **PA11** | 强光环境输出**低**；弱光输出高 |
| LED_G_PB5 | **PB5** | 用户自定义 LED，低电平亮 |
| 3V3 / GND | 3V3 / GND | 给传感器模块供电 |

> ⚠️ PA11 是 USB 的 DM 引脚，**只接传感器输入**、别在这时插 J1 USB口。

---

## 3. 核心代码（[13] `main.c` 的 `while(1)`）

```c
while (1)
{
    if (HAL_GPIO_ReadPin(GPIOA, Light_DO_Pin) == GPIO_PIN_RESET)   // 读到低 = 光强足够
    {
        HAL_GPIO_WritePin(LED_G_PB5_GPIO_Port, LED_G_PB5_Pin, GPIO_PIN_SET);   // LED 灭
    }
    else if (HAL_GPIO_ReadPin(GPIOA, Light_DO_Pin) == GPIO_PIN_SET) // 读到高 = 光强不够
    {
        HAL_GPIO_WritePin(LED_G_PB5_GPIO_Port, LED_G_PB5_Pin, GPIO_PIN_RESET); // LED 亮
    }
}
```

### 逐词拆英文

| 片段 | 英文原词 | 中文 |
|---|---|---|
| `Light_DO_Pin` | **Light** 光 + **DO** = Digital Output（数字输出）+ Pin | 光敏模块的数字输出脚（PA11） |
| `Light_DO_GPIO_Port` | | 所在端口 GPIOA |
| `LED_G_PB5_Pin` | LED Green + PB5 | 接在 PB5 的自定义绿灯 |
| `LED_G_PB5_GPIO_Port` | | 所在端口 GPIOB |
| `== GPIO_PIN_RESET` | Reset 复位 | 读到**低**（= 光照强） |
| `== GPIO_PIN_SET` | Set 置位 | 读到**高**（= 光弱） |
| `GPIO_PIN_SET` 写入 LED | | 给 LED 写**高** → 灭（这灯低电平亮） |
| `GPIO_PIN_RESET` 写入 LED | | 给 LED 写**低** → 亮 |

### 对比 L5 按键

按键是"按下=高、松开=低"，光敏是"**强光=低、弱光=高**" —— **极性完全相反**。所以判断条件写 `== GPIO_PIN_RESET`，和 L5 的 `== GPIO_PIN_SET` 反过来。

> **记忆锚**：传感器模块的 DO 就是"会看环境的按键"，**它平时输出高还是低，必须从 readme / 原理图查**，不能凭感觉。

---

## 4. 新配置（gpio.c 里怎么配的）

`[13]` 的 `gpio.c` 在 `MX_GPIO_Init()` 里：
```c
GPIO_InitStruct.Pin = Light_DO_Pin;            // PA11
GPIO_InitStruct.Mode = GPIO_MODE_INPUT;        // 输入
GPIO_InitStruct.Pull = GPIO_NOPULL;            // 传感器模块自带输出级，不上下拉
HAL_GPIO_Init(GPIOA, &GPIO_InitStruct);

GPIO_InitStruct.Pin = LED_G_PB5_Pin;           // PB5
GPIO_InitStruct.Mode = GPIO_MODE_OUTPUT_PP;    // 输出推挽
...
HAL_GPIO_Init(LED_G_PB5_GPIO_Port, &GPIO_InitStruct);
```

**CubeMX 点哪里**：
1. PA11 → 点成 `GPIO_Input`，Label 填 **`Light_DO`**
2. PB5 → 点成 `GPIO_Output`，Label 填 **`LED_G_PB5`**，Output level 选 High（灭）
3. `GENERATE CODE`

---

## 5. 只留 3 个必须懂的

1. **DO = Digital Output（数字输出）**：传感器把"光够不够亮"变成 0/1 送出来，芯片只需要 `ReadPin` 读一个 0/1。
2. **读之前要配 `GPIO_Input`**，像 L5 按键一样。
3. **极性由模块决定**：这个模块"强光输出低"。若你写反了（强光时灯反而亮），不是代码错，是判断条件用错电平。

---

## 6. 动手（约 30 分钟）

从你 L5/L6 的工程出发（或用 `[13]` 例程）：
1. CubeMX 配 PA11 输入（Label `Light_DO`）、PB5 输出（Label `LED_G_PB5`、初始 High）；
2. `main.c` 的 `while(1)` 里写上面 6 行；
3. 接传感器：**3V3→3V3、GND→GND、DO→PA11**；模块上通常还有一个 `VCC/AOUT` 脚，数字实验只用 DO；
4. 编译下载：手遮光敏电阻 → 灯亮；松开 → 灯灭。

> ⚠️ 接线前断电；传感器模块 3V3 引脚不要接反。

---

## 7. 小挑战

- **反过来**：改成"光强 → LED 亮、光弱 → LED 灭"。
- **只用一个 if**：去掉 `else if`，用 `else` —— 思考：`else` 里该写 `SET` 还是 `RESET`？

---

## 8. 闭卷验收

**A 级**
1. 光敏模块的 `DO` 是什么英文缩写、中文话？
2. 本例程中**强光**时 DO 输出低还是高？（从 readme 查）
3. `Light_DO_Pin` 是哪个 GPIO 引脚，它属于哪个端口？

**B 级**：只写 `while(1)` 里的 `if`：光弱（DO 高）→ LED 亮；强光（DO 低）→ LED 灭。

---

## 9. 故障速查

| 现象 | 原因 | 怎么办 |
|---|---|---|
| 灯一直不亮/一直亮 | 判断电平写反（把强光当高） | 对照 readme：强光输出低 → 用 `RESET` 判断 |
| 遮住光敏电阻没变化 | DO 没接到 PA11 / 模块没供电 | 查 3V3、GND、DO 接 PA11 |
| 引脚读数乱跳 | 没配输入 / 接错脚 | CubeMX 看 PA11 = GPIO_Input，Label `Light_DO` |
| 编译报 `Light_DO_Pin` 未定义 | Label 没填 / 没重新生成 | CubeMX 重填 Label → `GENERATE CODE` |

---

## 10. 今日一句话

**"光敏 DO 就是一个会看光的按键：强光输出低、弱光输出高；读它和读按键一样用 `HAL_GPIO_ReadPin`，只是判断的电平反过来。"**
