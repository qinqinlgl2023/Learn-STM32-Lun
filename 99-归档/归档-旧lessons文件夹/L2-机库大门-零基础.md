# L2 · 机库大门（零基础版）：自己用 CubeMX 造一个"空工程"

> 零基础口语版。不要求你会寄存器、懂电路、背英文术语。
> 目标只有一件事：**亲手从零建一个能编译、能下载、而且永远不丢你自己代码的工程骨架。**
> 你 12-19 已经烧过野火做好的工程跑通了，今天只是把"别人做好的"变成"自己做的"。

## 开始前先记住 3 句话

1. **CubeMX = 画图纸。** 你在图形界面里点点选选，它帮你生成代码。
2. **Keil = 质检 + 打包。** 把代码编译成机器码，检查有没有写错。
3. **DAP = 搬运工。** 把机器码搬进芯片里。

**唯一规则：** 自己写的代码只能放在
`/* USER CODE BEGIN 2 */` … `/* USER CODE END 2 */`
这两行注释中间（或同样的 `BEGIN 3 / END 3` 中间）。其他地方你不要动，下次重新生成会被覆盖。

---

## 第 1 步：新建工程（约 15 分钟）

- 打开 **STM32CubeMX**。
- 首页点 **`ACCESS TO MCU SELECTOR`**（新工程按钮）。
- 搜索框输入 **`STM32F103C8T6`**，找到 **`STM32F103C8Tx`** 那一项（封装 `LQFP48`）。
- 点一下选中，再点 **`Start Project`**。

**注意路径**：工程路径不要有中文、空格。建议放在 `D:\stmlearn\project\Fire_F103`。

做完你会看到芯片引脚图。对，一块方方的小芯片，四周一排排引脚。**别怕，大部分今天都不用碰。**

---

## 第 2 步：只配两个"系统开关"（约 20 分钟）

### 2.1 打开 "SYS" 设置 Debug = Serial Wire

- 左边菜单找 **`System Core`** → **`SYS`**。
- 把 **`Debug`** 下拉框改成 **`Serial Wire`**。

这一步是在告诉 CubeMX："我要用 DAP 下载和调试，请留出 PA13、PA14 这两根脚。" 如果跳过，DAP 以后可能就找不到芯片了。

### 2.2 打开 "RCC" 设置晶振

- 左边菜单 **`System Core`** → **`RCC`**。
- **`High Speed Clock (HSE)`**（高速时钟）选 **`Crystal/Ceramic Resonator`**。
- **`Low Speed Clock (LSE)`**（低速时钟）也选 **`Crystal/Ceramic Resonator`**。

**这就是板子上那两个金属壳晶振。** 板上装了，所以工具要认得它们。

---

## 第 3 步：时钟树设成 72MHz（约 15 分钟）

- 点顶部标签 **`Clock Configuration`**（时钟树页面）。
- 进去后基本都是下拉框和数字。你只要找到 **`PLL Source Mux`**，勾 **`HSE`**；**`PLL Mul`** 选 **`×9`**；**`System Clock Mux`** 选 **`PLLCLK`**。
- 然后看 **`HCLK (MHz)`** 文本框，应显示 **72**。不对就把下拉框调到你看到的 HCLK 是 72MHz。

**为什么是 72？** 板载 8MHz 晶振 ×9 = 72MHz。芯片最快就跑到 72MHz。这是野火例程的标准配置，之前 [10] 也这么跑。

（界面名字随版本略有不同。实在找不到，就先选 CubeMX 一共几个知道的大项：HSE 8 → PLL ×9 → SYSCLK 72；APB1 = 36。能让 HCLK 变 72 就对了。）

---

## 第 4 步：Project Manager 填项目信息（约 10 分钟）

- 点顶部标签 **`Project Manager`**。
- 工程名 **`Fire_F103`**（或你喜欢的纯英文名）。
- **`Toolchain / IDE`** 选 **`MDK-ARM V5.32`**。
- **`Firmware Package`** 选你装好的 **`STM32Cube FW_F1 V1.8.6`**。
- 在 `Code Generator` 大项里，确认这几项打勾：**`Copy only the necessary library files`**、**`Keep User Code when re-generating`**。

**"保留用户代码" 这一项一定要勾。** 不然你以后每次改配置重新生成，自己写的东西可能就被清掉。

---

## 第 5 步：生成代码 → Keil 编译 → 烧录（约 20 分钟）

### 5.1 生成代码

- 点右上角 **`GENERATE CODE`**。
- 弹出提示点 **`Open Project`**；或者自己去 `MDK-ARM\Fire_F103.uvprojx` 双击打开。

### 5.2 编译

