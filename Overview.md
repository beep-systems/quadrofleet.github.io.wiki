The entire hardware and software complex **QuadroFleet** consists of three main components that work together:

- **FPV Drone Module**, installed directly on the drone and connected to the flight controller.
- **OpenVPN Server**, facilitating data transmission between the drone and the operator's computer.
- **Operator's Application**, receiving video streams and telemetry from the drone, and sending control commands back to the drone.

![System Diagram](https://quadrofleet.com/images/wiki/overview/1.png)

## FPV Drone Module

The module installed on the FPV drone comprises the following components:

- **Raspberry Pi Zero 2 W**
- **4G Modem E3372**
- **Camera compatible with Raspberry Pi**

**Raspberry Pi Zero 2 W** connects to the flight controller's I/O pins via a serial port. Data exchange with the flight controller is carried out using the **CRSF (Crossfire)** protocol.

**4G Modem E3372** is necessary for establishing an internet connection and transmitting data between the operator and the module.

The **Camera** connects to the Raspberry Pi and provides a video stream, which is converted to the **H.264** format using the **GStreamer** utility installed on the Raspberry Pi. The video stream is then transmitted to the operator's computer as UDP packets without additional synchronization. This approach minimizes latency but may affect the quality of the transmitted image.

![FPV Drone Module](https://quadrofleet.com/images/wiki/overview/2.png)

## OpenVPN Server

The **OpenVPN Server** is a service that allows the creation of a Virtual Private Network (VPN), enabling data exchange without the need for additional network configurations. In this case, the VPN connection allows the operator to quickly and easily connect directly to the drone.

The OpenVPN service offers a free subscription, allowing up to two devices to connect simultaneously. **QuadroFleet** requires exactly two devices: the module on the FPV drone and the operator's computer. The module is configured so that as soon as it gains internet access, it automatically establishes a VPN connection without the need for manual initiation.

![OpenVPN Connection](https://quadrofleet.com/images/wiki/overview/3.png)

## Operator's Application

The operator's computer application is a Java application that includes a miniature web server and utilizes the **SDL framework** for gamepad support. The main functions of the application include:

- **Data exchange with the drone via the UDP protocol**:
  - Receiving telemetry from the drone.
  - Sending control commands from the joystick.
- **Launching the GStreamer application** with predefined parameters to receive the video stream from the drone.
- **Opening a page on the local web server**, displaying an interactive map showing the current location of the drone and target indicators.

![Operator's Application](https://quadrofleet.com/images/wiki/overview/4.png)

More detailed information about the principles of operation and configuration methods for each component can be found in the respective sections of the documentation.

**It is recommended to start with [assembling the module](https://github.com/beep-systems/quadrofleet.github.io/wiki/Module-Assembly), as this is the most important stage of all.**