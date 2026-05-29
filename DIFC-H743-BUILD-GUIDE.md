# DIFC H743 - ArduPilot Firmware Build Guide

## Overview

This guide provides complete instructions for building and deploying ArduPilot firmware for the DIFC H743 custom flight controller.

## Files Created

All necessary files for the DIFC H743 port have been created in:

```
libraries/AP_HAL_ChibiOS/hwdef/DIFC-H743/
├── hwdef.dat      # Main hardware definition for firmware
├── hwdef-bl.dat  # Bootloader hardware definition
├── defaults.parm # Default parameter values
└── README.md      # Detailed documentation
```

Additionally, the board type was added to:
- `Tools/AP_Bootloader/board_types.txt` (AP_HW_DIFC_H743 ID: 1215)

## Quick Build Instructions

### 1. Install ARM Toolchain

```bash
sudo apt-get update
sudo apt-get install gcc-arm-none-eabi binutils-arm-none-eabi
```

### 2. Configure ArduPilot

```bash
cd /path/to/ardupilot
./waf configure --board DIFC-H743
```

### 3. Build ArduCopter Firmware

```bash
./waf copter
```

### 4. Build Bootloader (Optional)

```bash
python3 Tools/scripts/build_bootloaders.py DIFC-H743
```

## Output Files

After building, firmware binaries are located in:

```
build/DIFC-H743/bin/
├── arducopter.apj       # MAVLink uploadable firmware
├── arducopter.bin      # Raw binary for direct flashing
├── arducopter.elf      # ELF with symbols for debugging
└── ../apj.tmp/         # Temporary build files
```

## Hardware Configuration Summary

### MCU and Memory
- **MCU**: STM32H743 (480MHz Cortex-M7)
- **Flash**: 2MB internal
- **Bootloader region**: 128KB (reserved at start)

### Peripherals
| Peripheral | Configuration |
|------------|---------------|
| IMU1 | SPI1 (ICM42688), CS=PC15 |
| IMU2 | SPI4 (ICM42688), CS=PE11 |
| Baro | I2C2 (SPL06), addr=0x76 |
| OSD | SPI2 (MAX7456), CS=PB12 |
| USB | OTG1 (PA11/PA12) |
| CAN | FDCAN1 (PD0/PD1) |

### UART Assignment
| Serial | Port | Default Protocol |
|--------|------|-----------------|
| 0 | USB OTG1 | MAVLink |
| 1 | USART1 | GPS |
| 2 | USART2 | MAVLink2 |
| 3 | USART3 | ESC Telemetry |
| 4 | UART4 | MSP DisplayPort |
| 5 | UART5 | RC Input |
| 6 | USART6 | MAVLink2 |
| 7 | UART7 | MAVLink2 |
| 8 | UART8 | MAVLink2 |

### Motor Outputs
- **M1-M4**: PB0, PB1, PA0, PA1 (TIM3/TIM5) - DShot BIDIR
- **M5-M8**: PD12-PD15 (TIM4) - DShot BIDIR
- **S1-S2**: PE5, PE6 (TIM15) - DShot BIDIR
- **S3-S4**: PA2, PA3 (TIM2) - PWM only
- **LED**: PA8 (TIM1) - for WS2812/Serial LED

## Flashing Instructions

### Method 1: MAVLink DFU (via USB)
1. Connect flight controller via USB
2. Boot into bootloader mode
3. Upload using MAVLink:
```bash
python3 Tools/uavement.py /dev/ttyACM0
```

### Method 2: Direct DFU
1. Enter DFU mode (boot jumper + reset)
2. Use dfu-util:
```bash
dfu-util -a 0 -s 0x08020000 -D build/DIFC-H743/bin/arducopter.bin
```

### Method 3: SWD/JTAG
```bash
openocd -f interface/stlink.cfg -f target/stm32h7.cfg \
    -c "program build/DIFC-H743/bin/arducopter.bin 0x08020000 verify reset exit"
```

## First Boot Configuration

On first boot, the firmware will initialize with these defaults:

- Frame type: X-Quad (Betaflight motor order compatible)
- Battery monitor: 4S-12S with calibrated scaling
- RC Input: SBUS protocol on SERIAL5
- OSD: MAX7456/AT7456E enabled
- CAN: DroneCAN enabled on CAN1

## Validation Checklist

- [ ] Console output via USB serial port
- [ ] Both IMUs detected
- [ ] Barometer reading stable
- [ ] RC input functioning
- [ ] OSD displayed on video output
- [ ] Motor outputs responsive
- [ ] MAVLink communication established
- [ ] Parameter storage working
- [ ] LED notification working

## Troubleshooting

### Build Failures
1. Ensure ARM toolchain installed correctly:
   ```bash
   arm-none-eabi-gcc --version
   ```

2. Clean and rebuild:
   ```bash
   ./waf clean
   ./waf configure --board DIFC-H743
   ./waf copter
   ```

### Runtime Issues
1. **IMU not found**: Check SPI1 (IMU1) and SPI4 (IMU2) pin connections
2. **RC input fails**: Verify UART5 (SERIAL5) protocol and inversion
3. **Motors not spinning**: Check DShot protocol on each timer group
4. **OSD blank**: Verify SPI2 connections to MAX7456

### Debug Access
Connect to SWD debugger for detailed debugging:
- PA13 = SWDIO
- PA14 = SWCLK
- 3.3V, GND

## Support and Resources

- ArduPilot Documentation: https://ardupilot.org/copter/
- ArduPilot Discord: https://ardupilot.org/discord
- ArduPilot Discourse: https://discuss.ardupilot.org/

## Board ID

- **Name**: DIFC-H743
- **AP_HW_DIFC_H743**: 1215
- **MCU**: STM32H743

---

Generated for ArduPilot firmware version on 2026-05-29
