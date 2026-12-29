# L3 · 维修区：第一次用 CubeMX 点亮三盏灯

> 这一版是**零基础口语版**：不要求你会寄存器、懂电路、背术语。
> 你只要跟着做，手上三盏灯亮起来，就算完成 90%。
> 原来的"原理党深水版"我留了一个附录在最后，学有余力再翻，不影响今天。

## 今天只要达成 3 件事

1. 在 CubeMX 里把 PA1、PA2、PA3 三根脚设成"输出"；
2. 生成代码 → Keil 编译 → DAP 烧进板子；
3. 看到 **红、绿、蓝三盏灯全亮**，并且能说出"为什么写 0 才是亮"。

预计用时：先做完上面 3 件大约 1.5 小时；剩下的时间再练"只留绿灯亮"和问答。

---

## 第 0 步：开始前先认清你手里的板子

板子上有 **4 颗灯**：

- **LED4 红色电源灯**：一开电源就亮，**不归代码管**。它亮只说明"板子通电了"。
- **LED1 红、LED2 绿、LED3 蓝**：这三颗是代码能控制的，分别接在芯片的 **PA1、PA2、PA3** 三个引脚上。

记住一对关系，后面所有代码都靠它：

| 你想让灯… | 要写的电平 |
|---|---|
| 亮 | **低电平**（`GPIO_PIN_RESET`） |
| 灭 | **高电平**（`GPIO_PIN_SET`） |

**为什么反着来？** 这三颗灯的电路是"电源 3.3V 一直挂在灯的一头，另一头接芯片引脚"。芯片引脚写 0V 时，电路两头有电压差，电流流过，灯亮；引脚写 3.3V 时，两头一样高，没电流，灯灭。

> 一句话记忆：**"低电平 = 把电流放下来 = 亮；高电平 = 把电流堵回去 = 灭。"**
>
> 对比你之前玩的蜂鸣器（PA6）：蜂鸣器是**高电平响**。所以同一个 `GPIO_PIN_RESET`，对 LED 是"开"，对蜂鸣器是"关"。**板子不同、电路不同，"开/关"跟着变，不能死记一个。**

---

## 第 1 步：CubeMX 里配三根引脚（约 30 分钟）

打开 L2 那个空工程（[8] 的空骨架）。如果你之前建的是自己的工程，用你自己的工程也行。

### 1.1 在引脚图上找到 PA1、PA2、PA3

- 打开 CubeMX，看到芯片引脚图。
- 在引脚图上找到 **PA1**，鼠标左键点一下；弹出菜单里选 **`GPIO_Output`**。
- 再对 **PA2**、**PA3** 各做一次。

这一步的意思很简单：**告诉 CubeMX"这三根脚我要当输出用"**。之前 L2 的空工程只开了时钟、没配引脚，所以三灯全灭。

### 1.2 给引脚起名字（很重要）

右侧 `Pinout & Configuration` 面板里会出现 `PA1`、`PA2`、`PA3` 三个配置项。逐个点开，在 **`GPIO Label`** 里填：

- PA1 → `LED_R`
- PA2 → `LED_G`
- PA3 → `LED_B`

**小规矩**：只写英文、不要空格、不要中文。这名字会变成后面代码里的 `LED_R_Pin` 之类。

### 1.3 确认 4 个下拉框

在同一个 `GPIO` 设置里，三根脚都核对成：

| 设置项 | 选什么 |
|---|---|
| GPIO output level（输出电平） | **Low** |
| GPIO mode（模式） | **Output Push Pull** |
| GPIO Pull-up/Pull-down | **No pull-up and no pull-down** |
| Maximum output speed | **Low** |

**为什么是 Low 电平？** 因为上面说过三灯低电平亮，所以一上电就输出低电平，让灯直接亮。
**为什么是 Push Pull？** 这是最普通、最"有劲"的输出方式：想高就高、想低就低。

> 你可能会看到一个项目被 CubeMX 标成 `Output level = Low` 就代表"亮"，别被英文 Low（低）和"灭"搞混。你只要记住：**Low = 0V = 灯亮，High = 3.3V = 灯灭。**

### 1.4 重新生成代码

- 点右上角 **`GENERATE CODE`**。
- 看到 "Code Generation" 成功提示再关。
- 它会在 `Core/Inc/main.h` 里自动多出 6 行 `#define`，在 `Core/Src/gpio.c` 里多出 15 行初始化代码。**你不用手写这些。**

---

## 第 2 步：Keil 编译 + DAP 烧录（约 30 分钟）

### 2.1 打开 Keil 工程

