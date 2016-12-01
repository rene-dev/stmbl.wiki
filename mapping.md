# Version 3 #
#### PCB Version 3.3
##### F4
| connector | signal      | pin  | function block | usage |
|:----------|:------------|:-----|:---------------|:------|
| CMD:1/2   | CMD:A       | PA9  | TIM1:CH2       | enc   |
| CMD:1/2   | CMD:A       | PA9  | IN             |       |
| CMD:3/6   | CMD:B       | PA8  | TIM1:CH1       | enc   |
| CMD:3/6   | CMD:B       | PA8  | IN             |       |
| CMD:4/5   | CMD:Z       | PD2  | IN             | (enc) |
| CMD:4/5   | CMD:EN      | PC12 | IN             | en    |
| CMD:4/5   | CMD:RX      | PD2  | UART5:RX       | RS485 |
| CMD:4/5   | CMD:TX      | PC12 | UART5:TX       | RS485 |
|           | CMD:TX_EN   | PB13 | OUT            | RS485 |
|           | CMD:TX_EN   | PB13 | TIM1:CH1n      |       |
| FB:1/2    | FB:A        | PC6  | TIM3:CH1       | enc   |
| FB:1/2    | FB:A        | PC6  | TIM8:CH1       |       |
| FB:1/2    | FB:A        | PC6  | IN             |       |
| FB:1/2    | FB:SIN      | PC4  | ADC1:CH14      | res   |
| FB:1/2    | FB:SIN      | PC4  | ADC2:CH14      |       |
| FB:1/2    | FB:SIN      | PC4  | IN             |       |
| FB:3/6    | FB:B        | PC7  | TIM3:CH2       | enc   |
| FB:3/6    | FB:B        | PC7  | TIM8:CH2       |       |
| FB:3/6    | FB:B        | PC7  | USART6:RX      |       |
| FB:3/6    | FB:B        | PC7  | IN             |       |
| FB:3/6    | FB:COS      | PC5  | ADC1:CH15      |       |
| FB:3/6    | FB:COS      | PC5  | ADC2:CH15      | res   |
| FB:3/6    | FB:COS      | PC5  | ADC2:CH15      |       |
| FB:4/5    | FB:Z        | PB11 | IN             | (enc) |
| FB:4/5    | FB:RX       | PB11 | UART3:RX       | RS485 |
| FB:4/5    | FB:RX       | PB11 | TIM2:CH4       |       |
| FB:4/5    | FB:RX       | PB11 | IN             |       |
| FB:4/5    | FB:TX       | PB10 | UART3:TX       | RS485 |
| FB:4/5    | FB:TX       | PB10 | TIM2:CH3       |       |
| FB:4/5    | FB:TX       | PB10 | OUT            |       |
|           | FB:TX_EN    | PB12 | OUT            | RS485 |
| FB:4/5    | FB:REF      | PA5  | TIM2:CH1       |       |
| FB:4/5    | FB:REF      | PA5  | TIM8:CH1N      | res   |
| FB:4/5    | FB:REF      | PA5  | IO             |       |
|           | HV:RX       | PA3  | USART2:RX      |       |
|           | HV:TX       | PA2  | USART2:TX      |       |
| FAN:1     | FAN:EN      | PC8  | OUT            | fan   |
| FAN:1     | FAN:EN      | PC8  | TIM3:CH3       |       |
| FAN:1     | FAN:EN      | PC8  | TIM8:CH3       |       |
| BRAKE:1   | BRAKE:EN    | PC9  | OUT            | brake |
| BRAKE:1   | BRAKE:EN    | PC9  | TIM3:CH4       |       |
| BRAKE:1   | BRAKE:EN    | PC9  | TIM8:CH4       |       |
| IO:1      | IO:CAN1:TX  | PB9  | CAN1:TX        |       |
| IO:1      | IO:I2C:SDA  | PB9  | I2C1:SDA       |       |
| IO:1      | IO:TIM:1    | PB9  | TIM11:CH1      |       |
| IO:1      | IO:TIM:1    | PB9  | TIM4:CH4       |       |
| IO:1      | IO:IO:1     | PB9  | IO             |       |
| IO:3      | IO:CAN1:RX  | PB8  | CAN1:TX        |       |
| IO:3      | IO:I2C:SCL  | PB8  | I2C1:SCL       |       |
| IO:3      | IO:TIM:3    | PB8  | TIM10:CH1      |       |
| IO:3      | IO:TIM:3    | PB8  | TIM4:CH3       |       |
| IO:3      | IO:IO:3     | PB8  | IO             |       |
| IO:4      | IO:RX       | PB7  | USART1:RX      |       |
| IO:4      | IO:I2C:SDA  | PB7  | I2C1:SDA       |       |
| IO:4      | IO:TIM:4    | PB7  | TIM4:CH2       |       |
| IO:4      | IO:IO:4     | PB7  | IO             |       |
| IO:5      | IO:TX       | PB6  | USART1:TX      |       |
| IO:5      | IO:I2C:SCL  | PB6  | I2C1:SCL       |       |
| IO:5      | IO:CAN2:TX  | PB6  | CAN2:TX        |       |
| IO:5      | IO:TIM:5    | PB6  | TIM4:CH1       |       |
| IO:5      | IO:IO:5     | PB6  | IO             |       |
| IO:6      | IO:SPI:MOSI | PB5  | SPI1:MOSI      |       |
| IO:6      | IO:CAN2:RX  | PB5  | CAN2:RX        |       |
| IO:6      | IO:I2S:SD   | PB5  | I2S3:SD        |       |
| IO:6      | IO:TIM:6    | PB5  | TIM3:CH2       |       |
| IO:6      | IO:IO:6     | PB5  | IO             |       |
| IO:7      | IO:SPI:MISO | PB4  | SPI1:MISO      |       |
| IO:7      | IO:I2S:E_SD | PB4  | I2S3:EXT_SD    |       |
| IO:7      | IO:TIM:7    | PB4  | TIM3:CH1       |       |
| IO:7      | IO:IO:7     | PB4  | IO             |       |
| IO:8      | IO:SPI:SCK  | PB3  | SPI1:SCK       |       |
| IO:8      | IO:I2S:SCK  | PB3  | I2S3:SCK       |       |
| IO:8      | IO:TIM:8    | PB3  | TIM2:CH2       |       |
| IO:8      | IO:IO:8     | PB3  | IO             |       |
|           | LED:G       | PC11 | IO             |       |
|           | LED:R       | PC10 | IO             |       |
| USB:3     | USB:DP      | PA12 | USB:DP         |       |
| USB:3     | USB:CAN:TX  | PA12 | CAN1:TX        |       |
| USB:3     | USB:3       | PA12 | IO             |       |
| USB:2     | USB:DM      | PA11 | USB:DM         |       |
| USB:2     | USB:CAN:RX  | PA11 | CAN1:RX        |       |
| USB:2     | USB:TIM:2   | PA11 | TIM1:CH4       |       |
| USB:2     | USB:2       | PA11 | IO             |       |
| JP7:1     | JP7:SWCLK   | PA14 | SWCLK          |       |
| JP7:1     | JP7:1       | PA14 | IO             |       |
| JP7:3     | JP7:SWDIO   | PA13 | SWDIO          |       |
| JP7:3     | JP7:3       | PA13 | IO             |       |
| JP7:4     | JP7:NRST    | NRST | NRST           |       |

