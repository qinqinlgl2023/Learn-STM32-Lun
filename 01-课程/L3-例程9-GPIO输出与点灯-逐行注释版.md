# L3 · 逐行注释版：把一行代码拆成英文单词来看

> 配套 [L3-维修区.md](<D:/dfy-pro/stm32/lessons/L3-维修区.md>)，这份专门讲**代码**。
> 目标：以后看到 `HAL_GPIO_WritePin`，你不查也能拆成 `HAL` + `GPIO` + `Write` + `Pin`，并且推出语义（是写电平，不是读）。
> 依据：野火 [9] 例程 `Core/Src/gpio.c` 的实际生成代码，以及 `Drivers/.../stm32f1xx_hal_gpio.h` 中的函数原型与宏定义。

## 先会拆词（这些英文词会反复出现）

| 英文词 | 中文 | 出现在哪 |
|---|---|---|
| `HAL` | Hardware Abstraction Layer，硬件抽象层 | 所有函数前缀，代表"官方帮你包好的库" |
| `GPIO` | General Purpose Input/Output，通用输入输出口 | 引脚相关的一切 |
| `Pin` | 引脚（一根脚） | 函数第三个参数、`GPIO_PIN_x` |
| `Port` | 端口（一组引脚，PA、PB、PC…） | `GPIOA`、`LED_R_GPIO_Port` |
| `Write` | 写（往外输出电平） | `HAL_GPIO_WritePin` |
| `Read` | 读（读引脚电平） | `HAL_GPIO_ReadPin`（L4 才用） |
| `Toggle` | 翻转（亮变灭、灭变亮） | `HAL_GPIO_TogglePin`（以后用） |
| `Init` | Initialize，初始化/配置 | `MX_GPIO_Init`、`HAL_GPIO_Init` |
| `RESET` / `SET` | 复位 = 低电平 0V / 置位 = 高电平 3.3V | `GPIO_PIN_RESET`、`GPIO_PIN_SET` |
| `PP` | Push-Pull（推挽） | `GPIO_MODE_OUTPUT_PP` |
| `NOPULL` | No pull，无上拉/下拉 | `GPIO_NOPULL` |
| `SPEED` / `FREQ` | 速度 / 频率 | `GPIO_SPEED_FREQ_LOW` |
| `PORT` 时钟 | Ports Clock Enable，打开某个端口的时钟 | `__HAL_RCC_GPIOA_CLK_ENABLE()` |

> **一句话读法**：`HAL_GPIO_WritePin` = "库的" + "引脚模块" + "写" + "引脚" → **给某个引脚写一个电平**。
> `HAL_GPIO_ReadPin` = 库的 + 引脚模块 + 读 + 引脚 → **读取某个引脚当前是高还是低**。
> 动词（Write/Read/Toggle）就是函数的作用；名字里没有的动词，函数不会干。

---

## 第 1 部分：`main.h` 里的 6 行 `#define`（名字从哪来）

```c
/* USER CODE BEGIN Private defines */   // 保护区注释：用户私有宏定义的开始
#define LED_R_Pin GPIO_PIN_1          // #define 名字 值：LED_R_Pin 等价于 GPIO_PIN_1（PA1 的引脚掩码）
#define LED_R_GPIO_Port GPIOA         // LED_R_GPIO_Port 等价于 GPIOA（端口A）
#define LED_G_Pin GPIO_PIN_2          // 绿灯：引脚2
#define LED_G_GPIO_Port GPIOA         // 绿灯：端口A
#define LED_B_Pin GPIO_PIN_3          // 蓝灯：引脚3
#define LED_B_GPIO_Port GPIOA         // 蓝灯：端口A
/* USER CODE END Private defines */     // 用户私有宏定义结束
```

逐行看：

- `#define` 开头带 `#`，是**预处理指令**，不是 C 语句，**末尾不能加分号**。它做的事就是把"名字"和"值"绑定：编译前，凡出现 `LED_R_Pin` 的地方都会被替换成 `GPIO_PIN_1`。
- `GPIO_PIN_1` 后面跟的是 `1`，不是 `PA1` 的字符串，而是 HAL 里定义的一个位掩码（`0x0002`，第 1 位是 1）。它是"选中 1 号引脚"的标记，**不是变量**。
- `GPIOA` 是一个指针，指向 GPIO Port A 的寄存器组，反正你说"端口A"就对了。
- 为什么要有 6 行而不是 3 行？**每根引脚需要两个信息：端口 + 编号。**所以每根脚存两个宏，一共 6 行。
- 你这 6 行**不用手写**。你在 CubeMX 的 `GPIO Label` 填 `LED_R`，CubeMX 就会自动在 `main.h` 生成它。这就是"界面里的标签"和"代码里的宏"的连接。

