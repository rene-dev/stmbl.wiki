#### PCB Version 3.3
| connector | signal      | pin  | function block | note  |
|:----------|:------------|:-----|:---------------|:------|
| CMD:1/2   | CMD:A       | PA9  | TIM1:CH2       | enc   |
| CMD:3/6   | CMD:B       | PA8  | TIM1:CH1       | enc   |
| CMD:3/4   | CMD:Z       | PD2  | IO             | enc   |
| CMD:3/4   | CMD:RX      | PD2  | UART5:RX       | RS485 |
| CMD:3/4   | CMD:TX      | PC12 | UART5:TX       | RS485 |
|           | CMD:TX_EN   | PB13 | IO             | RS485 |
| FB:1/2    | FB:A        | PC6  | TIM3:CH1       | enc   |
| FB:3/6    | FB:B        | PC7  | TIM3:CH2       | enc   |
| FB:3/4    | FB:Z        | PB11 | IO             | enc   |
| FB:3/4    | FB:RX       | PB11 | UART3:RX       | RS485 |
| FB:3/4    | FB:TX       | PV10 | UART3:TX       | RS485 |
|           | FB:TX_EN    | PB12 | IO             | RS485 |
| FB:1/2    | FB:SIN      | PC4  | ADC1:CH4       |       |
| FB:3/6    | FB:COS      | PC5  | ADC2:CH5       |       |
| FB:4/5    | FB:REF      | PA5  | TIM2:CH1       |       |
|           | HV:RX       | PA3  | USART2:RX      |       |
|           | HV:TX       | PA2  | USART2:TX      |       |
| FAN:1     | FAN:EN      | PC8  | IO             |       |
| FAN:1     | FAN:EN      | PC8  | TIM3:CH3       |       |
| FAN:1     | FAN:EN      | PC8  | TIM8:CH3       |       |
| BRAKE:1   | BRAKE:EN    | PC9  | IO             |       |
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
