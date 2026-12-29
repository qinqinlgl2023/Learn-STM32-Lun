# L5 · 例程 11《GPIO 输入与按键开关灯》

> 对应例程：`2-配套程序\2-配套程序_20261113\[11] GPIO输入与按键开关灯`
> 先修：L3（输出、低电平亮）、L4（`while(1)`、`HAL_Delay`）
> 预计用时：2.5 小时（读 readme 15min → 看现象 15min → 拆代码 40min → CubeMX 配置 30min → 动手写 40min → 闭卷 20min）

---

## 0. 今天学什么：**让芯片"听"按键**

之前都是芯片"往外说"（写电平让灯亮）。今天反过来：**芯片要"往里读"按键的状态**。

你要学 3 个新东西：

1. `GPIO input`：把引脚设成"输入"——让它读外面的电平，而不是往外写
2. `HAL_GPIO_ReadPin(...)`：读某个引脚现在是高还是低
3. `if (...) { ... } else if (...) { ... }`：如果……就……；否则如果……就……

---

## 1. 先看效果

烧进例程 `[11]` 后：

- 上电：**三盏灯全灭**
- 按下 **KEY1** → **三盏灯全亮**
- 按下 **KEY2** → **三盏灯全灭**
- 松手后状态**保持**（不会自己变回去）

---

## 2. 硬件：这块板上的按键

看 `Doc\readme.txt`：

| 按键 | 引脚 | 按下时电平 | 说明 |
|---|---|---|---|
| KEY1 | PA0 | **高** | 核心板默认**下拉**，按下变高 |
| KEY2 | PC13 | **高** | 核心板默认**下拉**，按下变高 |
| NRST | NRST | 低 | 复位键，不归代码管 |

**什么叫"下拉"？**
引脚悬空时，有个电阻把它拉到地（0V = 低）。不按 = 低；按下去 = 接到电源 = 高。
这很重要——**如果引脚悬空没人管，读到的值会乱跳**（就像你伸手去摸一个空中飘着的东西，摸不准）。所以芯片里开一个"下拉"把空闲状态定成低，按下去才是高。

> 记忆锚：**"下拉 = 平时 0V（低）；按下 = 3.3V（高）。"**
> 注意：不是所有按键都这样。**高电平亮 / 高电平触发，跟 L3/L4 的 LED 正好相反**——所以每条规则都要从 readme / 原理图来，不能凭感觉。

---

## 3. 找源码

`[11] GPIO输入与按键开关灯\` 下：

| 看什么 | 文件 |
|---|---|
| 功能、接线、按键状态 | `Doc\readme.txt` |
| 按键宏名（如 `KEY1_Pin`） | `Core\Inc\main.h` |
| **按键的引脚配置** | `Core\Src\gpio.c` 的 `MX_GPIO_Init()` 里（L5 新增） |
| **读按键 + 判断**逻辑 | `Core\Src\main.c` 的 `while (1)` 里 |

---

## 4. 核心代码：`while (1)` 里的 `if / else if`

```c
  while (1)
  {
    /* USER CODE BEGIN WHILE */
    if (HAL_GPIO_ReadPin(GPIOA, KEY1_Pin) == GPIO_PIN_SET)                 // 如果读到 KEY1 是高电平（= 按下了）
    {
      HAL_GPIO_WritePin(GPIOA, LED_R_Pin | LED_G_Pin | LED_B_Pin, GPIO_PIN_RESET);   // 就把三盏灯都写低 = 全亮
    }
    else if (HAL_GPIO_ReadPin(GPIOC, KEY2_Pin) == GPIO_PIN_SET)            // 否则，如果读到 KEY2 是高电平
    {
      HAL_GPIO_WritePin(GPIOA, LED_R_Pin | LED_G_Pin | LED_B_Pin, GPIO_PIN_SET);     // 就把三盏灯都写高 = 全灭
    }
    /* USER CODE END WHILE */
  }