---

## 第 2 部分：`gpio.c` 里的 `MX_GPIO_Init()` 逐行讲

下面是 [9] 例程里实际的函数体（去掉了空行）：

```c
void MX_GPIO_Init(void)                                     // 定义一个函数，名叫 MX_GPIO_Init，void 表示改成无返回值，括号 void 表示无入参
{                                                           // 函数开始
  GPIO_InitTypeDef GPIO_InitStruct = {0};                   // 声明一个"GPIO 初始化参数"结构体变量，并全部清零
  __HAL_RCC_GPIOC_CLK_ENABLE();                             // 打开 GPIOC 端口的时钟
  __HAL_RCC_GPIOD_CLK_ENABLE();                             // 打开 GPIOD 端口的时钟
  __HAL_RCC_GPIOA_CLK_ENABLE();                             // 打开 GPIOA 端口的时钟（LED 全在 A 口）
  HAL_GPIO_WritePin(GPIOA, LED_R_Pin|LED_G_Pin, GPIO_PIN_RESET);  // 给 A 口的红、绿灯写低电平（RESET）= 让它们亮
  HAL_GPIO_WritePin(LED_B_GPIO_Port, LED_B_Pin, GPIO_PIN_RESET);  // 给 A 口的蓝灯写低电平（RESET）= 让它亮
  GPIO_InitStruct.Pin = LED_R_Pin|LED_G_Pin|LED_B_Pin;      // 选引脚：红|绿|蓝 三根脚一起选中
  GPIO_InitStruct.Mode = GPIO_MODE_OUTPUT_PP;               // 模式：输出，推挽（能主动拉高也能主动拉低）
  GPIO_InitStruct.Pull = GPIO_NOPULL;                       // 上下拉：不用（悬空）
  GPIO_InitStruct.Speed = GPIO_SPEED_FREQ_LOW;              // 速度档：低速（2MHz，点灯够用）
  HAL_GPIO_Init(GPIOA, &GPIO_InitStruct);                   // 把上面填好的参数应用到 GPIOA 端口
}                                                           // 函数结束
```

### 一行一行拆

| 代码 | 拆开读 | 它在干嘛 |
|---|---|---|
| `void MX_GPIO_Init(void)` | `MX` 自定义前缀 + `GPIO` 引脚 + `Init` 初始化 | 定义一个函数，输入"无"，输出"无"。以后 `main` 里调一次就配好引脚 |
| `{ }` | | 函数体起止。**注意：函数定义后面没有分号** |
| `GPIO_InitTypeDef GPIO_InitStruct = {0};` | `GPIO_InitTypeDef` = Type Definition 类型定义；`GPIO_InitStruct` = 变量名；`= {0}` = 全部初值为 0 | 造一个"配置单"，准备往里填 5 个空：Pin / Mode / Pull / Speed / Alternate（没用到的自动为 0） |
| `__HAL_RCC_GPIOC_CLK_ENABLE();` | `__` 前缀代表宏/内部；`HAL` 库；`RCC` Reset and Clock Control 复位与时钟控制；`GPIOC` 端口C；`CLK` 时钟；`ENABLE` 启用 | **给 GPIOC 端口通电**（开时钟）。芯片按模块供电，不开时钟翻转引脚不会有反应。这行翻成人话：**"打开 C 口的电闸"** |
| `__HAL_RCC_GPIOD_CLK_ENABLE();` | 同上，端口改成 `GPIOD` | 给 D 口通电（虽然例程没用到，CubeMX 习惯性打包） |
| `__HAL_RCC_GPIOA_CLK_ENABLE();` | 同上，端口改成 `GPIOA` | **给 A 口通电**——LED 都接在 A 口，这一行必须开 |
| `HAL_GPIO_WritePin(GPIOA, LED_R_Pin\|LED_G_Pin, GPIO_PIN_RESET);` | `WritePin` = 写引脚；括号里 3 个参数 = 哪个端口、哪根脚、写什么电平 | 把 A 口的**红、绿**一起写成低电平（RESET），灯立刻亮 |
| `HAL_GPIO_WritePin(LED_B_GPIO_Port, LED_B_Pin, GPIO_PIN_RESET);` | 同上，端口用宏 `LED_B_GPIO_Port`（= GPIOA），脚用 `LED_B_Pin`（= PIN_3） | 把蓝灯也写低，亮 |
| `GPIO_InitStruct.Pin = LED_R_Pin\|LED_G_Pin\|LED_B_Pin;` | `.` 是"取结构体里的成员"；`\|` 是"或"，把三个值并在一起 | 往配置单的"Pin"格子里填：**同时选这三根脚** |
| `GPIO_InitStruct.Mode = GPIO_MODE_OUTPUT_PP;` | `Mode` 模式；`MODE` 模式；`OUTPUT` 输出；`PP` Push-Pull 推挽 | 往"Mode"格子填：输出 + 推挽 |
| `GPIO_InitStruct.Pull = GPIO_NOPULL;` | `Pull` 上下拉；`NOPULL` 不拉 | 往"Pull"格子填：不用上下拉电阻 |
| `GPIO_InitStruct.Speed = GPIO_SPEED_FREQ_LOW;` | `Speed` 速度；`FREQ` Frequency 频率；`LOW` 低 | 往"Speed"格子填：低速档 |
| `HAL_GPIO_Init(GPIOA, &GPIO_InitStruct);` | `Init` 初始化；`&` 取地址 | 把配置单交给 HAL，让它**真正去写 A 口的寄存器**。上一步填的格子只是纸面，这一步才生效 |