- 去 `MDK-ARM\Fire_F103.uvprojx` 双击打开（或从 CubeMX 生成后自动打开）。
- 右上角工具栏点 **Rebuild**（一个三角+箭头图标，或菜单 `Project → Rebuild`）。

### 2.2 看结果

- 最下方 `Build Output` 窗口最后应出现 **`0 Error(s)`**。
- 出现 Error 先别慌，跳到本文最后"常见报错速查"。

### 2.3 烧录

- DAP 用 4 根线接板子，**只插 J6 供电，不要插 J1**（L1/L2 反复说过）。
- Keil 里点 **`Download`**（F8 图标，向下的箭头）。
- 看 Build Output 出现：
  ```
  Erase Done.
  Programming Done.
  Verify OK.
  ```

### 2.4 看现象

- **红、绿、蓝三颗灯全亮，常亮不闪** → 成功，L3 过关。
- **三颗全灭** → 十有八九是 `.ioc` 没配对或没重新 `GENERATE CODE` 就编译了；回第 1 步重来。
- 电源灯 LED4 亮着是正常的，它本来就该亮。

---

## 第 3 步：读懂刚生成的几行代码（约 20 分钟）

不需要你写，只要"认得出"。

### 3.1 这 6 行名字从哪来的

打开 `Core/Inc/main.h`，你会看到：

```c
#define LED_R_Pin GPIO_PIN_1
#define LED_R_GPIO_Port GPIOA
#define LED_G_Pin GPIO_PIN_2
#define LED_G_GPIO_Port GPIOA
#define LED_B_Pin GPIO_PIN_3
#define LED_B_GPIO_Port GPIOA
```

什么意思：

- **`#define 名字 值`** 不是变量，是"起外号"。编译前，代码里出现 `LED_R_Pin`，会被自动替换成 `GPIO_PIN_1`。
- 后面没有分号（加了反而报错）。
- 之所以能生成这 6 行，是因为你在 CubeMX 里填了 `LED_R/G/B` 三个 Label。**这就是"标签"和"代码"的连接点。**

### 3.2 这 5 行是在告诉芯片"这几根脚当输出"

打开 `Core/Src/gpio.c`，找到 `MX_GPIO_Init()`，你会看到：

```c
GPIO_InitStruct.Pin = LED_R_Pin|LED_G_Pin|LED_B_Pin;
GPIO_InitStruct.Mode = GPIO_MODE_OUTPUT_PP;
GPIO_InitStruct.Pull = GPIO_NOPULL;
GPIO_InitStruct.Speed = GPIO_SPEED_FREQ_LOW;
HAL_GPIO_Init(GPIOA, &GPIO_InitStruct);
```

不用背。只要知道：**`GPIO_MODE_OUTPUT_PP` 对应你选的下拉框"Output Push Pull"，`LPIO_SPEED_FREQ_LOW` 对应 "Low"**。有个别名字和你界面里不一定 100% 像，正常，都是 CubeMX 自己翻译的。

### 3.3 这三行是真正把灯拉低的命令

同样是 `gpio.c`，`MX_GPIO_Init()` 开头：

```c
HAL_GPIO_WritePin(GPIOA, LED_R_Pin | LED_G_Pin, GPIO_PIN_RESET);
HAL_GPIO_WritePin(LED_B_GPIO_Port, LED_B_Pin, GPIO_PIN_RESET);
```

这行读作：**"向 GPIOA 的 LED_R 和 LED_G 写一个低电平（RESET），把红绿灯拉低。"**

- `HAL_GPIO_WritePin(哪个端口, 哪根引脚, 写成高还是低)` 就是写电平的函数。
- `GPIO_PIN_RESET` = 低 = 亮。
- 我们能改灯，靠的就是这个函数。

---

## 第 4 步：在 `USER CODE BEGIN 2` 里写自己的亮灭

这是唯一需要你自己动手写代码的地方。打开 `Core/Src/main.c`，找到：

```c
  /* USER CODE BEGIN 2 */

  /* USER CODE END 2 */
```

在 `BEGIN 2` 和 `END 2` 之间写：

```c
  HAL_GPIO_WritePin(GPIOA, LED_R_Pin | LED_B_Pin, GPIO_PIN_SET);  // 灭掉红、蓝
  HAL_GPIO_WritePin(LED_G_GPIO_Port, LED_G_Pin, GPIO_PIN_RESET); // 绿灯常亮
```

保存、重建、下载。

**现象**：上电后，红灯和蓝灯灭，**只剩绿灯常亮**。

> 一定要写在 `/* USER CODE BEGIN 2 */` 和 `/* USER CODE END 2 */` 之间。
> 写在 `MX_GPIO_Init()` 函数里，下次 CubeMX 重新生成时会被删掉（L2 讲过的"承重墙"）。

