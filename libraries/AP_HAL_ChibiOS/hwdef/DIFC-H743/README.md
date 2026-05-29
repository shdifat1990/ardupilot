# DIFC H743 Flight Controller - ArduPilot Support

This document describes the complete ArduPilot firmware support implementation for the DIFC H743 custom flight controller.

## Hardware Specifications

| Component | Specification |
|-----------|---------------|
| MCU | STM32H743 (Cortex-M7, 480MHz) |
| Flash | 2MB internal |
| IMU | Dual ICM42688 (SPI) |
| Barometer | SPL06 (I2C) |
| OSD | MAX7456/AT7456E (SPI) |
| USB | USB OTG |
| CAN | FDCAN |
| UARTs | 8 ports (USB + 7 physical) |
| Motor Outputs | 8 (M1-M8) + 4 servo (S1-S4) |
| PWM/DShot | Bidirectional DShot on M1-M8, S1 |

## File Structure

```
libraries/AP_HAL_ChibiOS/hwdef/DIFC-H743/
├── hwdef.dat        # Main hardware definition
├── hwdef-bl.dat    # Bootloader hardware definition
└── defaults.parm   # Default parameters
```

## UART Configuration

| Serial | Port | Function | Protocol |
|--------|------|----------|----------|
| SERIAL0 | USB OTG1 | Console/MAVLink | CDC |
| SERIAL1 | USART1 | GPS | NMEA |
| SERIAL2 | USART2 | Telemetry | MAVLink2 |
| SERIAL3 | USART3 | ESC Telemetry | passthrough |
| SERIAL4 | UART4 | DisplayPort | MSP |
| SERIAL5 | UART5 | RC Input | SBUS/CRSF/ELRS/FPort |
| SERIAL6 | USART6 | User UART | MAVLink2 |
| SERIAL7 | UART7 | User UART | MAVLink2 |
| SERIAL8 | UART8 | User UART | MAVLink2 |

## RC Input Configuration

The RC input on UART5 (SERIAL5) supports multiple protocols:
- SBUS (inverted)
- CRSF (ELRS/FLRSky)
- FPort (bi-directional)
- SRXL2

Default configuration:
- SERIAL5_PROTOCOL = 23 (RCIN)
- SERIAL5_OPTIONS = 4 (SBUS inversion)

## Motor Output Groups

| Group | Pins | Timer | DShot |
|-------|------|-------|-------|
| M1-M4 | PB0, PB1, PA0, PA1 | TIM3, TIM5 | Bidirectional |
| M5-M8 | PD12-PD15 | TIM4 | Bidirectional |
| S1-S2 | PE5, PE6 | TIM15 | Bidirectional |
| S3-S4 | PA2, PA3 | TIM2 | PWM only |
| LED | PA8 | TIM1 | NODMA |

Note: Channels in the same timer group must use the same protocol/rate.

## IMU Configuration

- **IMU1**: SPI1, Chip Select on PC15
- **IMU2**: SPI4, Chip Select on PE11
- Both use ICM42688 Invensensev3 driver
- Fast sampling enabled (3x)
- Rotation: ROTATION_ROLL_180 for both

## OSD Configuration

- Chip: MAX7456/AT7456E on SPI2
- Chip Select: PB12
- DisplayPort enabled by default
- Font files included in ROMFS

## GPIO Functions

| GPIO | Function | Description |
|------|----------|-------------|
| 70 | CAN silent | PD3 - CAN transceiver control |
| 81 | Camera switch | PD10 - LOW=CAM2, HIGH=CAM1 |
| 82 | VTX power | PD11 - LOW=OFF, HIGH=ON |

## Battery Monitoring

Default configuration (4S-12S LiPo):
- BATT_VOLT_PIN = 10 (PC0)
- BATT_CURR_PIN = 11 (PC1)
- BATT_VOLT_SCALE = 16.0
- BATT_CURR_SCALE = 83.3
- BATT_MONITOR = 4

## Building the Firmware

### Prerequisites

Install the ARM toolchain:
```bash
sudo apt-get install gcc-arm-none-eabi binutils-arm-none-eabi
```

### Build Steps

1. **Configure the build:**
   ```bash
   ./waf configure --board DIFC-H743
   ```

2. **Build ArduCopter:**
   ```bash
   ./waf copter
   ```

3. **Build bootloader (optional):**
   ```bash
   python3 Tools/scripts/build_bootloaders.py DIFC-H743
   ```

### Output Files

After successful build:
- `build/DIFC-H743/bin/arducopter.apj` - Main firmware
- `build/DIFC-H743/bin/arducopter.bin` - Raw binary
- `Tools/bootloaders/DIFC-H743_bl.bin` - Bootloader binary

## Board ID

- **AP_HW_DIFC_H743**: 1215

## Flashing

### USB DFU Mode

1. Set boot jumper to DFU mode
2. Connect USB
3. Use dfu-util or ArduPilot DFU tools

### Via Bootloader

1. Connect USB
2. Boot into bootloader
3. Upload .apj file via MAVLink or USB

### Via SWD

Use ST-Link or J-Link programmer with OpenOCD:
```bash
openocd -f interface/stlink.cfg -f target/stm32h7.cfg \
    -c "program build/DIFC-H743/bin/arducopter.bin 0x08020000 verify"
```

## Debugging

### Common Issues

1. **IMU not detected**: Check SPI connections and chip select pins
2. **RC input not working**: Verify SERIAL5 protocol and inversion settings
3. **DShot not working**: Ensure channels in same timer group use same protocol

### Debug Interface

SWD pins:
- PA13 (SWDIO)
- PA14 (SWCLK)

### Configuration Validation

Verify basic operation in MAVLink:
```
param show SERIAL*
param show INS*
param show BATT_*
```

## Testing Procedure

1. **Basic boot test**: Verify console output and sensor detection
2. **IMU validation**: Check IMU1 and IMU2 are detected with correct orientation
3. **RC input test**: Verify RC commands are received
4. **Motor output test**: Test DShot output on motor outputs
5. **OSD test**: Verify OSD characters display correctly
6. **GCS communication**: Test MAVLink over serial and USB

## Known Limitations

1. No onboard compass - requires external I2C compass
2. No SD card slot - uses internal flash for logging
3. No external SPI flash - limited storage for logging

## Customization

The `defaults.parm` file can be modified to change default settings. The following parameters are commonly customized:

- Frame type (HAL_FRAME_TYPE_DEFAULT)
- Motor output order
- Serial protocol defaults
- Battery monitor scaling
- RC protocol settings

## Support

For issues related to this port:
1. Check hardware connections
2. Verify fwdef.dat syntax (using chibios_hwdef.py -D /tmp/test)
3. Consult ArduPilot documentation
