# U2HTS
基于树莓派RP2系列MCU的USB HID多点触摸屏方案。  
`U2HTS` 是 **U**SB to **H**ID **T**ouch**S**creen 的缩写。  
**注意**: 本项目仍在大量开发中。欢迎开 issue 和提 pr。

# 特性
- 支持多点触摸（最多255点）
- 支持I2C与SPI总线
- 支持检测控制器
- 支持配置触摸屏方向
- 支持读取控制器参数
- 支持按键动态切换配置
- 支持LED灯指示系统状态
- 支持持久化保存配置

# 触摸控制器
参考[U2HTS touch controllers](https://github.com/U2HTS/u2hts_touch_controllers/blob/main/README.md)

# 配置
内置4个配置：
| 配置 | X轴反转 | Y轴反转 | XY轴交换 |
| --- | --- | --- | --- |
| 1 | N | N | N |
| 2 | Y | N | Y |
| 3 | Y | Y | N |
| 4 | N | Y | Y |

# LED 闪烁解码
如果LED出现规律性闪烁，且主机未识别到设备，则代表出现错误。
| 闪烁次数 | 错误 |
| --- | --- |
| 1 | 未检测到I2C从机 |
| 2 | 控制器不兼容 |
| 3 | 未配置必要的参数 |
| 4 | 控制器初始化失败 |
| 5 | 控制器配置无效 |
  
如果处于配置模式下，LED会常亮。按下一次按键LED会闪烁`n`次，代表切换到第`n`个配置。   

# 按键
*进入配置模式*: 长按1秒  
*切换配置*: 短按  
在一段时间(~5秒)内无操作则应用新配置（如开启`U2HTS_ENABLE_PERSISTENT_CONFIG`则还会写入配置到flash中）。

# 配置
| 配置 | 变量名 | 可选值 |
| --- | --- | --- |
| 控制器名 | `controller` | 参考`触摸控制器`一节 |
| 总线类型 | `bus_type` | 参考[u2hts_core.h](https://github.com/U2HTS/u2hts_core/blob/main/u2hts_core.h), 默认为`UB_I2C` |
| 反转X轴 | `x_invert` | 0/1 |
| 反转Y轴 | `y_invert` | 0/1 |
| X轴偏移量 | `x_offset` | int16_t |
| Y轴偏移量 | `y_offset` | int16_t |
| 交换XY轴 | `x_y_swap` | 0/1 |
| 轮询模式 | `polling_mode` | 0/1 |
| 回报延时 | `report_delay` | uint32_t, 默认为0 |
| 中断标志 | `int_flag` | 参考[u2hts_core.h](https://github.com/U2HTS/u2hts_core/blob/main/u2hts_core.h) |
| 自定义控制器配置 | `custom_controller_config` | 字符串, 最多512字节 |

如果控制器不支持读取配置，则必须配置以下参数：
| 配置 | 变量名 | 最大值 |
| --- | --- | --- |
| 最大触摸点数 | `max_tps` | 10 |
| X轴最大值 | `x_max` | 4095 |
| Y轴最大值 | `y_max` | 4095 |

通常控制器驱动会设置总线的默认参数，也可以将其覆盖(**注意：如启用覆盖则对应总线所有配置项均需要配置**): 
| 配置 | 变量名 | 可选值 |
| --- | --- | --- |
| 覆盖I2C配置 | `override_i2c_config` | 0/1 |
| I2C从机地址 | `primary_i2c_addr` | 7位地址 |
| I2C速度 | `i2c_speed` | uint32_t |
| 覆盖SPI配置 | `override_spi_config` | 0/1 |
| SPI速度 | `spi_speed` | uint32_t |
| SPI CPHA | `spi_cpha` | 0/1 |
| SPI CPOL | `spi_cpol` | 0/1 |

# 自定义控制器配置
如果控制器需要一些额外参数进行配置，可以将配置以键值对的方式写入到[custom_controller_config](https://github.com/U2HTS/u2hts_core/blob/main/u2hts_core.h)中，再在控制器驱动中获取该配置项。  
配置格式为`xxx.yyy=zzz`，多个配置项使用空格分开，如`aaa.bbb=ccc foo.bar=yum`。  
在[u2hts_core.h](https://github.com/U2HTS/u2hts_core/blob/main/u2hts_core.h)处定义了`custom_controller_config`的最大长度和最大键长度。  
查看[dummy_test.c](https://github.com/U2HTS/u2hts_touch_controllers/blob/main/dummy_test.c)来获取实际使用案例。

# 移植
| MCU | 按键配置 | 保存配置 | LED | 
| --- | --- | --- | --- |
| RP2040/RP2350 | Y | Y | Y |
| [STM32F070F6](https://github.com/U2HTS/U2HTS_F070F6) | Y | Y | Y |
| CH32X033F8 | Y | Y | Y |
| [CH32V003J4M6](https://github.com/U2HTS/U2HTS_V003J4) | N | N | N |
| [Linux gadget](https://github.com/U2HTS/U2HTS_Linux) | N | N | N |

# RP2 电路
`u2hts_rp2.h`: 
```c
#ifndef PICO_DEFAULT_I2C_SDA_PIN
#define U2HTS_I2C_SDA 4
#else
#define U2HTS_I2C_SDA PICO_DEFAULT_I2C_SDA_PIN
#endif

#ifndef PICO_DEFAULT_I2C_SCL_PIN
#define U2HTS_I2C_SCL 5
#else
#define U2HTS_I2C_SCL PICO_DEFAULT_I2C_SCL_PIN
#endif

#ifndef U2HTS_TP_INT
#define U2HTS_TP_INT 2
#endif

#ifndef U2HTS_TP_RST
#define U2HTS_TP_RST 3
#endif

#ifndef U2HTS_USR_KEY
#define U2HTS_USR_KEY 6
#endif
```
所有I/O端口直接连接即可，无需任何上/下拉电阻。  

# RP2 配置
RP2支持通过`Picotool`工具来修改触摸屏相关设置，不需要重新生成固件。  
```bash
picotool config -s x_invert 1 build/U2HTS.uf2
picotool load -f build/U2HTS.uf2
```

# RP2 构建
## VSCode 扩展
安装`VS code`和`Raspberry Pi Pico`扩展, 导入项目后构建即可。  
## 借助GitHub actions构建
点击`fork`按钮，将本仓库fork到你的账号下。  
点击`Actions`标签页，点击`Enable workflow`。  
点击左边的`Build firmware`，点击`Run workflow`。  
构建完成后下载产物即可。
## 手动构建
```bash
sudo apt install gcc-arm-none-eabi libnewlib-dev libnewlib-arm-none-eabi ninja-build cmake
git clone https://github.com/U2HTS/U2HTS.git --recursive --depth 1
cd U2HTS
PICO_SDK_FETCH_FROM_GIT=1 PICO_SDK_FETCH_FROM_GIT_TAG=2.3.1 cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=MinSizeRel
cmake --build build
```

# RP2 FreeRTOS
```bash
PICO_SDK_FETCH_FROM_GIT=1 PICO_SDK_FETCH_FROM_GIT_TAG=2.3.1 cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=MinSizeRel -DU2HTS_ENABLE_FREERTOS=ON
cmake --build build
```
