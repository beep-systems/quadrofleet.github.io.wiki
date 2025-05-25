# QuadroFleet: Advanced Drone Control System

**QuadroFleet** is a cutting-edge platform for **low-latency drone control** and **First-Person View (FPV) streaming** over 4G/5G networks. It leverages the **CRSF (Crossfire) protocol** for precise communication with flight controllers, ensuring reliable and responsive drone operation. The system supports **gamepad-based control** using XBOX, PlayStation, or other USB-compatible controllers, providing an intuitive user experience. QuadroFleet employs **WireGuard VPN** for secure remote connections, **UDP** for efficient data transmission, and **H.265** encoding for high-quality, low-latency video streaming from onboard cameras. Designed for **reliability, performance, and extended range**, QuadroFleet is ideal for long-distance drone operations, such as aerial inspections, search and rescue, or hobbyist FPV flying.

## Key Features
- **Low-Latency Video Streaming**: Real-time FPV with latency under 100 ms.
- **Extended Range**: Operates over cellular networks, surpassing traditional 2.4 GHz radio limits.
- **Robust Safety Mechanisms**: Automatic hover, landing, or Return-To-Home (RTH) on connection loss.
- **Live GPS Tracking**: Real-time drone positioning on an interactive OpenStreetMap interface.
- **On-Screen Display (OSD)**: Overlays critical telemetry (battery, GPS, speed, etc.) on the video feed.

## Getting Started

Follow this step-by-step guide to set up and launch your QuadroFleet system. Each section links to detailed instructions for a smooth setup process.

### Key Steps:
1. **Module Assembly**  
   Build the drone module using off-the-shelf components or contact the QuadroFleet team for assembly support.  
   See: [Module Assembly](https://github.com/beep-systems/quadrofleet.github.io/wiki/Module-Assembly)
   
2. **VPN Configuration** 
   Set up a **WireGuard VPN** server on a Virtual Private Server (VPS) or local PC to enable secure communication.  
   See: [Setting Up VPN](https://github.com/beep-systems/quadrofleet.github.io/wiki/Setting-Up-VPN)

3. **Firmware and Settings** 
   Flash the OpenIPC firmware and configure settings via the camera’s WebUI.  
   See: [Firmware](https://github.com/beep-systems/quadrofleet.github.io/wiki/Firmware) and [Update Settings](https://github.com/beep-systems/quadrofleet.github.io/wiki/Update-Settings)
   
4. **Control Application**
   Install the QuadroFleet control application on your PC or smartphone to manage the drone remotely.  
   See: [Operator's Application](https://github.com/beep-systems/quadrofleet.github.io/wiki/Operators-Application)

## Start Here

Begin with the [Overview](https://github.com/beep-systems/quadrofleet.github.io/wiki/Overview) section to understand the system architecture, components, and operational principles.

## Important: Drone Usage Regulations

QuadroFleet enables **long-distance drone control** over cellular networks, but compliance with local regulations is critical. Drone laws vary by region:
- In **Europe**, EASA regulations may restrict Beyond Visual Line of Sight (BVLOS) operations without permits.
- In the **United States**, FAA Part 107 rules require specific certifications for BVLOS or commercial use.
- Other regions may have unique restrictions on drone altitude, weight, or operational areas.

**Always check local regulations** before flying. Non-compliance may result in fines, confiscation, or legal action. Fly responsibly and ensure you have necessary permissions. For guidance, refer to:
- [EASA Drone Regulations](https://www.easa.europa.eu/en/domains/drones-air-mobility/drones-air-mobility-landscape/Understanding-European-Drone-Regulations-and-the-Aviation-Regulatory-System)
- [FAA Drone Rules](https://www.faa.gov/uas)

**Stay safe, fly legally, and enjoy QuadroFleet!**