---

## 第 5 步：三个必须记住的 C 小知识（约 10 分钟）

只讲够用的：

1. **分号 `;` 是句号。**
   一条命令写完要分号，比如 `HAL_Init();`。但 `if (...) { }`、`while (...) { }`、`#define ...` **不加分号**。
2. **`#define` 是起外号。**
   `#define LED_R_Pin GPIO_PIN_1` 意思就是"以后看到 `LED_R_Pin`，就理解成 `GPIO_PIN_1`"。不是变量，没有分号。
3. **函数调用 = 名字 + 括号。**
   `HAL_GPIO_WritePin(GPIOA, LED_R_Pin, GPIO_PIN_RESET);` 括号里放三个"参数"：哪个端口、哪根脚、什么电平。括号后加 `;`。

---

## 常见报错速查（遇到再看）

| 看到什么 / 发生什么 | 大概率原因 | 怎么办 |
|---|---|---|
| 编译报 `LED_R_Pin` 找不到 | CubeMX 没填 Label，或没重新生成 | 回 CubeMX 填 `LED_R` 等，再 `GENERATE CODE` |
| 三灯全灭 | 引脚没配，或没重新生成就编译 | 回第 1 步核对；生成后再 Rebuild、Download |
| 只亮 1~2 盏 | `.ioc` 里只配了部分脚，或代码里漏了一根 | 对照第 1 步三根都配 |
| 下载后没变化 | 还没烧进去 | 看 Keil 是否 `Verify OK`；DAP 线与供电都确认 |
| 灯微亮 / 乱闪 | Mode 选成了开漏之类 | 改回 `Output Push Pull` |
| 灯上电瞬间闪一下 | 初始化顺序问题 | 知道就行，不要求你现在改 |
| 改了代码但生成后丢了 | 写错保护区 | 只写 `BEGIN 2` / `END 2` 之间 |

---

## 闭卷验收（合上讲义再答）

**A 级（必须会）**

1. PA1、PA2、PA3 三根脚分别控制哪颗灯？电源灯是哪颗？
2. 想让绿灯亮，写 `GPIO_PIN_RESET` 还是 `GPIO_PIN_SET`？为什么？
3. 说出你今天"用 CubeMX 配引脚 → 生成 → Keil 编译 → DAP 下载"这四步的先后顺序。

**B 级（挑战，先自己写再对答案）**

> 从空工程出发，只在 `USER CODE BEGIN 2` 里写代码，实现：**上电后红灯和蓝灯熄灭，只剩绿灯常亮**。
>
> 提示：先用 `HAL_GPIO_WritePin` 把红、蓝设为 `GPIO_PIN_SET`，再把绿设为 `GPIO_PIN_RESET`。

**C 级（有余力才做，想不通可以跳过）**

1. 为什么 `HAL_GPIO_WritePin(..., GPIO_PIN_RESET)` 反而让 LED 亮？
2. 同一句 `GPIO_PIN_RESET`，对 LED 是开，对蜂鸣器是关，为什么？

---

## 今日一句话总结

**"CubeMX 只管把引脚设成输出，真正让灯亮的是 `HAL_GPIO_WritePin(..., GPIO_PIN_RESET)` 这一句；三盏灯都是低电平亮。"**

---

## 下节课预告

L4：**`HAL_Delay` 与流水灯**。你会学到为什么灯能"一闪一闪"、为什么按住按键时另一盏灯会失聪——那都是"阻塞"在捣鬼。L3 内容先消化，不着急。

---

## 附录：给"想多啃一点"的同学（可跳过）

- **推挽 vs 开漏**：推挽 = 能主动拉高也能主动拉低；开漏 = 只会拉低，高电平要靠外部上拉电阻。点灯用推挽，I2C 用开漏。
- **速度 Low 是什么**：指引脚翻转速度档位（约 2MHz），不是闪灯频率。点灯选 Low 足够。
- **灌电流**：LED 阳极接 3.3V，芯片引脚当"出口"，电流从电源流进引脚叫灌电流。
- **寄存器**：`HAL_GPIO_WritePin` 底层去写 `BSRR` 寄存器；L21 才讲，今天不用懂。

---

## 附录：文件位置（查资料用）

| 用途 | 路径 |
|---|---|
| 本讲义 | `D:\dfy-pro\stm32\lessons\L3-维修区.md` |
| [9] 例程（zip 内） | `D:\野火小智STM32F103C8_HAL库实战资料与课件\2-配套程序\2-配套程序_20261113.zip` → `[9] GPIO输出与点灯\` |
| 硬件规格书 / 原理图 | `D:\野火小智STM32F103C8_HAL库实战资料与课件\1-硬件资料` |
