Initial code was implemented on STM32F401RE Nucleo board, porting from official STM32F4Discovery wave recorder demo.

STM32F4Discovery: 
http://www.st.com/web/catalog/tools/FM116/SC959/SS1532/PF252419

The firmware is based on stm32f4cube firmware v1.5.

The default configuration of STM32F401RE Nucleo does NOT output UART2 (PA2, PA3) signal to pin header directly. You need some solder work. Referring to datasheet, SB13 and SB14 jump resistor on the back side of the board should be removed and SB62 and SB63 should be shorted.

The mcu model of STM32F4Discovery board is STM32F407VGT6, where:

V stands for 100pin, G for 1M flash, T for LQFP package and 6 for -40 to 85 degree temp range.

According to code, I2S_CK is assigned to PB10 (Pin 47) and I2S_SD is assigned to PC3 (Pin 18), respectively. 

```C
#define I2S2                            SPI2
#define I2S2_CLK_ENABLE()               __SPI2_CLK_ENABLE()
#define I2S2_SCK_PIN                    GPIO_PIN_10
#define I2S2_SCK_GPIO_PORT              GPIOB
#define I2S2_SCK_GPIO_CLK_ENABLE()      __GPIOB_CLK_ENABLE()
#define I2S2_SCK_AF                     GPIO_AF5_SPI2

#define I2S2_MOSI_PIN                   GPIO_PIN_3
#define I2S2_MOSI_GPIO_PORT             GPIOC
#define I2S2_MOSI_GPIO_CLK_ENABLE()     __GPIOC_CLK_ENABLE()
#define I2S2_MOSI_AF                    GPIO_AF5_SPI2
```

On STM32F401RET6 (Nucleo)

PB13 (pin 34) is used as I2S2_CK and PB15 (pin 36) is used as I2S2_SD;

On STM32F401CxU6 (Jawbone, 48pin UQFN48 package)

PB13 is pin 26 and PB15 is pin 28 respectively.

The pin usage should be updated accordingly and alternative function settings (AF5) are the same, referring to Table 9. Alternate function mapping in datasheet if you need solid confirmation.

```C
#define I2S2                            SPI2
#define I2S2_CLK_ENABLE()               __SPI2_CLK_ENABLE()
#define I2S2_SCK_PIN                    GPIO_PIN_13
#define I2S2_SCK_GPIO_PORT              GPIOB
#define I2S2_SCK_GPIO_CLK_ENABLE()      __GPIOB_CLK_ENABLE()
#define I2S2_SCK_AF                     GPIO_AF5_SPI2

#define I2S2_MOSI_PIN                   GPIO_PIN_15
#define I2S2_MOSI_GPIO_PORT             GPIOB
#define I2S2_MOSI_GPIO_CLK_ENABLE()     __GPIOB_CLK_ENABLE()
#define I2S2_MOSI_AF                    GPIO_AF5_SPI2
```