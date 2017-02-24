# Mapping

##Contents: 
* [Version 3](#version-3) 
* [Version 4](#version-4) 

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
| port | pins | periph (remap) |
| --- | --- | --- |
| cmd_d12 | pb4, pa10, pa15 | spi1_miso, usart1_rx, tim2_ch1, (tim3_ch1, tim1_ch3, spi3_miso) |
| cmd_e12 | pb | |
| cmd_d36 | pb3, pa8 | spi1_sck, usart1_ck, tim2_ch2, (tim1_ch1, spi3_sck) |
| cmd_e36 | pb | |
| cmd_d54 | pb5, pa9 | spi1_mosi, usart1_tx, (tim3_ch2, tim1_ch2, spi3_mosi) |
| cmd_e54 | pb8/pb9 | tim10_ch1/tim11_ch1 |
| cmd_d78 | pb | |
| cmd_e78 | pb | |
| cmd_l1 | | |
| cmd_l2 | | |
| fb0_d12 | pc11, pc7, pd12 | spi3_miso, usart6_rx, tim4_ch1, (uart4_rx, usart3_rx, tim3_ch2, tim8_ch2) |
| fb0_e12 | pd | |
| fb0_ain12 | | |
| fb0_d36 | pc10, pc8, pd13 | spi3_sck, usart6_ck, tim4_ch2, (uart4_tx, usart3_tx, tim3_ch3, tim8_ch3) |
| fb0_e36 | pd | |
| fb0_ain36 | | |
| fb0_d54 | pc12, pc6, pd14 | spi3_mosi, usart6_tx, tim4_ch3 (uart5_tx, usart3_ck, tim3_ch1, tim8_ch1) |
| fb0_e54 | pd15 | tim4_ch4 |
| fb0_en78 | | |
| fb0_ain78 | | |
| fb0_l1 | pd | |
| fb0_l2 | pd | |
| fb1_d12 | pb14, pb11, pe9 | spi2_miso, usart3_rx, tim1_ch1, (tim1_ch2n, tim2_ch4) |
| fb1_e12 | pe | |
| fb1_ain12 | | |
| fb1_d36 | pb13, pb12, pe11 | spi2_sck, usart3_ck, tim1_ch2, (tim1_ch1n) |
| fb1_e36 | pe | |
| fb1_ain36 | | |
| fb1_d54 | pb15, pb10, pe13 | spi2_mosi, usart3_tx, tim1_ch3, (tim12_ch2, tim1_ch3n, tim8_ch3n, spi2_ck, tim2_ch3) |
| fb1_e54 | pe14 | tim1_ch4 |
| fb1_en78 | | |
| fb1_ain78 | | |
| fb1_l1 | pe | |
| fb1_l2 | pe | |
| io_cantx | pd1 | can1_tx |
| io_canrx | pd0 | can1_rx |
| io_spimosi | pb5, pa9 | spi1_mosi, usart1_tx, (tim3_ch2, tim1_ch2, spi3_mosi) |
| io_spimiso | pb4, pa10, pa15 | spi1_miso, usart1_rx, tim2_ch1, (tim3_ch1, tim1_ch3, spi3_miso) |
| io_spisck | pb3, pa8 | spi1_sck, sw_o usart1_ck, tim2_ch2, (tim1_ch1, spi3_sck) |
| io_swclk | pa14 | sw_clk |
| io_swdio | pa13 | sw_dio |
| io_rst | nrst | nrst |
| io_ain0 | | |
| io_ain1 | | |
| io_fan | | |
| io_brake | | |
| io_out0 | | |
| io_out1 | | |
| hv_tx | pa2 | uart2_tx |
| hv_rx | pa3 | uart2_rx |
| usb_dp | pa12 | usb_dp, can1_tx |
| usb_dm | pa11 | usb_dm, can1_rx |

##### F3
| port | pins | periph (remap) |
|---|---|---
| hv_tx | pb10 | usart3_tx |
| hv_rx | pb11 | usart3_rx |
| led | pa8 | (tim1_ch1) |
| usb_dp | pa12 | |
| usb_dm | pa11 | |
| io_tx | pa9 | usart1_tx, (tim1_ch2, tim2_ch3, i2c2_scl)|
| io_rx | pa10 | usart1_rx, (tim1_ch3, tim2_ch4, i2c2_sda)|
| swdio | pa13 ||
| swclk | pa14 ||
| nrst | nrst ||
| hv_en | pa15 | (tim2_ch1) |
| hv_fault | pb7 | (tim8_bkin) |
| hv_temp |||
| hv_u | pb6 | tim8_ch1 |
| hv_nu | pb3 | tim8_ch1n |
| hv_v | pb8 | tim8_ch2 |
| hv_nv | pb4 | tim8_ch2n |
| hv_w | pb9 | tim8_ch3 |
| hv_nw | pb5 | tim8_ch3n |
| mot_temp |||
| u |||
| v |||
| w |||
| iu |||
| iv |||
| iw |||
| 15v |||
| hv |||