The entire hardware and software complex **QuadroFleet** consists of three main components that work together:

- **FPV Drone Module**, installed directly on the drone and connected to the flight controller.
- **VPN Server**, facilitating data transmission between the drone and the operator's computer.
- **Operator's Application**, receiving video streams and telemetry from the drone, and sending control commands back to the drone.

![System Diagram](https://quadrofleet.com/images/wiki/overview/1.png)

## FPV Drone Module

The module installed on the FPV drone comprises the following components:

- **IP camera with OpenIPC firmware (SSC30KQ, SSC338Q)**
- **4G Modem (EC25, EP06)**

**OpenIPC camera** connects to the flight controller's I/O pins via a serial port. Data exchange with the flight controller is carried out using the **CRSF (Crossfire)** protocol. It provides a video stream, which is converted to the **H.265** format and then transmitted to the operator's computer as UDP packets without additional synchronization. This approach minimizes latency but may affect the quality of the transmitted image.

**4G Modem** is necessary for establishing an internet connection and transmitting data between the operator and the module.

![FPV Drone Module](https://quadrofleet.com/images/wiki/overview/2.png)

## VPN Server

The **VPN Server** is a service that allows the creation of a Virtual Private Network (VPN), enabling data exchange without the need for additional network configurations. In this case, the VPN connection allows the operator to quickly and easily connect directly to the drone.

![OpenVPN Connection](https://quadrofleet.com/images/wiki/overview/3.png)

## Operator's Application

The operator's computer application is a Java application that includes a miniature web server and utilizes the **SDL framework** for gamepad support. The main functions of the application include:

- **Data exchange with the drone via the UDP protocol**:
  - Receiving telemetry from the drone.
  - Sending control commands from the joystick.
- **Opening a page on the local web server**, displaying an interactive map showing the current location of the drone and target indicators.

![Operator's Application](https://quadrofleet.com/images/wiki/overview/4.png)

More detailed information about the principles of operation and configuration methods for each component can be found in the respective sections of the documentation.

**It is recommended to start with [assembling the module](https://github.com/beep-systems/quadrofleet.github.io/wiki/Module-Assembly), as this is the most important stage of all.**