##### F1
| connector | signal       | pin  | function block | usage |
|:----------|:-------------|:-----|:---------------|:------|
| JP1:1     | JP7:SWCLK    | PA14 | SWCLK          |       |
| JP1:1     | JP7:1        | PA14 | IO             |       |
| JP1:3     | JP7:SWDIO    | PA13 | SWDIO          |       |
| JP1:3     | JP7:3        | PA13 | IO             |       |
| JP1:4     | JP7:NRST     | NRST | NRST           |       |
| SV1:2     | SV1:ADC:2    | PA7  | ADC1:CH7       |       |
| SV1:2     | SV1:ADC:2    | PA7  | ADC2:CH7       |       |
| SV1:2     | SV1:SPI:MOSI | PA7  | SPI1:MOSI      |       |
| SV1:2     | SV1:TIM:2    | PA7  | TIM1:CH1N      |       |
| SV1:2     | SV1:TIM:2    | PA7  | TIM3:CH2       |       |
| SV1:2     | SV1:2        | PA7  | IO             |       |
| SV1:3     | SV1:ADC:3    | PA6  | ADC1:CH6       |       |
| SV1:3     | SV1:ADC:3    | PA6  | ADC2:CH6       |       |
| SV1:3     | SV1:SPI:MISO | PA6  | SPI1:MISO      |       |
| SV1:3     | SV1:TIM:3    | PA6  | TIM3:CH1       |       |
| SV1:3     | SV1:3        | PA6  | IO             |       |
| SV1:4     | SV1:ADC:4    | PA5  | ADC1:CH5       |       |
| SV1:4     | SV1:ADC:4    | PA5  | ADC2:CH5       |       |
| SV1:4     | SV1:SPI:SCK  | PA5  | SPI1:SCK       |       |
| SV1:4     | SV1:4        | PA5  | IO             |       |
|           | LED:G        | PC2  | IO             |       |
|           | LED:Y        | PC1  | IO             |       |
|           | LED:R        | PC0  | IO             |       |
|           | ADC:DC_VOLT  | PC5  | ADC1:CH15      |       |
|           | ADC:DC_VOLT  | PC5  | ADC2:CH15      |       |
|           | ADC:DC_CUR   | PC4  | ADC1:CH14      |       |
|           | ADC:DC_CUR   | PC4  | ADC2:CH14      |       |
|           | ADC:TEMP     | PB0  | ADC1:CH8       |       |
|           | ADC:TEMP     | PB0  | ADC2:CH8       |       |
|           | HV:EN        | PB7  | TIM3:CH2       |       |
|           | HV:EN        | PB7  | IO             |       |
|           | HV:FAULT     | PB6  | IO             |       |
|           | HV:UH        | PB13 | TIM1:CH1N      |       |
|           | HV:UH        | PB13 | IO             |       |
|           | HV:UL        | PA8  | TIM1:CH1       |       |
|           | HV:UL        | PA8  | IO             |       |
|           | HV:VH        | PB14 | TIM1:CH2N      |       |
|           | HV:VH        | PB14 | IO             |       |
|           | HV:VL        | PA9  | TIM1:CH1       |       |
|           | HV:VL        | PA9  | IO             |       |
|           | HV:WH        | PB15 | TIM1:CH3N      |       |
|           | HV:WH        | PB15 | IO             |       |
|           | HV:WL        | PA10 | TIM1:CH3       |       |
|           | HV:WL        | PA10 | IO             |       |
|           | RX           | PA3  | USART2:RX      |       |
|           | TX           | PA2  | USART2:TX      |       |