```

### 逐句拆成英文单词

### 4.1 `if ( 条件 ) { 做点什么 }`

| 片段 | 英文 | 中文 | 作用 |
|---|---|---|---|
| `if` | if | 如果 | 条件判断：括号里为真才执行后面大括号的内容 |
| `( ... )` | 括号里 | 条件 | 必须能判成"真 / 假" |
| `{ ... }` | 花括号 | 执行块 | 条件成立时执行的多条语句包在一起 |
| `else if` | 否则、如果 | 再试一个条件 | 上一个条件**不成立**时才检查这个 |
| `else` | 否则 | 兜底 | 上面的都不成立就做这里的 |

> 每个 `if / else if` 的**括号里**条件、**大括号里**动作；**`if` 后面没有分号**（有分号就变成"空动作"，逻辑全断）。大括号 `}` 后面也没有分号。

### 4.2 `HAL_GPIO_ReadPin(端口, 引脚)`

| 片段 | 英文 | 中文 | 作用 |
|---|---|---|---|
| `HAL` | Hardware Abstraction Layer | 硬件抽象层 | 官方库 |
| `GPIO` | General Purpose Input/Output | 通用输入输出 | 引脚模块 |
| **`Read`** | **读** | **读出来** | 这就是和 `Write` 的区别！Write 往外写，Read 往里读 |
| `Pin` | 引脚 | 引脚 | 读哪根脚 |
| `(GPIOA, KEY1_Pin)` | | | 端口 A 的 KEY1 引脚 |

对比记忆：
- `HAL_GPIO_WritePin(GPIOA, LED_R_Pin, GPIO_PIN_RESET);` → 往外**写**一个电平
- `HAL_GPIO_ReadPin(GPIOA, KEY1_Pin)` → 往里**读**一个电平（是 `= ...` 拿到值的）

函数原型（`stm32f1xx_hal_gpio.h`）：

```c
GPIO_PinState HAL_GPIO_ReadPin(GPIO_TypeDef *GPIOx, uint16_t GPIO_Pin);
```

- 前面的 `GPIO_PinState` 是**返回值类型**（它读完会给你一个值）
- 对比 `WritePin` 前面是 `void`（不返回东西）
- 所以 Read 能放进 `if ( ... == GPIO_PIN_SET )` 里比较，Write 不行。

### 4.3 `== GPIO_PIN_SET`：判断"是不是高"

| 写法 | 英文 | 意思 |
|---|---|---|
| `=` | assign | **赋值**：把右边装进左边。像 `x = 5` |
| `==` | equal | **比较**：左边和右边是不是相等，结果是"真/假" |

⚠️ **这两个一个是单个等号、一个是两个等号**，最容易写错：
- `HAL_GPIO_ReadPin(...) == GPIO_PIN_SET` 意思是"读出来的值等不等于高电平"
- 写成 `= GPIO_PIN_SET` 编译器会报错，或者自己悄悄改掉你的值（很危险）

---

## 5. 新知识：引脚配置「输入 + 下拉」

打开例程 `[11]` 的 `gpio.c`，`MX_GPIO_Init()` 里多了两段（对比 L3 只有 LED 输出）：

```c
  /*Configure GPIO pin : KEY2_Pin */
  GPIO_InitStruct.Pin = KEY2_Pin;             // 配置单填：KEY2 引脚
  GPIO_InitStruct.Mode = GPIO_MODE_INPUT;     // 模式：输入（不是输出！）
  GPIO_InitStruct.Pull = GPIO_PULLDOWN;       // 上下拉：下拉（平时拉低）
  HAL_GPIO_Init(KEY2_GPIO_Port, &GPIO_InitStruct);   // 把配置应用到 KEY2 所在端口（GPIO 口）

  /*Configure GPIO pin : KEY1_Pin */
  GPIO_InitStruct.Pin = KEY1_Pin;             // KEY1
  GPIO_InitStruct.Mode = GPIO_MODE_INPUT;     // 输入
  GPIO_InitStruct.Pull = GPIO_PULLDOWN;       // 下拉
  HAL_GPIO_Init(KEY1_GPIO_Port, &GPIO_InitStruct);
```

### 英文拆词

| 片段 | 英文原词 | 中文 |
|---|---|---|
| `GPIO_MODE_INPUT` | Mode + Input | 模式 = 输入 |
| `GPIO_PULLDOWN` | Pull-Down | 下拉（拉向低电平） |
| `GPIO_PULLUP` | Pull-Up | 上拉（拉向高电平） |
| `GPIO_NOPULL` | No Pull | 不上下拉（悬空） |
| `KEY1_Pin` | Key 1 Pin | 按键 1 的引脚 |
| `KEY1_GPIO_Port` | Key 1 GPIO Port | 按键 1 所在端口 |

**上拉 vs 下拉**一句话：
- **上拉（PULLUP）**：平时把引脚拉到 **高**；按键接 GND，按下变低 → 那种电路"按下 = 低"
- **下拉（PULLDOWN）**：平时把引脚拉到 **低**；按键接 VCC，按下变高 → 这块板就是这种

> 到底选哪个，**看原理图 / readme**。这块板 KEY1/KEY2 按下是高，所以选 `PULLDOWN`。

### 屏幕操作（CubeMX）

1. 在引脚图上把 **PA0** 点成 **`GPIO_Input`**，Label 填 `KEY1`；
2. 把 **PC13** 点成 **`GPIO_Input`**，Label 填 `KEY2`；
3. 在 `GPIO` 设置里，KEY1 / KEY2 的 **GPIO Pull-up/Pull-down** 都选 **Pull-down**；
4. `GENERATE CODE`。

---

## 6. 原理只留 3 点

### ① 输入 = "听"，输出 = "说"

- 输出（L3）：芯片决定引脚是 0V 还是 3.3V。
- 输入（今天）：**别人**决定引脚是 0V 还是 3.3V（按键把引脚接到电源或地），芯片只是"读"出来。
- 同一个引脚不能既当输入又当输出——所以 CubeMX 里要明确选 **Input** 还是 **Output**。

### ② 下拉电阻 = 给按键定"空闲状态"

悬空时读出来的值是随机的。下拉把空闲状态定成 0V（低），按下去才变 3.3V（高）。这样 `ReadPin == GPIO_PIN_SET` 就等价于"按下了"。

### ③ `if / else if` 是"按顺序问问题"

程序在 `while(1)` 里一遍遍地跑：

```
读 KEY1，是高吗？ → 是：点亮三灯，不再看 KEY2
               → 否：再看 KEY2，是高吗？ → 是：熄灭三灯