- Keil 窗口里点 **Rebuild** 图标。
- 下方 Build Output 最后应该出现 **`0 Error(s), 0 Warning(s)`**。

### 5.3 烧录

- DAP 四根线接好（`SWDIO→PA14`、`SWCLK→PA13`、`GND→GND`、`3V3 不接`），**只插 J6 供电**，不要插 J1。
- 点 Keil 的 **Download** 图标（或按 F8）。
- 看到 **`Verify OK`** 即成功。

### 5.4 **最关键的验收现象**

**烧进去后，三盏灯全灭，什么也不发生。**

这不是失败，是**正常**！因为这是一个"空工程"：代码里只开了一些时钟，没有写任何"点亮灯"的命令。

> **"灯亮不是一上电就自动的，是代码一句一句写出来的。"**
> 下一课（L3）你会在 `gpio.c` 里加几行，三盏灯就会亮了。

---

## 第 6 步：工程目录长什么样（约 15 分钟）

打开工程文件夹，你会看到这些：

```
Fire_F103/
├─ Fire_F103.ioc      ← CubeMX 的配置文件（你的图纸）
├─ Core/Src/main.c    ← 主程序入口
├─ Core/Src/gpio.c    ← 引脚配置
├─ Core/Inc/main.h    ← 宏定义、函数声明
├─ Drivers/           ← 芯片库（不用动）
└─ MDK-ARM/           ← Keil 工程文件
```

**你只要记住 3 个文件：**

- `.ioc`：CubeMX 的图纸。**以后要改配置，双击它回 CubeMX 改，不要用记事本直接改。**
- `main.c`：你写自己程序的地方。
- `gpio.c`：CubeMX 自动生成的引脚配置，不要手改。

---

## 第 7 步：保护区是什么（约 10 分钟）

打开 `main.c`，你会看到很多一对一对的注释：

```c
  /* USER CODE BEGIN 2 */
  // 你的代码写在这里
  /* USER CODE END 2 */
```

**规则：** 你写代码只放中间，这样下次 CubeMX 重新生成，你的代码会留着。

**反面例子：** 你把代码写在 `MX_GPIO_Init()` 括号里 → 重新生成后就被删了。

**一句话记忆：** **"墙里的东西 CubeMX 不碰，墙外的东西 CubeMX 全推。"**

---

## 第 8 步：C 语法第一口（约 10 分钟）

今天只让你"认出"两个样子：

1. **`#include "main.h"`**
   不是语句，是"把 `main.h` 文件的内容抄到这里"。它像 `复制粘贴` 指令。所以你在其他文件里写的变量、宏，在 `main.c` 也能看到。
2. **`int main(void) { ... }`**
   主函数入口。程序从这开始执行。`int` 是"整数"、`void` 是"没有参数"、`{ }` 是函数身体的起止。里面的三行：
   ```c
   HAL_Init();
   SystemClock_Config();
   MX_GPIO_Init();
   ```
   都是函数调用，见面打招呼、各干各的活。分号结尾。

---

## 闭卷验收（A 级必须会，B 级挑战）

**A 级**

1. CubeMX 是干嘛的？Keil 是干嘛的？DAP 是干嘛的？
2. 空工程烧进去，三盏灯全灭——是成功还是失败？为什么？
3. 你写的代码应该放在哪里，重新生成才能不丢？

**B 级（挑战）**

> 不看笔记，从零新建一个 CubeMX 工程：选 `STM32F103C8T6`、LQFP48，`SYS` 配 Serial Wire，`RCC` 配 HSE 晶振，HCLK 改成 72MHz，工具链选 `MDK-ARM V5.32`，生成代码并编译下载。做完告诉我"三灯全灭"就行。

---

## 故障速查

| 现象 | 原因 | 怎么办 |
|---|---|---|
| 生成失败 / Keil 找不到头文件 | 路径里有中文或空格 | 换纯英文路径重来 |
| 编译报 `unknown option --c99` | 用了 Arm Compiler 6 | Target 里选 Arm Compiler 5（V5.06） |
| Download 时 `Target DLL has been cancelled` | DAP 的 USB 线没插电脑 | 插上再看设备管理器 |
| 找不到芯片（SW Device 空白） | SYS 里没选 Serial Wire | BOOT0 跳 3V3 串口 ISP 擦除（L1 讲过） |
| 烧完灯亮全灭 | 正常 | 空工程没有点灯代码 |
| 改完 `.ioc` 没效果 | 忘了重新生成 | CubeMX 改完点 `GENERATE CODE` |

---

## 今日一句话总结

**"CubeMX 画图纸、Keil 质检打包、DAP 搬运；`USER CODE BEGIN/END` 是你的地盘，别在外面乱写；空工程烧进去灯全灭，那就是对的。"**
