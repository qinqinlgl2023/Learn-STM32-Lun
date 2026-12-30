# L39 · 例程 28《DWT 基础应用与获取程序时间 Debug 练习》

> 对应例程：`2-配套程序\2-配套程序_20261113\[28] DWT基础应用与获取程序时间Debug练习`
> 先修：L38（DWT 模块）
> 新学：**用 DWT 给代码"掐表"** + **Keil Debug 的 Live Watch 观察变量**。

---

## 0. 今天学什么

"我这段点灯代码到底跑了多久？" 不用示波器，用芯片内部的 **DWT 周期计数器**前后各取一次值，一减就知道。

同时练一项硬技能：**Keil 调试模式下把变量拖进 Watch 窗口，实时看它的值**（L23 Debug 实战的提前练习）。

---

## 1. 先看效果

程序反复执行：三灯全亮 1 秒 → 全灭 1 秒，同时把这次耗时算出来存进 `task_us`。
进入 Debug → 打开 Watch 窗口添加 `begin`、`end`、`duration`、`task_us`，能看到数字实时刷新（约 2000000 µs）。

---

## 2. 核心代码

```c
DWT_Init();                         // 初始化（BEGIN 2）

while (1)
{
    begin = DWT_GetTick();          // 记开始时的 CPU 周期数
    RGB_ALL_ON();                   // 三灯全亮
    DWT_DelayMs(1000);              // 精确停 1 秒
    RGB_ALL_OFF();                  // 三灯全灭
    DWT_DelayMs(1000);              // 再停 1 秒
    end = DWT_GetTick();            // 记结束时的周期数

    duration = end - begin;                                  // 经过的周期数
    task_us  = DWT_TickToMicrosecond(duration, SystemCoreClock);  // 换算成微秒
}
```

| 片段 | 英文 | 中文 |
|---|---|---|
| `begin` / `end` | 开始 / 结束 | 两次计数快照 |
| `duration` | 持续时间 | 周期差 |
| `task_us` | Task Microseconds | 这段代码耗时（微秒） |
| `SystemCoreClock` | | 系统主频（72000000 Hz） |
| `DWT_TickToMicrosecond` | Tick To µs | `tick × 1,000,000 ÷ SystemCoreClock` |

---

## 3. 原理只留 3 点

1. **掐表原理**：`CYCCNT` 每来一个 CPU 时钟 +1，两次读数相减就是经过的时钟周期数。
2. **周期 → 时间**：`时间(µs) = 周期数 ÷ 主频(MHz)`。72MHz 下 72 个周期 = 1µs，2 秒 ≈ 144,000,000 周期。
3. **Live Watch**：Debug 暂停/运行时 Watch 窗口会读取内存里的变量值，是定位"变量到底是多少"的最直接手段。

---

## 4. 动手

1. 打开 `[28]`，点击 **Debug** 按钮进入调试；
2. `View → Watch Windows → Watch 1`，添加 `begin`、`end`、`duration`、`task_us`；
3. 点 Run（F8），观察几个数字周期性刷新；
4. 把 `DWT_DelayMs(1000)` 改成 `500`，看 `task_us` 变成约 1000000。

---

## 5. 小挑战

- 不用 `DWT_DelayMs`，自己写一个 `while(DWT_GetTick() - begin < 72000);`（1ms）对比效果。
- 用 DWT 测一下 `HAL_Delay(1000)` 实际有多准。

---

## 6. 闭卷验收

**A 级**
1. 用 DWT 测一段代码耗时的三步是什么？
2. 72MHz 下 `duration = 72000`，`task_us` 是多少？
3. Watch 窗口在 Debug 里有什么用？

---

## 7. 故障速查

| 现象 | 原因 | 怎么办 |
|---|---|---|
| `task_us` 一直是 0 | 没 `DWT_Init()` / `CYCCNT` 没使能 | 确认初始化 |
| Watch 显示 `<not in scope>` | 变量是局部变量且当前执行点不在作用域 | 把变量放全局，或暂停在对应函数内 |
| 数值一直增不复位 | `begin/end` 类型选了 uint32 溢出前很正常 | 看 `duration` 差值即可 |

---

## 8. 今日一句话

**"DWT 掐表 = `begin=DWT_GetTick()` → 跑代码 → `end=DWT_GetTick()` → `周期差 ÷ 主频` 得精确耗时；再配 Live Watch 实时看变量。"**
