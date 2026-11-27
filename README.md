<img width="1290" height="912" alt="can-setup" src="https://github.com/user-attachments/assets/af126d07-5bac-4078-8786-97507f730fb9" />
# Two-Node CAN Bus Temperature Monitoring (STM32F103)

Two STM32F103C8T6 boards communicate over a CAN bus (500 kbps, standard 11-bit IDs).
Board B polls Board A with a request frame. Board A reads an LM35 temperature sensor
through the 12-bit ADC and answers with a data frame. Board B shows the result on a
16x2 I2C LCD and forwards the received command byte to a PC over UART.

Written in C with the STM32 HAL, built with STM32CubeIDE.

## System overview

```
PC terminal --UART1--> [ Board A ] <======= CAN bus =======> [ Board B ] --I2C--> 16x2 LCD
                       LM35 (ADC)       CAN_H / CAN_L                     \--UART1--> PC terminal
```

- **Board A (sensor node):** receives a byte from the PC on UART1, reads the LM35, and
  replies to every request frame (ID `0x103`) with a data frame (ID `0x466`).
- **Board B (display node):** sends a request frame periodically, receives the response in an
  RX FIFO1 interrupt, prints the byte and temperature on the LCD, and echoes the byte on UART1.

## CAN message format

| ID      | Direction | DLC | Payload |
|---------|-----------|-----|---------|
| `0x103` | B -> A    | 1   | `byte0` = 1 (request) |
| `0x466` | A -> B    | 3   | `byte0` = last byte received on Board A's UART1<br>`byte1..2` = temperature in 0.1 °C units, big-endian (e.g. `0x0113` = 275 = 27.5 °C) |

## CAN configuration

| Parameter | Value |
|-----------|-------|
| Peripheral | bxCAN (CAN1), normal mode |
| Bit timing | Prescaler 18, SJW 1 TQ, BS1 2 TQ, BS2 1 TQ (4 TQ per bit) |
| Bit rate | 36 MHz (APB1) / (18 x 4) = **500 kbps**, sample point 75 % |
| Acceptance filter (Board A) | bank 0, 32-bit ID/mask, exact match `0x103`, FIFO1 |
| Acceptance filter (Board B) | bank 13, 32-bit ID/mask, exact match `0x466`, FIFO1 |
| Reception | interrupt `CAN_IT_RX_FIFO1_MSG_PENDING` |
| Clock | HSE [8] MHz x PLL 9 = 72 MHz, APB1 = 36 MHz |

## Hardware

| Item | Details |
|------|---------|
| MCU | 2x STM32F103C8T6 |
| CAN transceiver | 2x [transceiver model] |
| Temperature sensor | LM35 on ADC1 channel 0 (PA0) |
| Display | 16x2 LCD with I2C backpack on I2C1 (100 kHz), address [0x27] |
| Bus termination | [120 ohm at both ends] |

Pins (default mapping, check the `.ioc` files): CAN RX/TX = PA11/PA12, UART1 TX/RX = PA9/PA10,
I2C1 SCL/SDA = PB6/PB7, status LED = PC13 (toggles on every frame handled).

## Repository structure

```
[BoardA/]   firmware of the sensor node (main.c, .ioc)
[BoardB/]   firmware of the display node (main.c, i2c-lcd.c/.h, .ioc)
```

## Build and run

1. Open each board's project in STM32CubeIDE and build it.
2. Flash Board A and Board B with an ST-Link.
3. Wire CAN_H to CAN_H and CAN_L to CAN_L between the two transceivers, with a common ground.
4. Connect a USB-UART adapter to Board A (UART1, 115200 8N1) and send any character.
5. Board B's LCD shows the received character (`RX: x (0x..)`) and the temperature (`Temp: 27.5 C`).


## Author

Ho Thang Phung


