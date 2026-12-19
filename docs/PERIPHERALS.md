# F429 播放器外设配置

STM32F429VIT6 · LQFP100 · CubeMX 6.16.1 · STM32Cube FW_F4 V1.28.3

移植时按 [CubeMX 工程](../F429_Player_remake.ioc) 配置初始值，再应用各节的运行时设置。连接器、芯片脚号和探头分配见 [接线图](wiring.md)。

| 用途 | CubeMX 外设 | 运行时要点 |
|---|---|---|
| [日志与调试](wiring.md#h3) | USART1、SYS | 115200 8N1，SWD |
| [墨水屏](wiring.md#epd) | SPI1、GPIO | 10.5 MHz，只发不收 |
| [音频](wiring.md#audio) | I2C2、I2S2、USB OTG FS、EXTI14 | I2S 按音源切换，USB 固定 96 kHz / 32 bit |
| [存储](wiring.md#sd) | SDIO | 初始化 1 bit，传输 4 bit |
| [输入与电池](wiring.md#input) | TIM3、GPIO、ADC1 | 编码器 TI12，ADC 单次轮询 |

## 时钟

| 项目               | 配置                    |
|--------------------|-------------------------|
| HSE                | 8 MHz 外部晶振，PH0/PH1 |
| 主 PLL             | M=8，N=336，P=2，Q=7    |
| SYSCLK / HCLK      | 168 MHz                 |
| APB1 / APB1 定时器 | 42 MHz / 84 MHz         |
| APB2 / APB2 定时器 | 84 MHz / 168 MHz        |
| USB / SDIO 时钟域  | 48 MHz                  |
| PLLI2S             | N=258，R=3，输出 86 MHz |
| HAL 时基           | TIM14，1 ms             |
| RTOS Tick          | SysTick，1000 Hz        |

## 内存与 FreeRTOS

| 区域   | 起始地址   | 容量     | 用途                     |
|--------|------------|----------|--------------------------|
| Flash  | 0x08000000 | 2048 KiB | 程序与常量               |
| SRAM   | 0x20000000 | 192 KiB  | 全局数据、主栈与外设缓冲 |
| CCMRAM | 0x10000000 | 64 KiB   | LVGL 24 KiB＋FreeRTOS 40 KiB |

FreeRTOS 使用 `heap_4.c`，堆大小为 40960 字节。动态任务栈、任务控制块、队列和信号量从该堆分配；music 任务的 16 KiB 栈及 TCB 静态放在普通 SRAM。

[链接脚本](../STM32F429XX_FLASH.ld) 将 LVGL 池和 FreeRTOS 堆分别放在 CCMRAM 的 `.lvgl_heap` 与 `.freertos_heap`，均为 NOLOAD。两项预留合计 64 KiB，已占满该区的链接空间。DMA 缓冲放在普通 SRAM，不能放进 CCMRAM。

[默认任务](../Core/Src/freertos.c) 为 Normal 优先级，栈 4096 字节。先初始化 USB Device，再调用 `app_main()`。入口返回后执行 `vTaskDelete(NULL)`。

## USART1 与 SWD

- USART1 选 Asynchronous，PA9 TX、PA10 RX，AF7 推挽，无上下拉，Very High。115200 baud，8 位数据、无校验、1 位停止位，16 倍过采样，收发模式，无硬件流控。
- [日志模块](../User/components/log/log.h) 绑定 huart1，TX 使用 DMA。RX 配置 DMA 不代表固件已经启动接收。
- SYS Debug 选 Serial Wire，PA13 SWDIO、PA14 SWCLK。PB3、PB4 和 PA15 已用于旋钮和卡检测，保留 SWD 模式。

## SPI1 与 SSD1685 墨水屏

SPI1 设 Master、2 Lines、8 bit、MSB First、CPOL Low、CPHA 1 Edge、软件 NSS，APB2 分频 8。板上仅连接 SCK 与 MOSI，未使用 MISO。

| 引脚 | 功能 | GPIO 参数 |
|---|---|---|
| PA5、PA7 | SCK、MOSI | AF5 推挽，无上下拉，Very High |
| PC4、PC5 | DC、RST | 推挽输出，Low，初值低 |
| PB0 | BUSY | 上拉输入，高电平忙 |

[屏驱动](../User/components/display/stm_ssd1685/README.md) 在复位后等待 BUSY 释放。SPI DMA 结束只表示数据发送完成，刷新结束看 BUSY。

## 音频控制与 I2S2

| 功能 | 引脚 | 配置 |
|---|---|---|
| I2C2 | PB10 SCL、PB11 SDA | AF4 开漏、上拉、Very High，100 kHz，7 位地址，Duty Cycle 2，模拟滤波开，数字滤波 0 |
| I2S2 | PB12 WS、PB13 CK、PB15 SD | AF5 推挽、无上下拉、Low，Master Transmit，Philips，CPOL Low，半双工，MCLK 关闭 |
| ES9018_RST、MAX97220_MUTE | PD8、PD9 | 推挽输出、无上下拉、Low，初值低 |
| EAR_DET | PB14 | 上拉，EXTI14 双边沿，低电平插入 |

[ES9018K2M](../User/components/es9018/README.md) 使用 7 位地址 `0x48`。拔出耳机时中断立即拉低 PD9 静音。插入消抖 30 ms，播放有效时才允许解除静音。

**CubeMX 初值**为 48 kHz、16 bit，PLLI2S N=258、R=3，计算采样率约 47.991 kHz。运行中 [audio_i2s.c](../User/components/audio/audio_i2s.c) 根据采样率重配 PLLI2S 和 16/24/32 位格式。96 kHz 档使用 N=344、R=2。时钟表以 PLLI2S 输入 1 MHz 为前提，更换晶振时核对 PLLM。

## USB OTG FS 与 USB Audio

PA11 DM、PA12 DP，AF10。Device Only、内置 PHY、Full Speed，开启 SOF，关闭 VBUS sensing 和低功耗。USB Device 选 Audio，频率填 96000。

[音频格式](../User/components/audio/usb_audio_format.h) 固定为 UAC1 双声道小端有符号 PCM，每声道 32 bit。每帧 8 字节，标称每毫秒 96 帧（768 字节），最大包 97 帧（776 字节）。移植时同时检查描述符、端点包长和 [音频通路](../User/components/audio/README.md)，不能只改 CubeMX 频率。

## SDIO 与 FatFs

PC8–PC11 对应 D0–D3，PC12 为 CK，PD2 为 CMD，均 AF12 推挽、上拉、Very High。PA15 为上拉输入，低电平插卡。

SDIO 上升沿，ClockDiv=0，关闭旁路、时钟节能和硬件流控。初始总线宽度 1 bit，[sdmmc.c](../User/components/fatfs/sdmmc.c) 初始化卡后切换到 4 bit，传输时钟 24 MHz。DMA 使用 FIFO Full、INC4 突发。

使用 [FatFs R0.16](../User/components/fatfs/README.md)，关闭 CubeMX FatFs。逻辑盘 `0:`，代码页 936，UTF-8 TCHAR，长文件名模式 3，锁数量 8。普通 SRAM 中的 4096 字节中转区处理 CCMRAM 或未对齐缓冲。[sdcard](../User/components/sdcard/README.md) 管理挂载和拔卡。当前固件未开启预留的 SPI4 Flash。

## TIM3 与按键

TIM3 Encoder Mode TI12，PB4 CH1、PB5 CH2，AF2 上拉、Low。Prescaler=0，ARR=65535，向上计数，Clock Division=1。两路均为 Rising、Direct TI、输入分频 1、滤波 0。

PB3 为旋钮按压，PD10–PD12 为 SIDE1–3，PD13–PD15 和 PC6–PC7 依次为 UP1–5。全部使用上拉输入，按下为低。

## ADC1 电池采样

PB1 配置模拟输入、无上下拉。IN9，Rank 1，12 bit 右对齐，PCLK2/4（21 MHz），480 cycles，软件触发，单次转换，单次 EOC，轮询，无 DMA。

[电池模块](../User/components/battery/README.md) 启动时采样，此后每 5 秒取 16 次均值。按二分之一分压换算，电池电压（mV）约为 `ADC平均值 × 3300 × 2 / 4095`。移植时核对分压比和 VDDA。

## DMA 与中断

NVIC 分组为 Priority Group 4，子优先级均为 0。

| 请求       | DMA Stream / Channel    | 模式                    | 数据宽度 | 硬件优先级 | IRQ 优先级 |
|------------|-------------------------|-------------------------|----------|------------|------------|
| I2S2_TX    | DMA1 Stream4 / Channel0 | Circular                | Halfword | Very High  | 5          |
| USART1_RX  | DMA2 Stream2 / Channel4 | Normal                  | Byte     | Low        | 5          |
| SPI1_TX    | DMA2 Stream3 / Channel3 | Normal                  | Byte     | Low        | 5          |
| SDIO_RX/TX | DMA2 Stream6 / Channel4 | Peripheral Flow Control | Word     | Low        | 5          |
| USART1_TX  | DMA2 Stream7 / Channel4 | Normal                  | Byte     | Low        | 5          |

| 中断                             | 优先级 |
|----------------------------------|-------:|
| EXTI15_10、SPI1、SPI2、SDIO、USART1、OTG_FS |      5 |
| TIM8_TRG_COM_TIM14               |     15 |
| SysTick、PendSV                  |     15 |