```

- `else if` 只有在上面条件**不成立**时才会被检查。
- 如果 KEY1 一直按着，每次循环都走"亮"，所以灭不掉；松开 KEY1 后 KEY2 才能起作用。

---

## 7. 动手（约 40 分钟）

从你 L4 的工程出发：

### 7.1 CubeMX 配按键

- PA0 → `GPIO_Input`，Label `KEY1`，Pull = **Pull-down**
- PC13 → `GPIO_Input`，Label `KEY2`，Pull = **Pull-down**
- 三盏灯的 PA1/PA2/PA3 保持 `GPIO_Output` + `Output level = High`（全灭）
- `GENERATE CODE`

### 7.2 在 `main.c` 的 `while(1)` 里写判读

把上节课的流水灯代码删掉，换成：

```c
  while (1)
  {
    /* USER CODE BEGIN WHILE */
    if (HAL_GPIO_ReadPin(GPIOA, KEY1_Pin) == GPIO_PIN_SET)                             // KEY1 按下（高）
    {
      HAL_GPIO_WritePin(GPIOA, LED_R_Pin | LED_G_Pin | LED_B_Pin, GPIO_PIN_RESET);     // 三灯全亮
    }
    else if (HAL_GPIO_ReadPin(GPIOC, KEY2_Pin) == GPIO_PIN_SET)                        // KEY2 按下（高）
    {
      HAL_GPIO_WritePin(GPIOA, LED_R_Pin | LED_G_Pin | LED_B_Pin, GPIO_PIN_SET);       // 三灯全灭
    }
    /* USER CODE END WHILE */
  }
```

### 7.3 编译、下载、看现象

- `0 Error(s)` → `Verify OK`
- 上电三灯灭 → 按 KEY1 三灯亮 → 按 KEY2 三灯灭

---

## 8. 小挑战（可选）

1. **反着来**：让 KEY1 亮 **绿灯**、KEY2 灭 **绿灯**（只动绿脚）。提示：改 `LED_*_Pin` 的组合。
2. **挑战**：按下 KEY1 只亮 **红灯**，按下 KEY2 只亮 **蓝灯**，不按 KEY1/KEY2 就全灭。提示：关键词 `else { 全灭 }`。

---

## 9. 闭卷验收

**A 级（必须会）**

1. `HAL_GPIO_ReadPin` 和 `HAL_GPIO_WritePin` 哪个是"读"、哪个是"写"？从英文单词怎么认出来？
2. 为什么 KEY1 / KEY2 要配成 `GPIO_PULLDOWN`？不配会怎样？
3. `if (...) { }` 的括号里写的是什么？为什么 `if` 不需要分号？
4. 这块板上 KEY1 按下是低还是高？LED 亮是低还是高？

**B 级（挑战）**

> 只写 `while(1)` 里的 `if/else if/else`：KEY1 按下 → 只亮红灯；KEY2 按下 → 只亮绿灯；都不按 → 三灯全灭。

---

## 10. 故障速查

| 现象 | 原因 | 怎么办 |
|---|---|---|
| 不按按键灯也自己在闪/乱跳 | 按键引脚悬空（没配下拉）或配成了上拉 | GPIO Pull 选 `Pull-down` |
| 按了没反应 | 引脚配成了输出 / 没 `ReadPin` / KEY1 和 KEY2 的端口写错 | 核对 PA0=KEY1（GPIOA）、PC13=KEY2（GPIOC） |
| 按 KEY1 亮灯，松手马上又灭 | 你的代码可能是 `while` 碰到 `else` 分支就熄灭（或按键一直按着） | 确认按键电路是"按下=高"、readme 说松手保持 |
| 一直亮/一直灭，永远变不了 | `if` 里条件写成 `= GPIO_PIN_SET` 或比较符号方向 | 必须写 `==` |
| 编译报 `KEY1_Pin` undefined | 没在 CubeMX 填 Label 或没重新生成 | CubeMX 重填 Label → GENERATE CODE |
| 按 KEY2 不灭 | 先按着 KEY1（else if 没机会执行） | 松开 KEY1 再按 KEY2，或用各自的 if |

---

## 11. 今日一句话

**"输入 = 芯片去读（`ReadPin`）；要判断就 `if (读出来的值 == 期望值) { 做什么 }`；按键引脚要用电平规则（这块板下拉 + 按下为高）来配。"**
