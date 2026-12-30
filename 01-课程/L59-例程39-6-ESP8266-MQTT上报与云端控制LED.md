# L59 · 例程 39-6《ESP8266 MQTT 发送 DHT11 数据、接收控制 LED》

> 对应例程：`2-配套程序\2-配套程序_20261113\[39-6]ESP8266_MQTT发送DHT11数据_接收控制LED实验`
> 先修：L57（采集上报）、L58（下行控制）、L55（STA 连 Wi-Fi）
> 新学：**MQTT 发布/订阅 + 云平台三元组** —— 从局域网直连迈向真正的物联网云。

---

## 0. 今天学什么

前面 TCP/UDP 要直连设备 IP，出了局域网就不好使。MQTT 用一台**broker（消息代理）**做中介：
> 设备把数据**发布（Publish）**到某个主题（Topic），云端订阅该主题收数据；云端往控制主题发布 `LED_ON`，设备**订阅（Subscribe）**后执行。

本例对接**百度智能云天工 IoT 平台**，上传 DHT11 温湿度 + MQ135 原始 ADC（JSON），并接收云端 `LED_ON / LED_OFF` 控制。

---

## 1. 先看效果

1. 提前在百度智能云天工 IoT 创建设备，拿到**设备三元组**（产品 key、设备 key、设备密钥）；
2. 修改代码里的 Wi-Fi 信息与三元组，编译下载；
3. 自动流程：ESP8266 复位 → STA 连 Wi-Fi → 连百度云 MQTT → 订阅控制主题；
4. 云端能看到周期上报的温湿度/MQ135；在云端下发 `LED_ON` / `LED_OFF`，板载 LED 随之亮灭。

---

## 2. ⚠️ 固件硬要求

> **ESP8266 的 AT 固件必须是支持 MQTT AT 指令的版本（ESP-AT V1.7 及以上）**，老固件没有 MQTT 指令，本例无法工作！这是最常踩的坑，先确认固件版本（`AT+GMR`，见 L54）。

---

## 3. 引脚与通信

| 项 | 值 |
|---|---|
| ESP8266 | USART3（PB10 TX / PB11 RX） |
| 调试口 | USART1（PA9 / PA10），115200 8-N-1 |
| 接收方式 | 串口空闲中断接收 AT 回复与 MQTT 下行消息（见 L20/L23） |

| 片段 | 英文 | 中文 |
|---|---|---|
| `MQTT` | Message Queuing Telemetry Transport | 轻量发布/订阅消息协议，专为物联网设计 |
| `Publish / Subscribe` | 发布 / 订阅 | 生产者发到主题，订阅者从主题收，双方不必知道对方 IP |
| `Topic` | 主题 | 用 `/` 分层的消息频道名 |
| `Broker` | 代理 | 消息中转服务器（本例是百度云天工） |
| `三元组` | Device Triple | 云平台上设备的身份凭证，用于鉴权连接 |
| `JSON` | | 上报数据格式，如 `{"temp":25,"humi":60,"mq135":...}` |

---

## 4. 核心代码（框架）

```c
ESP8266_ResetAndWaitReady();                 // PB9 硬件复位
ESP8266_JoinAP(WIFI_SSID, WIFI_PASS);        // STA 连路由器
ESP8266_MQTT_Config(product_key, dev_key, dev_secret);  // 配置三元组
ESP8266_MQTT_Connect(broker, port);          // 连接云端 broker
ESP8266_MQTT_Subscribe(CONTROL_TOPIC);       // 订阅下行控制主题

while (1)
{
    DHT11_Read_Data(&temp, &humi);
    mq135 = Get_MQ135_ADC_Value();
    sprintf(json, "{\"temp\":%d,\"humi\":%d,\"mq135\":%lu}", temp, humi, mq135);
    ESP8266_MQTT_Publish(DATA_TOPIC, json);  // 上报到数据主题

    if (mqtt_downlink_ready)                 // 空闲中断收到云端消息
    {
        mqtt_downlink_ready = 0;
        if (strstr((char *)rx_buf, "LED_ON"))  LED_ON();
        if (strstr((char *)rx_buf, "LED_OFF")) LED_OFF();
    }
    HAL_Delay(2000);
}
```

---

## 5. 原理只留 3 点

1. **发布/订阅解耦**：设备只管往主题发，云端只管订阅；多个设备/多个应用可同时收发，不需要点对点维护 IP 和端口。
2. **主题是权限与路由的核心**：上报主题和控制主题分开，三元组保证"只有合法设备能连、只能发自己的主题"。
3. **AT 固件能力决定上限**：普通 AT 固件只能做 TCP/UDP；MQTT AT 指令（连接、订阅、发布）需要 ESP-AT V1.7+，升级固件往往比改代码更关键。

---

## 6. 动手

1. 用 `AT+GMR` 确认 ESP8266 固件支持 MQTT；
2. 百度智能云天工建设备、填三元组与 Wi-Fi；
3. 编译下载，云端查看数据并下发 `LED_ON`/`LED_OFF` 验证双向链路。

---

## 7. 闭卷验收

**A 级**
1. MQTT 的发布/订阅模型与 TCP 直连有什么本质区别？
2. 什么是 Topic？什么是设备三元组？
3. 本例对 ESP8266 固件有什么硬性要求？为什么？

---

## 8. 故障速查

| 现象 | 原因 | 怎么办 |
|---|---|---|
| 发 MQTT AT 指令回 `ERROR` | 固件不支持 MQTT | 升级到 ESP-AT V1.7+ |
| 连不上云端 | 三元组错 / Wi-Fi 不通 / 时间不同步 | 逐项核对，看 AT 返回码 |
| 云端收不到数据 | Topic 名或 JSON 格式不符平台定义 | 对照天工平台主题规范 |
| 下发指令 LED 不动作 | 未成功订阅控制主题 / 消息格式不符 | 打印原始下行消息核对 |

---

## 9. 今日一句话

**"MQTT = 通过 broker 按主题发布/订阅；STM32 采 DHT11+MQ135 发 JSON、订阅控制主题收 `LED_ON/OFF`，前提是 ESP-AT ≥ V1.7 + 三元组正确。"**
