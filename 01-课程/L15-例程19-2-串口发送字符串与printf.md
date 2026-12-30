# L15 · 例程 19-2《串口发送之发送字符串与 printf 函数》

> 对应例程：`2-配套程序\2-配套程序_20261113\[19-2] 串口发送之发送字符串与printf函数`
> 先修：L14（串口发字节）、L13（编码）
> 新学：**怎么把 `printf` 变成"往串口打印"** —— 重定向 `fputc`。

---

## 0. 今天学什么

上一课只能一个一个字节发。今天学两种"发字符串"的方法：

1. `HAL_UART_Transmit(&huart1, (uint8_t *)msg, strlen(msg), HAL_MAX_DELAY);` —— 按长度发一段字符串
2. `printf("...")` —— 重定向后，C 语言的 `printf` 直接输出到串口

**日常调试最爱用的是 `printf`**，后面所有课都用它打印数据。

---

## 1. 先看效果

烧 `[19-2]` 后：串口助手每秒收到一行 **"你好，欢迎使用野火小智！"**（UTF-8 编码）。

---

## 2. 核心代码

### ① 用 HAL 函数发字符串

```c
char msg[] = "Hello,UART!\r\n";   // 字符串，以 \r\n 结尾方便换行
HAL_UART_Transmit(&huart1, (uint8_t *)msg, strlen(msg), HAL_MAX_DELAY);
```

| 片段 | 英文原词 | 中文 |
|---|---|---|
| `(uint8_t *)msg` | cast 强制类型转换 | 把字符串指针当"字节数组"交给函数 |
| `strlen(msg)` | **str**ing **len**gth | 字符串长度（不算最后的 '\0'） |
| `msg` | message | 要发送的消息 |

### ② 重定向 `printf`

要让 `printf` 输出到串口，需要在工程里写一个 `fputc`（C 库字符输出函数）重定义。例程中：

```c
int fputc(int ch, FILE *f)
{
    HAL_UART_Transmit(&huart1, (uint8_t *)&ch, 1, HAL_MAX_DELAY);
    return ch;
}
```

| 片段 | 英文 | 中文 |
|---|---|---|
| `fputc` | file put char | C 标准库"往文件/输出流写一个字符" |
| `ch` | character | 要输出的那个字符 |
| `FILE *f` | file stream | 输出流（我们不管它，直接丢给串口） |
| `int` 返回 | | 把字符返回去表示成功 |

`printf` 内部把每个字符交给 `fputc` 输出，所以**改了 `fputc` = 把 `printf` 的出口从"屏幕"改到"串口"**。这就是"重定向"。

### ③ 主循环里的 printf

```c
printf("你好，欢迎使用野火小智！\r\n");
HAL_Delay(1000);
```

---

## 3. 串口 printf 的两个前提（新手最容易漏）

1. **打开微库（Use MicroLIB）**：Keil 里 `Options for Target → Target` 页勾上 `Use MicroLIB`，否则 `printf` 的 `fputc` 重定向可能不生效。
2. **包含头文件**：`#include <stdio.h>`（main.c 里通常已包含）；并确保 `fputc` 重定向代码在 `USER CODE BEGIN 4` 区。

---

## 4. 原理 3 点

1. **`printf` 不是"专门给串口用的"**；它是标准 C 库函数，默认输出到"标准输出"。嵌入式里没有屏幕，就改写 `fputc` 这个"出口"函数，让它把字符发到串口。
2. **字符串 = 字节数组 + 结尾 '\0'**。发字符串要配合长度 `strlen`。
3. **`\r\n` 换行**：串口助手常以 "行" 显示，`\r\n` 让每次打印另起一行。

---

## 5. 动手

1. 打开 `[19-2]` 直接编译下载 → 串口每秒显示一行中文（串口助手编码设 UTF-8）。
2. 试着改 `printf` 里的文字，比如 `printf("LED=%d\r\n", 1);` → 串口显示 `LED=1`（`%d` 整数占位符）。
3. 确认 Keil 的 MicroLIB 已勾。

---

## 6. 小挑战

- 用 `printf("温度：%d℃\r\n", 25);` 打印一个整数。
- 想一想：如果串口助手选 GBK，而代码是 UTF-8，会看到什么？（答案：乱码）

---

## 7. 闭卷验收

**A 级**
1. `printf` 在嵌入式里是怎么变成"往串口打印"的？（提示：fputc 重定向）
2. `HAL_UART_Transmit(&huart1, (uint8_t *)msg, strlen(msg), HAL_MAX_DELAY);` 里 `strlen(msg)` 表示什么？
3. `\r\n` 是什么？

---

## 8. 故障速查

| 现象 | 原因 | 怎么办 |
|---|---|---|
| 串口没输出 | MicroLIB 没勾 / fputc 没写对 / 没包含 stdio.h | Keil Target 页勾 Use MicroLIB；检查 fputc |
| 中文乱码 | 串口助手编码不是 UTF-8 | 改成 UTF-8 |
| 格式符 `%d` 打印成奇怪东西 | 类型没匹配 | 用 `%d` 打 int，`%s` 打字符串 |
| 打出的是"F"这种老值 | 改完没重新烧 | 重新 Rebuild + Download |

---

## 9. 今日一句话

**"`printf` 重定向 = 写一个 `fputc`，把 printf 的出口接到串口；记得勾 Use MicroLIB、编码用 UTF-8。"**
