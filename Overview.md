## Features

* **Low Latency Video:** Real-time video feed with latency <100 ms.
* **Connection Loss Handling:** Automatic hover, land, or Return-To-Home (RTH) when a link is lost.
* **Live GPS Tracking:** Displays real-time drone location using OpenStreetMap.
* **Extended Range:** Significantly longer range compared to traditional 2.4 GHz radio systems by using cellular networks.
* **On-Screen Display (OSD):** Telemetry such as battery voltage, compass heading, GPS coordinates, speed, and altitude is overlaid on the video.

## System Architecture

1. **Video & Telemetry Uplink**
   An OpenIPC-based camera streams video and handles control communication over a secure WireGuard VPN using UDP sockets.
   It transmits and receives Crossfire (CRSF) telemetry data via UART to/from the flight controller.

2. **Ground Station — *QuadroFleet* (Operator Side)**

    * Establishes a secure VPN tunnel to the drone using WireGuard.
    * Reads joystick input (throttle, pitch, roll, yaw, etc.) from a connected gamepad or RC transmitter.
    * Encodes input into CRSF channel frames and sends them to the drone via UDP.
    * Receives and decodes telemetry data from the drone.
    * Overlays telemetry on the live video stream and updates the drone's position on an interactive map.

3. **Drone**

    * Connects to the ground station over WireGuard VPN.
    * Receives CRSF control frames via UDP and forwards them to the flight controller via UART.
    * Collects telemetry from the flight controller and sends it back to the ground station over UDP.
    * Streams the video feed in H.265 format to the ground station using UDP.

4. **Safety & Resilience**

    * If the connection is lost for more than 250 ms (configurable), the drone switches to hover mode.
    * If communication is not restored within 5 seconds (configurable), the drone performs an automatic landing or Return-To-Home (RTH), based on
      flight controller settings.

<div align="center"><img src="https://quadrofleet.com/images/wiki/overview/pic1.png" alt="System Diagram"></div>

## FPV Drone Module

The module installed on the FPV drone comprises the following components:

- **IP camera with OpenIPC firmware (i.e. SSC30KQ, SSC338Q)**
- **4G Modem (i.e. EC25, EP06)**

**OpenIPC camera** connects to the flight controller's I/O pins via a serial port. Data exchange with the flight controller is carried out using the **CRSF (Crossfire)** protocol. It provides a video stream, which is converted to the **H.265** format and then transmitted to the operator's computer as UDP packets without additional synchronization. This approach minimizes latency but may affect the quality of the transmitted image.

**4G Modem** is necessary for establishing an internet connection and transmitting data between the operator and the module.

<div align="center"><img src="https://quadrofleet.com/images/wiki/overview/pic2.png" alt="FPV Drone Module"></div>

## VPN Server

The **VPN Server** is a service that allows the creation of a Virtual Private Network (VPN), enabling data exchange without the need for additional network configurations. In this case, the VPN connection allows the operator to quickly and easily connect directly to the drone.

<div align="center"><img src="https://quadrofleet.com/images/wiki/overview/pic3.png" alt="VPN connection"></div>

## Operator's Application

The operator's computer application is a Java application that includes a miniature web server and utilizes the **SDL framework** for gamepad support. The main functions of the application include:

- **Data exchange with the drone via the UDP protocol**:
  - Receiving telemetry from the drone.
  - Sending control commands from the joystick.
- **Opening a page on the local web server**, displaying an interactive map showing the current location of the drone and target indicators.

<div align="center"><img src="https://quadrofleet.com/images/wiki/overview/pic4.png" alt="Operator's Application"></div>

More detailed information about the principles of operation and configuration methods for each component can be found in the respective sections of the documentation.

**It is recommended to start with [assembling the module](https://github.com/beep-systems/quadrofleet.github.io/wiki/Module-Assembly), as this is the most important stage of all.**