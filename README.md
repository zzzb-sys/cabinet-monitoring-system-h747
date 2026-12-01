# STM32 工业机柜环境监护系统

本项目用 STM32H747 监测机柜的温湿度和水浸状态。板载 LCD 显示读数与告警，Qt 上位机可查看监测数据、导出日志和更新固件。

## 数据路径

```mermaid
flowchart LR
    TH["温湿度传感器"] -->|"RS485 / Modbus RTU"| CM4["Cortex-M4"]
    WATER["水浸探头"] -->|"ADC"| CM4
    CM4 -->|"OpenAMP"| CM7["Cortex-M7"]
    CM7 --> LCD["LVGL 界面"]
    CM7 --> LOG["SDNAND 告警日志"]
    CM7 <-->|"USB CDC / Modbus RTU"| PC["Qt 上位机"]
    CM7 <-->|"W5500 / TCP"| PC
```

CM4 作为 Modbus RTU 主站轮询温湿度传感器。CM7 通过 USB CDC 提供 Modbus RTU 从站接口，Qt 监控页从这里读取数据。告警日志由 FatFs 管理，文件采用 CSV 格式。

升级与日志导出使用独立的 TCP 连接。板端 W5500 主动连接 Qt 上位机，升级端口默认是 `5000`，日志端口默认是 `5001`。网络配置见 [`bsp_w5500_conf.h`](stm32h7-machine-controller/BSP/W5500/bsp_w5500_conf.h)。

升级时，固件写入目标核的非活动槽。设备完成 Flash 内容的 CRC32 校验后记录待试启动槽位，再复位进入启动流程。EEPROM 保存槽位状态。

## 工程入口

| 目录 | 用途 |
| --- | --- |
| [`Bootloader`](Bootloader/) | 启动固件。根据槽位状态选择应用镜像。 |
| [`stm32h7-machine-controller`](stm32h7-machine-controller/) | 机柜监护固件。CM4 负责采集，CM7 负责显示、通信和告警日志。 |
| [`OTA`](OTA/) | Qt 上位机。工程入口为 [`OTA.pro`](OTA/OTA.pro)。 |

## 构建

### STM32 固件

需要 GNU Make 和 Arm GNU 工具链。把 `arm-none-eabi-gcc` 所在目录加入 `PATH`，也可以用 `GCC_PATH` 指定工具链的 `bin` 目录。在仓库根目录执行以下命令。

```sh
make -C Bootloader/Makefile
make -C stm32h7-machine-controller/Makefile
make -C stm32h7-machine-controller/Makefile/CM7 slot-b
```

主应用的默认构建会生成 CM4 的固定入口和 A/B 两套镜像，同时生成 CM7 的 A 槽镜像。第三条命令单独构建 CM7 的 B 槽。OTA 时选用与目标核及槽位对应的 `.bin` 镜像。

### Qt 上位机

在 Qt Creator 中打开 [`OTA/OTA.pro`](OTA/OTA.pro)，选择支持 C++17 的桌面套件并构建。工程使用 qmake，需要 Qt Widgets、Qt Network 和 Qt SerialPort。构建目标为 `OTA_Host`。

## 上位机连接

用 USB 将板卡接到电脑。在监控页选中设备的虚拟串口并打开，页面会轮询温湿度和水浸读数。

升级走网络。在 Qt 界面选 `TCP / 网络` 并开始监听，等设备连入后再选目标核和镜像。上位机可先读取设备信息，查看当前槽位和非活动槽。设备重启后，可从 Bootloader 的串口输出核对 CM7 的跳转槽位。

在日志页启动单独的监听。设备连入后可查看日志列表，下载的 CSV 可以在界面预览或另存。
