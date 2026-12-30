# L55 · 例程 39-2《ESP8266 STA 模式连接 Wi-Fi 与透传》

> 对应例程：`2-配套程序\2-配套程序_20261113\[39-2]ESP8266_STA模式连接WIFI与透传`
> 先修：L54（AT 指令基础与双串口透传）
> 新学：**让模块连上现有路由器 + TCP 连接** —— 从"能说话"到"能上网"。

---

## 0. 今天学什么

STA = Station（站点），就是让 ESP8266 像手机一样**连进你家/实验室的 Wi-Fi 路由器**，拿到一个局域网 IP（如 `192.168.1.x`），再建立一条 TCP 连接，把串口数据原样送到网络另一端。

---

## 1. 先看效果

1. 接线同 L54（PB10/PB11 接 ESP8266，PA9/PA10 调试口）；
2. 复位后 MCU 自动发 AT 指令：设 STA → 连指定 Wi-Fi → 分配 IP → 建立 TCP；
3. 调试串口看到 IP 地址；手机/PC 打开 TCP 客户端连该 IP + 端口（如 8080），双方互发数据即透传成功。

---

## 2. 引脚与关键 AT 指令

| 引脚 | 功能 |
|---|---|
| PB10 / PB11 | USART3 TX / RX（接 ESP8266 RX / TX） |
| PA9 / PA10 | USART1（PC 调试） |

| 指令形式 | 作用 |
|---|---|
| `AT+CWMODE=1` | 设为 STA 模式 |
| `AT+CWJAP="SSID","password"` | 连接指定路由器 |
| `AT+CIFSR` | 查询分配到的 IP |
| `AT+CIPSTART="TCP","<IP>",<端口>` | 建立 TCP 连接（作为客户端）或监听 |
| `AT+CIPMODE=1` + `AT+CIPSEND` | 进入透传模式，此后串口数据直发网络 |

> 以上为 AT 指令通用语法；具体参数顺序与本机工程一致吗？以模块 AT 固件手册及 `[39-2]` 工程中实际发送的指令串为准。

---

## 3. 核心代码（框架）

```c
MX_USART1_UART_Init();
MX_USART3_UART_Init();

ESP8266_Init();                       // RST 硬件复位 + 等待 "ready"
ESP8266_SetMode_STA();                // AT+CWMODE=1
ESP8266_JoinAP(ssid, password);       // AT+CWJAP，等待 "WIFI CONNECTED" / "OK"
ESP8266_GetIP(ip_buf);                // AT+CIFSR 解析 IP 并在调试口打印
ESP8266_TCP_Connect(server_ip, 8080); // AT+CIPSTART
ESP8266_EnterTransparent();           // AT+CIPMODE=1 + AT+CIPSEND

while (1)
{
    /* 与 L54 相同的双串口转发，只是另一端现在是 TCP 网络 */
    Forward_USART1_USART3();
}
```

---

## 4. 原理只留 3 点

1. **STA 与 AP 的区别**：STA 是"我去连别人的路由器"，AP 是"我自己开热点让别人连"（下一课 L56）。
2. **AT 指令=状态机**：每条指令发出后必须**等待并校验应答**（`OK` / `ERROR` / 超时重试），不能"发完就当成功"；连 Wi-Fi 可能耗时几秒，要耐心等。
3. **TCP 与透传**：TCP 像打电话，先建立连接、可靠但需知道对方 IP；进入 `AT+CIPMODE=1` 透传后，USART3 收到的字节直接变成网络包，MCU 无需再包装协议头。

---

## 5. 动手

1. 把代码里的 `ssid/password` 改成自己路由器的 2.4GHz Wi-Fi（⚠️ ESP8266 不支持 5GHz）；
2. 编译下载，调试串口看是否拿到 IP；
3. 手机装 TCP 客户端连该 IP 与端口，互发字符串。

---

## 6. 小挑战

- 给 `ESP8266_JoinAP` 加超时重试 3 次，Wi-Fi 名字输错时串口打印明确错误。
- 断开 TCP 后让程序自动重连，观察能否自恢复。

---

## 7. 闭卷验收

**A 级**
1. STA 模式是什么？与 AP 有何区别？
2. 为什么每条 AT 指令都要等应答而不是连续猛发？
3. ESP8266 能连 5GHz Wi-Fi 吗？

---

## 8. 故障速查

| 现象 | 原因 | 怎么办 |
|---|---|---|
| 一直 `WIFI DISCONNECT` | SSID/密码错或 2.4GHz 未开启 | 核对密码，路由器开 2.4GHz |
| 拿不到 IP | 路由器 DHCP 满/信号弱 | 重启路由器、靠近模块 |
| TCP 连不上 | IP/端口错或防火墙 | 核对服务器 IP 与监听端口 |
| 透传后发 `+++` 退出 | 透传模式退出指令 | `+++` 后等 `OK` 回到 AT 命令模式 |

---

## 9. 今日一句话

**"STA = 连路由器；流程 = 复位等 ready → CWMODE=1 → CWJAP → CIFSR 拿 IP → CIPSTART 建 TCP → CIPMODE=1 透传，每步都要校验应答。"**