# Version 4 #
##### F4
| signal   | function blocks                | pins             | note                      |
|:---------|:-------------------------------|:-----------------|:--------------------------|
| CMD_A    | tim2_ch2, usart1_rx, spi1_miso | pa15, pb7, pb4   |                           |
| CMD_A_EN | gpio                           |                  |                           |
| CMD_B    | tim2_ch1, usart1_ck, spi1_sck  | pa8, pb3         |                           |
| CMD_B_EN | gpio                           |                  |                           |
| CMD_C    | usart1_tx, spi1_mosi           | pb6, pb5         |                           |
| CMD_C_EN | gpio                           |                  |                           |
| CMD_D    | gpio                           |                  |                           |
| CMD_D_EN | gpio                           |                  |                           |
| FB0_A    | tim1_ch2, usart3_rx, spi2_miso | pe9, pb11, pb14  |                           |
| FB0_A_EN | gpio                           |                  |                           |
| FB0_B    | tim1_ch1, usart3_ck, spi2_sck  | pe11, pd10, pd13 |                           |
| FB0_B_EN | gpio                           |                  |                           |
| FB0_C    | usart3_tx, spi2_mosi           | pd8, pd15        |                           |
| FB0_C_EN | gpio                           |                  |                           |
| FB0_AIN  | adc_inX                        |                  | FB0 current/ptc/ntc sense |
| FB0_EN   | gpio                           |                  | FB0 VCC EN                |
| FB0_SIN  | adc_inX                        |                  |                           |
| FB0_COS  | adc_inX                        |                  |                           |
| I2S_CK   | i2s2_ck                        | pb10             | FB0 high res adc          |
| I2S_WS   | i2s2_ws                        | pb12             | FB0 high res adc          |
| I2S_SD   | i2s2_sd                        | pc3              | FB0 high res adc          |
| FB1_A    | tim4_ch2, usart6_rx, spi3_miso | pd12, pc7, pc11  |                           |
| FB1_A_EN | gpio                           |                  |                           |
| FB1_B    | tim4_ch1, usart6_ck, spi3_sck  | pd13, pc8, pc10  |                           |
| FB1_B_EN | gpio                           |                  |                           |
| FB1_C    | usart6_tx, spi3_mosi           | pc6, pc12        |                           |
| FB1_C_EN | gpio                           |                  |                           |
| FB1_AIN  | adc_inX                        |                  | FB1 current/ptc/ntc sense |
| FB1_EN   | gpio                           |                  | FB1 VCC EN                |
| FB1_SIN  | adc_inX                        |                  |                           |
| FB1_COS  | adc_inX                        |                  |                           |
| HV_TX    | uart4_tx                       | pa0              |                           |
| HV_RX    | uart4_rx                       | pa1              |                           |
| I2C_SCL  | i2c1_scl                       | pb8              |                           |
| I2C_SDA  | i2c1_sda                       | pb9              |                           |
| CAN_TX   | can1_tx                        | pd1              |                           |
| CAN_RX   | can1_rx                        | pd0              |                           |
| IO_TX    | usart2_tx                      | pd5              |                           |
| IO_RX    | usart2_rx                      | pd6              |                           |
| IO_CK    | usart2_ck                      | pd7              |                           |
| USB_DP   |                                | pa12             |                           |
| USB_DM   |                                | pa11             |                           |
| SWDIO    |                                | pa13             |                           |
| SWCLK    |                                | pa14             |                           |
| OSC_IN   |                                | ph0              |                           |
| OSC_OUT  |                                | ph1              |                           |
| AIN0     | adc_inX                        |                  |                           |
| AIN1     | adc_inX                        |                  |                           |
| AIN2     | adc_inX                        |                  |                           |
| AIN3     | adc_inX                        |                  |                           |
| AIN_5V   | adc_inX                        |                  |                           |
| AIN_24V  | adc_inX                        |                  |                           |
| AIN_TEMP | adc_inX                        |                  |                           |
| OUT0     | gpio                           |                  |                           |
| OUT1     | gpio                           |                  |                           |
| OUT2     | gpio                           |                  |                           |
| OUT3     | gpio                           |                  | FAN                       |
| LED0     | gpio                           |                  |                           |
| LED1     | gpio                           |                  |                           |
| LED2     | gpio                           |                  |                           |
| LED3     | gpio                           |                  | CMD ready LED             |
| LED4     | gpio                           |                  | CMD error LED             |
| LED5     | gpio                           |                  | FB0 ready LED             |
| LED6     | gpio                           |                  | FB0 error LED             |
| LED7     | gpio                           |                  | FB1 ready LED             |
| LED8     | gpio                           |                  | FB1 error LED             |
