# AIRDRONEF405-10.0.0-rc2

Second release candidate of INAV for the Airmod AirDrone F405 flight controller (STM32F405), INAV target `AIRDRONEF405`.

**Status**: given on the release page of each tag (test builds `AIRDRONEF405-10.0.0-rc2-testN`, then the release candidate). The release candidate is the validated test build, same commit and same files.

## Base

- INAV `maintenance-10.x` at `c032abc83` (10.0.0-rc2 + 239 commits), version string **10.0.0**: code before the INAV 10.0.0 release.
- Source: branch `airmod-f405` of `software/drone/inav`, tag of this build.
- Configurator: **INAV Configurator 10.0.0-rc1** (a 9.x Configurator refuses an INAV 10 firmware).

## Changes since the previous release (AIRDRONEF405-10.0.0-rc1)

- The board is built with either an ST IMU (LSM6DSK320X) or a TDK IMU (ICM-42688-P), on the same SPI1 chip select. This firmware detects the IMU at boot and runs on both: CLI `status` shows `GYRO=LSM6DXX` (ST) or `GYRO=ICM42605` (TDK, INAV driver of the ICM-42605, ICM-42688-P and ICM-42686-P). Same orientation, CW180, for both.
- No setting added, removed or changed: the configuration of rc1 is kept as is.

## Board support

- IMU LSM6DSK320X or ICM-42688-P on SPI1, alignment CW180.
- Barometer DPS310/DPS368 on I2C1; external magnetometer, rangefinder and pitot on I2C1.
- OSD MAX7456 on SPI2; blackbox on the microSD card (SPI3), logging on by default.
- UART1 to UART6 (UART2: SBUS receiver by default; UART4: Bluetooth, MSP 115200; UART5 RX: ESC telemetry; UART6: GPS), soft serial 1 on PA2.
- 10 outputs, DShot on S1 to S8; WS2812 LED strip on PA8.
- Battery voltage, current and RSSI on ADC; beeper; PINIO1 on PB11, switched with ARM.

## Update from rc1

- INAV Configurator, Firmware Flasher, "Load Firmware [Local]", `inav_10.0.0_AIRDRONEF405.hex`, **"Full chip erase" unticked**: the configuration is kept (the firmware file does not cover the configuration sector, `0x080E0000`). Save a CLI `diff all` before, and compare after.
- Check the file first: `sha256sum -c SHA256SUMS` (Linux) or `certutil -hashfile inav_10.0.0_AIRDRONEF405.hex SHA256` (Windows), same value as in `SHA256SUMS`.

## Known issues at publication

- Not flown yet.
- S9 and S10 (TIM12) have no DMA: no DShot on these two outputs, PWM or servos only.
- Soft serial 1 shares PA2 with UART2 TX: it can't be used when UART2 transmits (telemetry receivers such as CRSF, FPort, SBUS2).
