# F429 播放器接线图

主控 U1 为 STM32F429VIT6（LQFP100）。下表使用 [PCB 工程](../Hardware) 的器件位号和焊盘号。箭头以 MCU 为起点，连接器按焊盘编号查找，不表示从正面或背面观察的左右顺序。配置参数见 [外设配置](PERIPHERALS.md)。

[调试口](#h3) · [屏幕](#epd) · [音频](#audio) · [存储](#sd) · [按键与电池](#input) · [探头分配](#probes)

```mermaid
flowchart LR
    H3["H3 · 调试口"] <-->|SWD / USART1| MCU["U1 · STM32F429"]
    USB["USB1 · Type-C"] <-->|USB FS| MCU
    SD["CARD1 · microSD"] <-->|SDIO 四线| MCU
    Keys["SW2–SW6 / SW8–SW11"] -->|GPIO / TIM3| MCU
    Bat["R3 / R4 分压"] -->|ADC1 IN9| MCU
    MCU <-->|SPI1 + 控制与忙信号| H2["H2 ↔ H1"]
    H2 <--> EPD["FPC1 · SSD1685"]
    MCU -->|I2S2 / 复位| DAC["U6 · ES9018K2M"]
    MCU <-->|I2C2| DAC
    DAC -->|模拟音频| Amp["U5 · MAX97220"]
    MCU -->|PD9 静音控制| Amp
    Amp --> Jack["U7 · 耳机座"]
    Jack -->|PB14 插拔检测| MCU
```

<a id="h3"></a>
## H3 调试口

只看启动日志时，接 **H3.3 → 转换器 RX** 和 **H3.6 → GND** 即可。需要向板子发送数据时再接 H3.1。使用 3.3 V TTL 串口，参数为 115200、8N1。板子已供电时不要再接转换器电源输出。

| H3 脚号 | 板端网络 | MCU（U1 脚号） | 调试端 |
|---:|---|---|---|
| 1 | USART1_RX | PA10（69） | USB 转串口 TX |
| 2 | SWCLK | PA14（76） | 调试器 SWCLK |
| 3 | USART1_TX | PA9（68） | USB 转串口 RX |
| 4 | SWDIO | PA13（72） | 调试器 SWDIO |
| 5 | 未分配 | — | 留空 |
| 6 | GND | — | 调试器、串口和逻辑分析仪共地 |
| 7 | VCC | — | 可接调试器的目标电压参考输入 VTref |
| 8 | 未分配 | — | 留空 |

H3 没有引出 NRST。不要把 5、8 脚当成复位线。

<a id="epd"></a>
## 墨水屏转接

主板 H2 和屏板 H1 按相同脚号对接。两侧信号在 PCB 文件中分属不同网络，屏板侧带 `_1` 后缀。下表描述设计配对，排线方向以两端 1 脚标记为准。

| H2 ↔ H1 | 主板信号 | MCU（U1 脚号） | FPC1 脚号 | 方向或用途 |
|---:|---|---|---|---|
| 1 | EPD_CLK | PA5（30） | 13 | → SCK |
| 2 | EPD_DIN | PA7（32） | 14 | → MOSI |
| 3 | EPD_DC | PC4（33） | 11 | → 命令低、数据高 |
| 4 | EPD_RST | PC5（34） | 10 | → 低有效复位 |
| 5 | EPD_BUSY | PB0（35） | 9 | ← 高电平忙 |
| 6 | VCC ↔ VCC1 | — | 15、16 | 屏板供电 |
| 7、8 | GND | — | 1、8、12、17、25、26 | 地网络 |

无独立 MCU 片选线，抓屏幕 SPI 时关闭解码器的片选要求，用 DC 区分命令和图像数据。

<a id="audio"></a>
## 音频与 USB

| MCU | U1 脚号 | 板上网络 | 方向 | 对端焊盘 |
|---|---:|---|:---:|---|
| PB10 | 47 | I2C2_SCL | → | U6.3 |
| PB11 | 48 | I2C2_SDA | ↔ | U6.4 |
| PB12 | 51 | I2S2_WS(LRCK) | → | U6.26 |
| PB13 | 52 | I2S2_CK(BCLK) | → | U6.27 |
| PB15 | 54 | I2S2_DATA | → | U6.25 |
| PD8 | 55 | ES9018_RST | → | U6.28，低有效 |
| PD9 | 56 | MAX97220_MUTE | → | U5.16、R8.2，低电平静音 |
| PB14 | 53 | EAR_DET | ← | U7.6，低电平插入 |
| PA11 | 70 | USB_DN | ↔ | USB1.A7、B7（D−） |
| PA12 | 71 | USB_DP | ↔ | USB1.A6、B6（D+） |

<a id="sd"></a>
## microSD 与预留 Flash

| MCU | U1 脚号 | 板上网络 | 方向 | 对端焊盘 |
|---|---:|---|:---:|---|
| PC8 | 65 | SDIO_D0 | ↔ | CARD1.7 |
| PC9 | 66 | SDIO_D1 | ↔ | CARD1.8 |
| PC10 | 78 | SDIO_D2 | ↔ | CARD1.1 |
| PC11 | 79 | SDIO_D3 | ↔ | CARD1.2 |
| PC12 | 80 | SDIO_CLK | → | CARD1.5 |
| PD2 | 83 | SDIO_CMD | ↔ | CARD1.3 |
| PA15 | 77 | SDIO_CD | ← | CARD1.CD，低电平插卡 |

CARD1.4 接 VCC，CARD1.6 接 GND。PCB 预留 U3，当前固件未启用 SPI4。PE2（1）、PE4（3）、PE5（4）、PE6（5）分别接 U3 的 6、1、5、2 脚，对应 SCK、CS、MOSI、MISO。复用前检查 U3 装配情况。

<a id="input"></a>
## 旋钮、按键与电池

| MCU | U1 脚号 | 板上网络 | 方向 | 对端焊盘 |
|---|---:|---|:---:|---|
| PB4 | 90 | TIM3_CH1 | ← | SW8.A |
| PB5 | 91 | TIM3_CH2 | ← | SW8.B |
| PB3 | 89 | KNOB_BUTTON | ← | SW8.S |
| PD10 | 57 | BUTTON_SIDE1 | ← | SW9.1 |
| PD11 | 58 | BUTTON_SIDE2 | ← | SW10.1 |
| PD12 | 59 | BUTTON_SIDE3 | ← | SW11.1 |
| PD13 | 60 | BUTTON_UP1 | ← | SW2.1 |
| PD14 | 61 | BUTTON_UP2 | ← | SW3.1 |
| PD15 | 62 | BUTTON_UP3 | ← | SW4.1 |
| PC6 | 63 | BUTTON_UP4 | ← | SW5.1 |
| PC7 | 64 | BUTTON_UP5 | ← | SW6.2 |
| PB1 | 36 | ADC1_IN9 | ← | R3.1 与 R4.2 的分压点 |

SW8.C 接地。8 MHz 晶振 X1 的 1、3 脚分别接 PH0（12，OSC_IN）和 PH1（13，OSC_OUT）。

<a id="probes"></a>
## 逻辑分析仪接线建议

**尚未接线。** 下表每行是一种独立的 LA1010 接法。换组前先核对实际夹点，GND 接 H3.6。CH7 固定建议接启动日志，方便对齐事件。

| 场景 | CH0 | CH1 | CH2 | CH3 | CH4 | CH7 |
|---|---|---|---|---|---|---|
| 屏幕刷新 | H2.1 CLK | H2.2 DIN | H2.3 DC | H2.4 RST | H2.5 BUSY | H3.3 TX |
| DAC 控制 | PB10 SCL | PB11 SDA | PD8 RST | PD9 MUTE | PB14 检测 | H3.3 TX |
| 音频数据 | PB13 BCLK | PB12 LRCK | PB15 DATA | PD9 MUTE | PB14 检测 | H3.3 TX |

开始采集前补记实际设备、通道和夹点。串口号按本机当次枚举结果选择。
