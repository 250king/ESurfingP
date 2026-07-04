# ESurfingP

ESurfingP 是一个基于 ESP32 的校园网自动认证与保活项目。

项目目标是让 ESP32 连接到普通路由器下，通过捕获校园网认证重定向参数，自动完成登录认证，并定时发送心跳包，从而让路由器下的设备保持联网状态。

## 计划功能

- Wi-Fi 连接与自动重连
- 校园网 204 / 302 状态检测
- 捕获认证重定向参数
- 自动登录天翼校园网认证
- 定时心跳保活
- Web Bluetooth 配置
- 设备状态与日志上报
- OTA 固件更新

## 项目结构

```text
ESurfingP/
├── firmware/   # ESP32 固件
├── web/        # Web Bluetooth 配置页面
├── server/     # 日志、设备绑定、OTA 后台
└── README.md