# WiFi 与 BLE 开发指南

## Wi-Fi 连接

### STA 模式（Station）

```c
#include "esp_wifi.h"
#include "esp_event.h"
#include "nvs_flash.h"

void wifi_init_sta() {
    // 初始化 NVS
    ESP_ERROR_CHECK(nvs_flash_init());

    // 创建默认事件循环
    ESP_ERROR_CHECK(esp_netif_init());
    ESP_ERROR_CHECK(esp_event_loop_create_default());
    esp_netif_create_default_wifi_sta();

    // Wi-Fi 配置
    wifi_init_config_t cfg = WIFI_INIT_CONFIG_DEFAULT();
    ESP_ERROR_CHECK(esp_wifi_init(&cfg));

    wifi_config_t wifi_config = {
        .sta = {
            .ssid = "YourSSID",
            .password = "YourPassword",
            .threshold.authmode = WIFI_AUTH_WPA2_PSK,
        },
    };

    ESP_ERROR_CHECK(esp_wifi_set_mode(WIFI_MODE_STA));
    ESP_ERROR_CHECK(esp_wifi_set_config(WIFI_IF_STA, &wifi_config));
    ESP_ERROR_CHECK(esp_wifi_start());

    printf("Wi-Fi STA 模式启动\n");
}
```

### AP 模式（SoftAP）

```c
void wifi_init_softap() {
    esp_netif_init();
    esp_event_loop_create_default();
    esp_netif_create_default_wifi_ap();

    wifi_config_t ap_config = {
        .ap = {
            .ssid = "ESP32_AP",
            .ssid_len = strlen("ESP32_AP"),
            .password = "12345678",
            .max_connection = 4,
            .authmode = WIFI_AUTH_WPA2_PSK,
        },
    };

    ESP_ERROR_CHECK(esp_wifi_set_mode(WIFI_MODE_AP));
    ESP_ERROR_CHECK(esp_wifi_set_config(WIFI_IF_AP, &ap_config));
    ESP_ERROR_CHECK(esp_wifi_start());
}
```

### 事件处理

```c
esp_event_handler_instance_t instance_any_id;
esp_event_handler_instance_t instance_got_ip;

ESP_ERROR_CHECK(esp_event_handler_instance_register(
    WIFI_EVENT, ESP_EVENT_ANY_ID, &event_handler, NULL, &instance_any_id));
ESP_ERROR_CHECK(esp_event_handler_instance_register(
    IP_EVENT, IP_EVENT_STA_GOT_IP, &event_handler, NULL, &instance_got_ip));

void event_handler(void* arg, esp_event_base_t base, int32_t id, void* event_data) {
    if (base == WIFI_EVENT) {
        switch (id) {
            case WIFI_EVENT_STA_START:
                esp_wifi_connect();
                break;
            case WIFI_EVENT_STA_DISCONNECTED:
                // 重连逻辑
                break;
        }
    } else if (base == IP_EVENT) {
        if (id == IP_EVENT_STA_GOT_IP) {
            ip_event_got_ip_t* event = (ip_event_got_ip_t*)event_data;
            printf("获取 IP: " IPSTR "\n", IP2STR(&event->ip_info.ip));
        }
    }
}
```

## BLE 开发

### BLE 服务端

```c
#include "esp_gap_ble_api.h"
#include "esp_gattc_api.h"
#include "esp_bt_main.h"

#define GATTC_TAG "GATTC_DEMO"
#define PROFILE_NUM 1
#define PROFILE_A_APP_ID 0

static esp_gatt_srvc_id_t demo_service = {
    .id = {
        .uuid = {.len = ESP_UUID_LEN_128, .uuid.uuid128 = "12345678-1234-1234-1234-123456789012"},
        .inst_id = 0,
    },
    .is_primary = true,
};

void ble_init() {
    esp_bt_controller_config_t bt_cfg = BT_CONTROLLER_INIT_CONFIG_DEFAULT();
    esp_bt_controller_init(&bt_cfg);
    esp_bt_controller_enable(ESP_BT_MODE_BLE);

    esp_bluedroid_init();
    esp_bluedroid_enable();

    // 创建 GATT 服务
    esp_ble_gatts_create_service(gatts_if, &demo_service, 4);
}
```

### BLE 特征值

```c
// 定义特征值 UUID
esp_bt_uuid_t char_uuid = {
    .len = ESP_UUID_LEN_16,
    .uuid.uuid16 = 0xFF01,
};

// 创建特征值
esp_ble_gatts_add_char(gatts_if, service_handle, &char_uuid,
    ESP_GATT_PERM_READ | ESP_GATT_PERM_WRITE,
    ESP_GATT_CHAR_PROP_BIT_READ | ESP_GATT_CHAR_PROP_BIT_WRITE,
    NULL, NULL);

// 读取回调处理
static esp_gatt_status_t gatts_read_attr_control(esp_gatt_if_t gatts_if, uint16_t conn_id,
    uint16_t handle, uint32_t trans_id, esp_gatt_rsp_t *rsp) {
    rsp->attr_value.len = strlen("Hello BLE");
    memcpy(rsp->attr_value.value, "Hello BLE", rsp->attr_value.len);
    return ESP_GATT_OK;
}
```

## Wi-Fi + BLE 共存

```menuconfig
# 在 menuconfig 中启用
# Component config → Bluetooth → Bluedroid → ENABLE BLE
# Component config → Wi-Fi → WiFi NVS Flash → ENABLE
# Component config → ESP32-specific → WiFi BLE coexistence
```

```c
// 启用共存模式
esp_coex_wifi_bt_coex_enable();
```

## 功耗优化

```c
// 设置 Wi-Fi 功耗模式
esp_wifi_set_ps(WIFI_PS_NONE);        // 全功耗
esp_wifi_set_ps(WIFI_PS_MIN_MODEM);   // 节能模式
esp_wifi_set_ps(WIFI_PS_MAX_MODEM);   // 最大节能

// 设置 BLE 功耗
esp_ble_tx_power_set(ESP_BLE_PWR_TYPE_ADV, ESP_PWR_LVL_P3);  // 高功率
esp_ble_tx_power_set(ESP_BLE_PWR_TYPE_ADV, ESP_PWR_LVL_N12); // 低功率
```