### 三个容易卡住的细节

1. **为什么先 `WritePin` 再 `HAL_GPIO_Init`？**
   顺序是 CubeMX 排的。`WritePin` 先给引脚定初始电平（拉低），`HAL_GPIO_Init` 再把引脚设成输出模式。这样引脚**一变成输出就是低电平**，灯不会先闪一下。反着来短时间会有毛刺。
2. **`&GPIO_InitStruct` 前面的 `&` 是什么？**
   意思是"把这个结构体所在的**地址**交给函数"。函数拿到地址就能改/读里面的内容。去掉 `&` 会编译报错（类型不匹配）。
3. **`LED_R_Pin|LED_G_Pin` 的 `|` 不是"或者"判断，是"按位或"。**
   三个宏各自只占一个二进制位（`0x0002`、`0x0004`、`0x0008`），"或"在一起就得到"同时选中三个引脚"的值 `0x000E`。

---

## 第 3 部分：拆一条命令的所有参数

以你写的那句为例：

```c
HAL_GPIO_WritePin(GPIOA, LED_R_Pin | LED_B_Pin, GPIO_PIN_SET);   // 写 A 口红、蓝两脚为高电平
```

- `HAL_GPIO_WritePin` → 读法见上表
- 第 1 个参数 `GPIOA` → **端口**：对哪一组引脚动手
- 第 2 个参数 `LED_R_Pin | LED_B_Pin` → **引脚**：对哪根/哪些脚动手
- 第 3 个参数 `GPIO_PIN_SET` → **电平**：写成高还是低
- 行尾分号 `;` → 语句结束，必须有

**参数顺序的记忆：** 先后写下 **端口 → 引脚 → 电平**。三个参数都用英文逗号 `,` 分隔，最后用分号 `;` 结束。

对应函数原型（来自正式头文件）：

```c
void HAL_GPIO_WritePin(GPIO_TypeDef *GPIOx, uint16_t GPIO_Pin, GPIO_PinState PinState);
```

原型里每项的含义：

- `void` → 没有返回值（只干活，不回报结果）
- `GPIO_TypeDef *GPIOx` → 指向一个 GPIO 端口结构体的指针，`x` 只是占位符（A/B/C…）
- `uint16_t GPIO_Pin` → 无符号 16 位整数，装引脚掩码；16 位对应一个端口的 16 根脚，所以一脚占一位
- `GPIO_PinState PinState` → 枚举类型，只能填 `GPIO_PIN_RESET` 或 `GPIO_PIN_SET`

同类的还有：

```c
GPIO_PinState HAL_GPIO_ReadPin(GPIO_TypeDef *GPIOx, uint16_t GPIO_Pin);      // 读引脚电平，返回 HIGH/LOW 状态
void HAL_GPIO_TogglePin(GPIO_TypeDef *GPIOx, uint16_t GPIO_Pin);             // 翻转引脚电平（亮↔灭）
```

