Mango Uno [english]()

## 简介
Mango Uno[原理图](./doc/Mango-Uno.pdf)是基于国产芯片LGT8F328P-QFP32替代Atmega328P([两款芯片的差异对比]())而重新设计生产一款可以兼容替代arduino uno的兼容性主板。
Mango Uno特点如下

- 尺寸接口完全兼容Arduino Uno主板，所有器件采用全贴片，背面平整;
- 主芯片为LGT8F328P，带外置16M晶振，串口芯片为原装CH340G芯片带外置晶振，精度更高更稳定;
-  所有引脚引出，预留了焊接位，扩展的I2C, UART, A6, A7接口;
-  主板的3.3V输出电流可达500mA电流，使得主板可以外接更多的外设;
- 二极管采用低压SS34可以过电流3A，扩展外部电流时承受更大电流.

## Mango-Uno和Arduino Uno区别

| 主控                     | LGT8F328P-QFN32                    | ATMEGA328P-PU      |
| ------------------------ | ---------------------------------- | ------------------ |
| **串口芯片**             | Ch340G                             | Atmega16u2         |
| **输入电压**             | 6~12V                              | 6~12V              |
| **工作电压 (输出电流) ** | 5V(1000mA)                         | 5V(500mA)          |
| **3.3V最大输出电流**     | 500mA                              | 150mA              |
| **主频**                 | 外部16M晶振（最大可以配置内部32M） | 外部晶振 16M       |
| **Flash**                | 32K（引导占1K，模拟errom占2k）     | 32K(引导占0.5k)    |
| **SRAM**                 | 2K                                 | 2K                 |
| **ERROM**                | 1k                                 | 1K                 |
| **数字IO数量**           | 19                                 | 14                 |
| **PWM**                  | 6                                  | 6                  |
| **ADC**                  | 8通道 12Bit                        | 6通道 10Bit        |
| **基准电压和精度**       | 1.024V/2.048V/4.096V ±1%           | 1.1V  ±0.2%        |
| **DAC**                  | 1通道8位                           | 无                 |
| **I/O直流输出能力**      | 30mA (其中6路支持80mA大电流）      | 20mA               |
| **bootloader烧录方式**   | SWD                                | SPI                |
| **尺寸**                 | 68.6 x 53.4 mm 20g                 | 68.6 x 53.4 mm 25g |



## 产品引脚图如下：



![Mango-Uno](./image./mango-uno.jpg)

## 产品使用

1、安装nulllab的[**LGT软件支持包**](https://github.com/nulllaborg/arduino_nulllab)
2、主板按照下图选择

![Board_zh](./image/Board_zh.png)

3、编程方法全部兼容Arduino语法


