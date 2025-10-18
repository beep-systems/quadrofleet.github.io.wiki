This guide details the components and steps to assemble the QuadroFleet drone module. The system is designed for compatibility with off-the-shelf FPV drone parts, keeping costs low while ensuring performance.

### Bill of Materials (BOM)


| Category               | Component                                    | Approx. Cost (€) | Link |
|------------------------|----------------------------------------------|------------------|------|
| **Drone Frame & Core** | Mark4 7-inch frame                           | 16               | [AliExpress](https://aliexpress.com/item/1005007050005578.html) |
|                        | iFlight XING E Pro 2207 1800KV 6S (4x)       | 50               | [AliExpress](https://aliexpress.com/item/1005006356256645.html) |
|                        | SpeedyBee F405 V4 FC + 55A ESC Stack         | 80               | [AliExpress](https://aliexpress.com/item/1005006809684035.html) |
|                        | Gemfan Hurrikan MCK v2 (2 pairs)             | 3                | [AliExpress](https://aliexpress.com/item/1005006741863428.html) |
|                        | GEP-M10Q GPS (optional, recommended)         | 25               | [AliExpress](https://aliexpress.com/item/1005004752373178.html) |
| **Video System**       | SSC30KQ Camera + 1.7mm Lens (OpenIPC)        | 27               | [AliExpress](https://de.aliexpress.com/item/1005006835439125.html) |
|                        | Quectel EC25 4G Modem                        | 40               | [AliExpress](https://de.aliexpress.com/item/1005002330780040.html) |
|                        | 4G FPC-Antenna Signal Booster                | 2                | [AliExpress](https://de.aliexpress.com/item/1005003598304846.html) |
| **Power System**       | DC-DC 12V-5V 3A Buck Converter              | 2                | [AliExpress](https://de.aliexpress.com/item/1005002163078645.html) |
|                        | 3S/6S LiPo Battery Pack (3000–6000mAh)       | 20–90            | Varies |
| **Miscellaneous**      | Wires, XT60/XT30 Connectors, Mounting Hardware | ~10            | Local/Varies |
| **Control**            | XBOX/PlayStation/FPV RC Controller (USB)     | Varies           | Local/Varies |
| **Connectivity**       | SIM Card with Mobile Data (4G/5G)            | Varies           | Local Provider |

**Total Estimated Cost**: €275–345 (excluding controller and SIM card)

### Assembly Steps

1. **Frame and Core Setup**:
   - Assemble the **Mark4 7-inch frame** per the manufacturer’s instructions.
   - Install the **iFlight XING E Pro 2207 motors** (4x) and secure them to the frame.
   - Mount the **SpeedyBee F405 V4 FC + ESC stack** centrally, ensuring access to UART ports.
   - Attach **Gemfan Hurrikan MCK v2 propellers** (check rotation direction: CW/CCW).
   - (Optional) Install the **GEP-M10Q GPS** module for enhanced tracking.
   - (Optional) Print cases for SSC30KQ and GPS module. STL files are available [here](http://quadrofleet.com/downloads/3dprint_stl.zip).

2. **Video and Connectivity**:
   - Mount the **SSC30KQ camera** with a 1.7mm lens, ensuring a clear forward view.
   - Connect the camera to the flight controller’s UART port (e.g., UART2) for CRSF telemetry.
   - Install the **Quectel EC25 4G modem** and connect the **4G FPC antenna** for optimal signal.
   - Secure the **DC-DC buck converter** to step down battery voltage to 5V for the camera and modem.

3. **Power System**:
   - Connect the **3S/6S battery** to the ESC via an **XT60 connector**.
   - Wire the buck converter to power the camera and modem (5V, 3A output).
   - Ensure all connections are insulated to prevent shorts.

4. **Wiring**:
   - Use the diagram below for connections:
     - **Camera ↔ Flight Controller**: UART (TX/RX) for CRSF protocol.
     - **Modem ↔ Camera**: USB for data.
     - **Buck Converter**: Battery → 12V input, 5V output to camera/modem.
   - Secure wires with zip ties to minimize vibration damage.

<div align="center"><img src="https://quadrofleet.com/images/wiki/module/pic1.png" alt="Wiring"></div>

5. **Testing**:
   - Power on the drone and verify the flight controller boots correctly.
   - Check camera connectivity (or [flash](https://github.com/beep-systems/quadrofleet.github.io/wiki/Firmware) it first) via the OpenIPC web interface (default IP via DHCP).
   - Test modem connectivity by inserting a **SIM card** and confirming 4G/5G signal.

### Notes
- Ensure all components are securely mounted to withstand vibrations.
- Use high-quality soldering for reliable connections.
- Verify battery capacity matches your flight duration needs.
- For detailed wiring, refer to the [SpeedyBee F405 manual](https://www.speedybee.com/speedybee-f405-v4-bls-60a-30x30-fc-esc-stack/#Manual) and [OpenIPC documentation](https://openipc.org).