- `ReadPin` 里有 **Read = 读**，返回值是"当前电平"，所以它不会改变引脚；
- `TogglePin` 里有 **Toggle = 翻转**，你只要告诉它哪根脚，它自己把高低反过来。

---

## 第 4 部分：你自己要写的那几行（`main.c` 保护区）

```c
  /* USER CODE BEGIN 2 */                                        // 保护区开始：只在这两行之间写，重新生成不丢
  HAL_GPIO_WritePin(GPIOA, LED_R_Pin | LED_B_Pin, GPIO_PIN_SET);   // 写红、蓝两脚为高电平 = 灭红、蓝
  HAL_GPIO_WritePin(LED_G_GPIO_Port, LED_G_Pin, GPIO_PIN_RESET);  // 写绿灯为低电平 = 绿常亮
  /* USER CODE END 2 */                                          // 保护区结束
  // ↑ 之后通常还有一个 while (1) { } 空转循环，程序停在那，保持当前输出
```

为什么这两行就够？

1. `MX_GPIO_Init()` 在 `main` 更前面已经执行过，把三根脚都配成了输出、并且拉低（三灯全亮）。
2. 到了 `USER CODE BEGIN 2` 你这两句：把红、蓝改成高电平 → 灭；绿保持低 → 亮。
3. 结果就是"只剩绿灯常亮"。**你只改了电平，没改引脚配置**，所以不需要再动 `gpio.c`。

---

## 第 5 部分：`main.c` 开头那几行，顺带和 L2 对上

```c
int main(void)             // 程序入口：int 是返回值类型（整数），void 是"没有入参"
{                          // 主函数开始
  HAL_Init();              // HAL_Init = HAL 库初始化：先让 HAL 库自己准备好
  SystemClock_Config();    // System Clock Config = 系统时钟配置：把 HCLK 设成 72MHz（L3 配置的时钟树）
  MX_GPIO_Init();          // MX_GPIO_Init = 引脚初始化（就是上面第 2 部分那个函数）
  /* USER CODE BEGIN 2 */  // ======= 你的保护区开始 =======
  // ...这里放你自己的代码...
  /* USER CODE END 2 */    // ======= 你的保护区结束 =======
  while (1)                // 死循环：条件 1 永远成立，程序停在这，保证不退出
  {                        // 循环体开始
    /* USER CODE BEGIN 3 */ // 另一个保护区：需要重复执行的代码写这里
    /* USER CODE END 3 */   // 保护区结束
  }                        // 循环体结束（实际代码里循环开始后面还夹着 WHILE 保护区的两行注释）
}                          // 主函数结束
```

- `HAL_Init` 里的 `Init` = 初始化，`HAL` = 硬件抽象层；
- `SystemClock_Config` 里 `Config` = Configuration 配置，`SystemClock` = 系统时钟；
- 所有像 `MX_GPIO_Init()` 这种"名字后面跟括号、括号里没有东西"的，都是**调用一个函数**；
- `while (1)` 意思是"条件永远真（1 是真），所以无限循环"。**程序不能从 `main` 返回**，一返回芯片就不知道该干嘛了。所以这里放个无限空转。

---

## 速查卡：看到英文前缀/后缀先这样猜

| 你看到的 | 先猜它是 |
|---|---|
| `HAL_xxx` | HAL 库函数（官方封装好的驱动） |
| `__HAL_xxx`（两个下划线） | HAL 库的底层宏，通常是直接改寄存器 |
| `MX_xxx_Init` | CubeMX 自动生成的初始化函数 |
| `__HAL_RCC_GPIOA_CLK_ENABLE` | 打开 GPIOA 端口时钟（`CLK`=Clock，`ENABLE`=使能） |
| `GPIO_PIN_RESET` / `GPIO_PIN_SET` | 低电平 0 / 高电平 1 |
| `GPIO_MODE_OUTPUT_PP` | 输出 + 推挽 |
| `GPIO_SPEED_FREQ_LOW` | 翻转速度低档 |
| `GPIO_NOPULL` | 上拉下拉都不接 |
| `GPIO_InitTypeDef` | 一块"配置单"的结构体类型（Type Definition） |

**一句话：函数名先看动词（Write/Read/Toggle/Init/Config/Enable），动词告诉你它干什么；动词后面紧跟的名词告诉你它是哪一类（Pin/Clock/GPIO）。**
