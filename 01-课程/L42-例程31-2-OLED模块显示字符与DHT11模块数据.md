# L42 · 例程 31-2《OLED 模块显示字符与 DHT11 模块数据》

> 对应例程：`2-配套程序\2-配套程序_20261113\[31-2]OLED模块显示字符与DHT11模块数据`
> 先修：L41（OLED I2C）、L40（DHT11）
> 新学：**把两个外设组合成一个应用**（采集 → 格式化 → 显示）—— 第一个真正"多模块联动"的小作品。

---

## 0. 今天学什么

L40 把温湿度打到串口，L41 让 OLED 亮起来。今天把它们拼在一起：
> **DHT11 采集温湿度 → `sprintf` 拼成字符串 → OLED 显示出来**，做成一台不离线的温湿度小屏。

---

## 1. 先看效果

OLED 屏上每隔 2 秒刷新：
```
Temp: 25 C
Humi: 52 %
```
用手捂住 DHT11，屏幕数字上升。

---

## 2. 引脚与模块

| 项 | 值 |
|---|---|
| OLED | PB6(SCL) / PB7(SDA)，I2C1 |
| DHT11 | PB12（DATA） |
| APP 层 | `APP\dht11_oled\app_dht11_oled.c/h` |

> **APP 层**概念：把"业务功能"（采集+显示）和"驱动层"（`bsp_oled`、`bsp_dht11`）分开，工程更清爽。

---

## 3. 核心代码

```c
MX_I2C1_Init();
DWT_Init();
DHT11_GPIO_Config();
OLED_Init();
OLED_Clear();

while (1)
{
    Dht11_ReadAndShow();     // APP 层：读 DHT11 → sprintf → OLED_ShowString
    DWT_DelayS(2);
}
```

`Dht11_ReadAndShow()` 内部大致逻辑：

```c
if (DHT11_ReadData(&humi, &temp) == DHT11_OK)
{
    sprintf(str, "Temp: %d C", temp);
    OLED_ShowString(0, 0, str, 16);      // (x=0, y=0, 字符串, 字号16)
    sprintf(str, "Humi: %d %%", humi);   // %% 才打印出一个 % 字符
    OLED_ShowString(0, 2, str, 16);      // y=2 是第 3 行（每行 16 像素）
}
```

| 片段 | 英文 | 中文 |
|---|---|---|
| `sprintf` | String Print Formatted | 把格式化结果写进字符数组（不直接打印到串口） |
| `%%` | 转义 | 打印一个真正的 `%` 字符（单个 `%` 是格式符开头） |
| `OLED_ShowString(x, y, str, size)` | Show String | 在坐标 (x,y) 显示字符串 |
| `DWT_DelayS(2)` | Delay Seconds | 等 2 秒（符合 DHT11 节奏） |

---

## 4. 原理只留 3 点

1. **分层：BSP 管硬件、APP 管业务**：`bsp_dht11` 只负责"读出温湿度"，`bsp_oled` 只负责"显示字符串"，`app_dht11_oled` 负责把两者串起来。
2. **`sprintf` 是"拼字符串"**：把整数和固定文字拼成一行给人看，OLED/串口都爱用。
3. **刷新频率别超传感器能力**：DHT11 2 秒一次，OLED 跟着刷新即可，不用更快。

---

## 5. 动手

1. 接线 OLED PB6/PB7 + DHT11 PB12；
2. 编译下载 `[31-2]`，看屏幕两行文字；
3. 用 `OLED_ShowString` 在第三行加一行自己写的文字，比如 `"Hello STM32"`。

---

## 6. 小挑战

- 增加高温/低湿提示：`if (temp > 30) OLED_ShowString(0, 4, "HOT!", 16);`
- 把温度改成带一位小数显示（DHT11 精度较低，小数位通常为 0）。

---

## 7. 闭卷验收

**A 级**
1. 本例程的 APP 层和 BSP 层各负责什么？
2. `sprintf` 和 `printf` 有什么区别？
3. 字符串里想显示一个 `%` 字符，格式串里要写什么？

---

## 8. 故障速查

| 现象 | 原因 | 怎么办 |
|---|---|---|
| OLED 无显示 | I2C 地址/接线 | 见 L41 故障表 |
| 屏幕显示乱码 | 字库/字号参数不匹配 | 用例程自带字体，`size=16` |
| 温湿度全是 0 | DHT11 时序/接线 | 见 L40 故障表 |
| 数字不刷新 | 没进 `Dht11_ReadAndShow` | 检查 while 调用 |

---

## 9. 今日一句话

**"多模块联动 = BSP 各管各的硬件，APP 用 `sprintf` 把数据拼成文本再 `OLED_ShowString` 显示；分层让代码能复用。"**
