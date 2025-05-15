# System Overview
The Data-Muling Greenhouse Monitoring & Automated Irrigation system leverages battery-powered Thingy:52 and ultrasonic sensor nodes to record temperature, humidity, CO₂, pressure, and thermal-IR data; a mobile Thingy:52 mule collects buffered readings over BLE and delivers them to a ESP32 base station, which fuses measurements with a Kalman filter, anchors data in a blockchain for auditability, and publishes everything via MQTT over wifi; an M5Stack Core2 touchscreen then renders live charts, an interpolated heat map and irrigation status for real-time control and visualization. Disco L475 IoT01A Board triggers a servo-driven irrigation valve and a pan and tilt servo and has an ultra sonic sensor attched which reads the water levels and sends this information to the base station.


## Deliverables

1. **Stationary Sensor Node Firmware**

   * Thingy:52 nodes with temperature, humidity, CO₂, barometric pressure and PIR sensors, plus HC-SR04 ultrasonic where applicable.
   * BLE service exposing buffered readings.

2. **Mobile Mule Firmware**

   * Thingy:52 code for accelerometer-triggered stops, AMG8833 thermal captures, BLE polling of stationary nodes, local buffering.

3. **Actuator Station Application**
    * Disco L475 IoT01A firmware implementing:
      * servo pump driver & servo-pan and tilt control
      * ultra-sonic node reading
      * BLE service for data access

4. **Base-Station Application**

   * ESP32 firmware implementing:

     * BLE reception of mule data
     * Data fusion (Kalman filter)
     * Blockchain anchoring of each fused reading
     * MQTT bridging to central broker


5. **Visualization Software**

   * Web-based dashboard and/or M5Stack Core2 UI showing:

     * Live environmental streams
     * Interpolated thermal heat-map
     * Real-time irrigation status
     * Blockchain audit links


## Key Performance Indicators

* **Sensor Accuracy**

  * Temperature ± 0.5 °C, humidity ± 3 % RH, CO₂ ± 50 ppm, pressure ± 1 hPa, water-level ± 5 %; verified against lab references.

* **BLE Polling Reliability**

  * ≥ 95 % successful node-polls over 100 mule visits, with no more than 2 retries per cycle.

* **End-to-End Latency**

  * ≤ 2 s from stationary measurement to actuation command (BLE → fusion → servo).

* **Irrigation Decision Accuracy**

  * ≥ 85 % agreement with ground-truth labels on held-out test data.

* **Actuator Responsiveness & Precision**

  * Servo valve opens/closes within 500 ms of command; water volume delivered within ± 10 % of target per cycle.

* **Heat-Map Update Rate & Resolution**

  * Thermal-map refresh ≥ 1 Hz; spatial interpolation error ≤ 5 cm vs. ground-truth temperature grid.

* **MQTT & Blockchain Throughput**

  * MQTT publish-deliver < 100 ms to dashboard; blockchain anchor (transaction hash) appended in < 500 ms per record.

## DIKW Pyramid

### Data

* Raw sensor readings:

  * Temperature (°C)
  * Relative humidity (% RH)
  * eCO₂ (ppm)
  * Barometric pressure (hPa)
  * Water-level (% full)
  * Flow-rate pulses (Hz → L/min)
  * Thermal-IR pixel values (8×8 grid)
  * Accelerometer values (g)

### Information

* Processed and contextualized data:

  * Time-stamped, location-tagged sensor logs
  * Fused environment state via Kalman filter
  * Interpolated thermal heat-map tiles
  * Filtered flow-rate and water-level time-series
  * Detected occupancy and motion events

### Knowledge

* Interpreted insights and predictions:

  * Anomaly detection alarms (leak, sensor fault, contamination)
  * Predictive maintenance alerts based on flow trends
  * CO₂ trend forecasts and ventilation suggestions

### Wisdom

* Strategic decisions and long-term guidance:

  * Optimal watering schedule balancing plant health and resource use
  * Automated actuation rules to minimize waste and prevent overwatering
  * Adaptive system tuning for seasonal changes and crop cycles
  * Ethical and sustainable greenhouse management practices


