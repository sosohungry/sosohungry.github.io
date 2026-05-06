# ESP-IDF 开发快速入门

## ESP-IDF 简介

ESP-IDF (Espressif IoT Development Framework) 是乐鑫官方提供的 ESP32 开发框架，使用 C/C++ 开发。

## 环境搭建

### 1. 安装 ESP-IDF

```bash
# Linux/macOS
mkdir -p ~/esp
cd ~/esp
git clone --recursive https://github.com/espressif/esp-idf.git
cd esp-idf
./install.sh
. ./export.sh
```

### 2. Windows

下载安装包：[ESP-IDF 安装器](https://dl.espressif.com/dl/esp-idf/)

## 项目结构

```
my_esp32_project/
├── CMakeLists.txt          # CMake 构建配置
├── main/
│   ├── CMakeLists.txt
│   ├── main.c              # 应用入口
│   └── Kconfig.projbuild   # 组件配置
├── Makefile                # 兼容旧版 Make
└── README.md
```

## Hello World 示例

### main.c

```c
#include <stdio.h>
#include "freertos/FreeRTOS.h"
#include "freertos/task.h"

void app_main(void) {
    printf("Hello, ESP32!\n");

    // 创建任务
    xTaskCreate(&led_task, "led_task", 2048, NULL, 1, NULL);
}

void led_task(void* param) {
    while (1) {
        printf("LED Blink\n");
        vTaskDelay(pdMS_TO_TICKS(1000));
    }
}
```

## 编译与烧录

```bash
# 配置项目
idf.py set-target esp32
idf.py menuconfig

# 编译
idf.py build

# 烧录
idf.py -p /dev/ttyUSB0 flash

# 监视输出
idf.py -p /dev/ttyUSB0 monitor
```

## GPIO 操作

```c
#include "driver/gpio.h"

#define LED_PIN GPIO_NUM_2

void gpio_init() {
    gpio_reset_pin(LED_PIN);
    gpio_set_direction(LED_PIN, GPIO_MODE_OUTPUT);
}

void led_toggle() {
    gpio_set_level(LED_PIN, !gpio_get_level(LED_PIN));
}
```

## FreeRTOS 任务

```c
// 创建任务
TaskHandle_t task_handle;
xTaskCreatePinnedToCore(
    task_function,     // 任务函数
    "TaskName",        // 任务名称
    4096,             // 栈大小
    NULL,             // 参数
    1,                // 优先级
    &task_handle,     // 句柄
    0                 // CPU 核心 (0 或 1)
);

// 删除任务
vTaskDelete(task_handle);

// 延时
vTaskDelay(pdMS_TO_TICKS(1000));  // 1000ms
```

## 常用组件

| 组件 | 说明 |
|------|------|
| esp_timer | 硬件定时器 |
| esp32/spi_flash | Flash 存储 |
| nvs_flash | 非易失存储 |
| esp_wifi | Wi-Fi 连接 |
| esp_bt | 蓝牙 |

## 调试技巧

```bash
# 查看可用端口
idf.py list-ports

# 烧录 bootloader
idf.py bootloader

# 烧录分区表
idf.py partition_table

# 合并固件
esptool.py merge_bin -o combined.bin @flash_args
```
