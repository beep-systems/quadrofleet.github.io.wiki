This page provides solutions to common issues encountered during QuadroFleet setup and operation.

### 1. Camera Not Accessible via Web Interface
- **Issue**: Cannot connect to the OpenIPC camera’s IP address.
- **Solution**:
  - Ensure the camera is powered and connected to the network (Ethernet or 4G).
  - Check the DHCP server for the assigned IP address (`arp -a` or router admin panel).
  - Verify the camera’s firmware is correctly flashed (see [Firmware](https://github.com/beep-systems/quadrofleet.github.io/wiki/Firmware)).
  - Reset the camera to factory settings via the web interface or serial console.

### 2. No Video Stream
- **Issue**: The control application shows no video or high latency.
- **Solution**:
  - Confirm the camera’s video settings (H.265, 960x720, 256 kbps) in the **Majestic** menu.
  - Check VPN connectivity (`ping 10.253.0.2` from the operator device).
  - Ensure the 4G modem has a strong signal and sufficient data.
  - Reduce bitrate (e.g., to 128 kbps) if the network is unstable.

### 3. Connection Loss or Failsafe Activation
- **Issue**: Drone enters hover or RTH mode unexpectedly.
- **Solution**:
  - Verify VPN tunnel stability (`wg show` on the server).
  - Check `STABILIZE_TIMEOUT` and `FAILSAFE_TIMEOUT` in the camera’s WireGuard settings.
  - Ensure the SIM card has active data and 4G/5G coverage.
  - Test with a shorter `PersistentKeepalive` value (e.g., 10 seconds).

### 4. Gamepad Not Detected
- **Issue**: XBOX/PlayStation controller inputs are not recognized.
- **Solution**:
  - Confirm the controller is USB-connected and supported by the SDL framework.
  - On Linux, install SDL: `sudo apt install libsdl2-2.0-0`.
  - Restart the QuadroFleet application and test with another controller if needed.

### 5. GPS or Telemetry Issues
- **Issue**: No GPS data or incorrect telemetry on the OSD.
- **Solution**:
  - Verify the GPS module (e.g., GEP-M10Q) is connected to the flight controller’s UART.
  - Check CRSF protocol settings in the flight controller (e.g., Betaflight configurator).
  - Ensure the OpenIPC camera is receiving telemetry via UART (`ps | grep client`).

### 6. Firmware Flashing Errors
- **Issue**: TFTP or CH341A flashing fails.
- **Solution**:
  - Confirm file sizes match the `kernsize` and `rootsize` in the bootloader.
  - Check TFTP server accessibility (`tftp 192.168.178.66 -c get uImage.ssc30kq`).
  - For CH341A, ensure the correct device settings (GD25Q128x, SPI NOR) in NeoProgrammer.

### Contact Support
If issues persist, reach out to the QuadroFleet community:
- [GitHub Issues](https://github.com/beep-systems/quadrofleet.github.io/issues)