## Hardware Layout
Flowchart showing the connections between physical components with he medium they communicate with.
<img width="851" alt="Screenshot 2025-05-15 at 2 48 33 pm" src="https://github.com/user-attachments/assets/13f50908-531c-4d58-b5e9-8182ae0d349c" />

## Software flow chart
Flowcharts detailing the software layout for all types of nodes.

### Base node:
![Screen Shot 2025-05-14 at 23 10 53 pm](https://github.com/user-attachments/assets/76397f06-6957-4184-99c4-ecf7cdf5104c)

### Stationary sensors:
![Screen Shot 2025-05-14 at 23 09 27 pm](https://github.com/user-attachments/assets/939bb8e7-ab9f-416b-ae28-f20c2e448419)

### Mobile node:
![Screen Shot 2025-05-15 at 00 37 28 am](https://github.com/user-attachments/assets/c440394d-6536-4a45-95a5-108b988fdecd)

### Ultrasonics/pump node:
![Screen Shot 2025-05-14 at 23 09 46 pm](https://github.com/user-attachments/assets/700faebd-0e86-4593-99f1-e192e62e7b7c)

## Wireless Network Communication
<img width="419" alt="Screenshot 2025-05-15 at 2 24 33 pm" src="https://github.com/user-attachments/assets/6db8aaf0-8e91-4844-8fc5-b5bf6f116b08" />

## Sensor Integration

### 1. Sensors Used
- **Thingy:52 Onboard (I²C)**  
  - **Temperature (HTS221)**  
  - **Humidity (HTS221)**  
  - **Barometric Pressure (LPS22HB)**  
  - **Gas / eCO₂ (CCS811)**
- **Ultrasonic Water-Level (HC-SR04)**
  - Trigger / Echo pins on GPIO

### 2. Data Required
- **Ambient Conditions**  
  - Temperature (°C)  
  - Relative Humidity (% RH)  
  - Barometric Pressure (hPa)  
  - eCO₂ (ppm) and TVOC (ppb)
- **Reservoir Status**  
  - Water-level as a percentage full
- **Thermal data**    
  - Thermal-IR grid (AMG8833 over I²C)

### 3. Integration Approach
1. **Thingy:52 I²C Bus**  
   - All four onboard sensors share the same I²C lines (SCL / SDA).  
   - Firmware initializes each driver (HTS221, LPS22HB, CCS811) at startup, then samples them on a fixed timer.  
   - Readings are buffered in RAM until the mobile mule or base polls the node over BLE.

2. **Ultrasonic HC-SR04 on Disco L475 IoT01**  
   - **Wiring:**  
     - Trigger  
     - Echo 
   - **Operation:**  
     - MCU drives Trigger high for 10 µs, then measures pulse width on Echo.  
     - Convert pulse width to distance, then map to “% full” given known tank depth.  
   - **Forwarding:**  
     - Water-level data is packaged sent to the base station via BLE or MQTT.

3. **Data Flow**  
   - **Sampling**: timer interrupt → read I²C sensors + ultrasonic → store in local buffer  
   - **Low-Power**: nodes sleep between measurements; wake for timer or BLE poll  
   - **Delivery**: on BLE GATT connection, buffered data is sent to the mobile node or base; buffer then cleared  
   - **Base Processing**: fused and anchored in blockchain, then published via MQTT to the dashboard 

## Algorithms

### Kalman Filter Data Fusion

We implement a Kalman filter on the base station to fuse temperature, humidity, and CO₂ measurements from multiple sensor nodes into a single, de-noised environmental state estimate.

## Project Management
![image](https://github.com/user-attachments/assets/7691a51f-1dc2-4c80-88b2-a2e61fc64fc1)


## Equipment

| Device                      | Quantity |
|-----------------------------|----------|
| Thingy:52                   | 5        |
| ESP32 Development Board     | 1        |
| Disco L475 IoT01A           | 1        |
| M5Stack Core2               | 1        |
| Panasonic AMG8833 Grid-EYE  | 1        |
| HC-SR04 Ultrasonic Sensor   | 1        |

