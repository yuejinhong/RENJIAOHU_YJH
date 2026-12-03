# RENJIAOHU_YJH
基于STM32F407的空气质量监测
# 基于STM32F407空气质量监测系统
## 项目简介
本项目使用STM32F407主控，ADC采集MP503气体传感器数据，FSMC并行驱动LCD屏幕，RGB三色灯 + 4颗LED做状态指示，板载按键实现人机交互。

### 功能清单
1. LCD三页面：实时监测页、统计页、关于页
2. 按键功能：K1翻页、K2统计清零、K3切换灵敏度档位、K4背光开关
3. RGB灯指示空气质量等级：优（绿色）、良（黄色）、差（红色）
4. 4颗LED作为浓度柱，气体浓度越高，点亮灯数量越多

### 硬件引脚
| 功能 | 引脚 |
| ---- | ---- |
| LCD FSMC并口 | PD、PE |
| 气体传感器 | PC3（ADC） |
| RGB三色灯 | PB0、PB1、PB2（共阳极） |
| LED浓度柱 | PE0~PE3 |
| 按键K1~K4 | PB12~PB15 |
| LCD背光 | PD2 |

### 开发环境
Keil MDK5 + STM32CubeMX
配置
<img width="1280" height="800" alt="屏幕截图 2026-12-03 115404" src="https://github.com/user-attachments/assets/10a9c668-5809-4a33-9d62-4387898fc6ef" />
<img width="1280" height="797" alt="屏幕截图 2026-12-03 115411" src="https://github.com/user-attachments/assets/32e1a0a9-ed23-4731-9520-cf0b266db7e5" />
<img width="1277" height="799" alt="屏幕截图 2026-12-03 115414" src="https://github.com/user-attachments/assets/8fb929b3-945d-469d-bba4-530a8d2ffe3a" />
