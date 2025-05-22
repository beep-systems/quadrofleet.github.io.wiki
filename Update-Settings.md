### OpenIPC settings

* Before sending the drone to the field, you need to set up the camera and Masina client app.
* Configure WireGuard server.
* Launch desktop-station or phone application

#### Masina client configuration

1. Open the web interface of the camera.
2. Go to the **Extension** >> ***Wireguard* menu and set the following settings:
   ```
   host=10.253.0.3
   LOCAL_TIMEOUT=300000
   FAILSAFE_TIMEOUT=10000
   STABILIZE_TIMEOUT=250
   ELRS_SWITCH_PIN=0
   CONTROL_PORT=2223
   CAM_INFO_PORT=2224
   ```
    * `10.253.0.3` is the IP address of the PC or smartphone inside VPN running the QuadroFleet application.
    * `LOCAL_TIMEOUT` is the time in milliseconds after which the drone will switch to ELRS mode if the connection is lost (optional).
    * `FAILSAFE_TIMEOUT` is the time in milliseconds after which the drone will switch to FAILSAFE mode if the connection is lost.
    * `STABILIZE_TIMEOUT` is the time in milliseconds after which the drone will switch to hover mode if the connection is lost.
    * `ELRS_SWITCH_PIN` is the GPIO pin to which the ELRS switch is connected.
    * `CONTROL_PORT` is the port number on which the QuadroFleet application will listen for incoming UDP packets.
    * `CAM_INFO_PORT` is the port number on which the QuadroFleet application will listen for incoming UDP packets with camera information.

#### Video stream settings

1. Open the web interface of the camera.
2. Go to the **Majestic** >> ***Settings* menu and set the following settings:
3. Video0 settings:
   ```
   Video codec: h265
   Video resolution: 960x720
   Video frame rate: 60
   Video bitrate: 256
   ```
4. Or (optional) you can use **Camera runtime settings**:
   ```
   FPS: 60
   Bitrate: 256 kbps
   Video resolution: 960x720 4:3
   ```