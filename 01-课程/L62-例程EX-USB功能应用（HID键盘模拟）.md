# L62 · 例程 EX《USB 功能应用：HID 键盘模拟》

> 对应例程：`2-配套程序\2-配套程序_20261113\[EX]USB功能应用`（`USB HID键盘实验`）
> 先修：L5（按键扫描）、L2（工程生成）
> 新学：**把 STM32 变成电脑认得的 USB HID 设备** —— 不需要装驱动、不需要串口，插上就是键盘。

---

## 0. 今天学什么

F103C8T6 内置 USB Device 控制器。烧录本例后，把核心板 USB DEVICE 口插到电脑，电脑会识别为** HID 键盘**（Human Interface Device，人机接口设备，系统自带驱动）。
按板上的 KEY1/KEY2，就相当于在电脑上敲了对应按键。

⚠️ 这是全套课程里最"奇葩"也最要小心的一课：**你的板子现在是键盘**，别乱改键值，小心按出系统快捷键（本例 KEY2 就是 PrintScreen 截图）。

---

## 1. 先看效果

1. 编译下载，核心板 USB DEVICE 口用**数据线**（不是只能充电的线）连电脑；
2. 打开记事本；
3. 按 **KEY1（PA0）**：输入字母 `A`（报告里先发 Shift + a，再补一帧全 0 表示松键）；
4. 按 **KEY2（PC13）**：触发**系统截图**（Print Screen）。

---

## 2. 引脚与报告

| 引脚 | 功能 |
|---|---|
| PA11 | `USBDM`（D−） |
| PA12 | `USBDP`（D+） |
| PA0 | KEY1 |
| PC13 | KEY2 |
| PA9 / PA10 | CH340 ↔ USART1（调试串口，与 USB DEVICE 是两回事） |

| 片段 | 英文 | 中文 |
|---|---|---|
| `HID` | Human Interface Device | 人机接口设备（键盘/鼠标），免驱 |
| `USBD_HID_SendReport` | USB Device HID Send Report | 向主机发送 8 字节 HID 键盘报告 |
| `buffer[0]` | Modifier bitmap | 修饰键位图：`0x02`=Shift，`0x00`=Left Ctrl |
| `buffer[2]` | Key code | 按键码：`0x04`=a，`0x46`=Print Screen |
| `Translation Table.pdf` | HID Usage Tables | 官方键值对照表（在例程 `Doc/` 下） |

---

## 3. 核心代码（例程原文骨架）

```c
if (Key_Scan(KEY1_GPIO_Port, KEY1_Pin) == KEY_ON)
{
    buffer[0] = 0x02; // shift
    buffer[2] = 0x04; // a
    USBD_HID_SendReport(&hUsbDeviceFS, buffer, 8);
    HAL_Delay(15);
    // 补一次全 0 报告（松键）
    buffer[0] = 0x00;
    buffer[2] = 0x00;
    USBD_HID_SendReport(&hUsbDeviceFS, buffer, 8);
    HAL_Delay(15);
}
if (Key_Scan(KEY2_GPIO_Port, KEY2_Pin) == KEY_ON)
{
    buffer[0] = 0x00; // Left CTRL
    buffer[2] = 0x46; // Print Screen
    USBD_HID_SendReport(&hUsbDeviceFS, buffer, 8);
    HAL_Delay(15);
    buffer[0] = 0x00;
    buffer[2] = 0x00;
    USBD_HID_SendReport(&hUsbDeviceFS, buffer, 8);
    HAL_Delay(15);
}
```

---

## 4. 原理只留 3 点

1. **HID 报告是 8 字节定长协议**：`[0]`修饰键、`[1]`保留、`[2]~[7]`最多 6 个同时按下的普通键；电脑按报告内容决定"按下/松开哪些键"。
2. **为什么必须补一帧全 0**：只发按下报告而不发"松开"报告，电脑会认为这个键**一直按着**（重复输入或触发快捷键），所以每次按下后都要补发全 0。
3. **USB DEVICE 与 CH340 串口不是一回事**：板上有两个 USB 口——USB DEVICE 走 PA11/PA12（本例的键盘），CH340 那口走 PA9/PA10（调试串口）。插错口会以为"程序没运行"。

---

## 5. 动手（安全提醒）

1. 先确认代码里 KEY1/KEY2 仍是 `a` 与 `Print Screen`，别改成危险组合键；
2. 编译下载，用数据线把 **USB DEVICE 口**连电脑，打开记事本；
3. 按 KEY1 看输入 `A`，按 KEY2 看截图动作；测试完及时拔线/烧回别的代码。

---

## 6. 小挑战

- 查 `Doc\Translation Table.pdf`，把 KEY1 改成输入 `Enter` 或 `Space`，验证键值表用法。
- 做一个"按一次输入一行字符串"的小宏（逐个键值发报告 + 全 0 松键 + 小延时）。

---

## 7. 闭卷验收

**A 级**
1. HID 是什么？为什么不需要额外装驱动？
2. 8 字节 HID 报告中 `buffer[0]` 和 `buffer[2]` 分别表示什么？
3. 为什么发送按键报告后必须补一帧全 0？
4. USB DEVICE 口和 CH340 串口分别用哪些 STM32 引脚？

---

## 8. 故障速查

| 现象 | 原因 | 怎么办 |
|---|---|---|
| 插上没反应 | 插了 CH340 口 / 用了只能充电的线 | 换 USB DEVICE 口 + 数据线 |
| 电脑提示"无法识别的 USB 设备" | PA11/PA12 配置/时钟错、供电不足 | 查 USB 时钟 48MHz 与 GPIO 配置 |
| 一直重复输入同一个键 | 没补发全 0 松键报告 | 每次按下后补一帧全 0 |
| 按键无输出 | 键值表填错 / 按键扫描脚不对 | 查 `Translation Table.pdf` 与 KEY1=PA0、KEY2=PC13 |

---

## 9. 今日一句话

**"USB HID 键盘 = 8 字节报告（修饰键 + 键码）经 `USBD_HID_SendReport` 发给电脑，按下后必补全 0 松键；插的是 PA11/PA12 的 USB DEVICE 口，不是 CH340 串口。"**
