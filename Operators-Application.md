This section provides an overview of the interface used in the applications for controlling the drone over the internet.

Before proceeding, make sure the application is properly installed and configured.
If setup has not been completed yet, refer to the following guide:
[Setting Up Control](https://github.com/beep-systems/quadrofleet.github.io/wiki/Setting-Up-Control)

### Desktop application
<div align="center"><img src="https://quadrofleet.com/images/gallery/gallery-image-5.jpg" alt="Desktop application"></div>

Upon launching the application, the main window opens and displays a live video stream from the drone.
The video format is **H.265**, with a resolution defined by the settings of the OpenIPC camera mounted on the drone.

An **OSD (On-Screen Display)** overlay presents all essential telemetry data.
The OSD is divided into **8 information blocks**:

#### 1. **Top-Left Block**

Displays:

* **Current date and time**
* **Flight controller status indicators**:

  * `Armed` — motors are active and the drone is ready to fly
  * `Angle` — stabilized flight mode. If disabled, the `Acro` (manual) mode is active
  * `AltHold` — altitude hold mode, which requires additional setup in the flight controller firmware

#### 2. **Top-Center Block**

Contains:

* **Flight controller status**
* **Compass** (if enabled)

When waypoints are added to the map, indicators appear beneath the compass.
As the compass rotates, waypoint indicators adjust accordingly to help the operator with orientation and navigation.

#### 3. **Top-Right Block**

Provides information on:

* **Battery status**:

  * `Bat: 82% 91mAh` — current battery percentage and consumed energy since power-on
  * `11.90V 1.30A` — real-time voltage and current
* **Camera temperature**: `Temp: 58°C`
* **Data link status**:

  * `Rx`, `Tx` — data transfer rates
  * `RSSI`, `SNR` — signal strength and signal-to-noise ratio

#### 4. **Middle-Left Block**

Lists all **waypoints** added to the map, sorted by distance.
There are two types of waypoints:

* **Home**
* **Point of Interest (POI)**

There is no limit to the number of waypoints that can be added.

#### 5. **Middle-Right Block**

Displays the drone's **altitude**.
The type of altitude data depends on the flight controller configuration:

* **Barometric altitude** above sea level
* **Relative altitude**: positive values during ascent, negative during descent

#### 6. **Bottom-Left Block**

Shows the drone’s orientation in degrees:

* `Pitch`, `Roll`, `Yaw` — obtained from the flight controller's IMU sensors

#### 7. **Bottom-Center Block**

Displays the drone’s **ground speed**, as measured by the GPS module.

#### 8. **Bottom-Right Block**

Includes:

* **Number of active GPS satellites**
* **Geolocation coordinates**: `Latitude`, `Longitude`

### Android application

#### Main view
<div align="center"><img src="https://quadrofleet.com/images/wiki/app/android-main.jpg" alt="Main view"></div>

#### Status view
<div align="center"><img src="https://quadrofleet.com/images/wiki/app/android-status.jpg" alt="Status view"></div>

#### Navigationview
<div align="center"><img src="https://quadrofleet.com/images/wiki/app/android-map.jpg" alt="Navigation view"></div>