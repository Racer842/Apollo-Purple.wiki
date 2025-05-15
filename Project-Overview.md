# System Overview
## Deliverables

1. **Stationary Sensor Node Firmware**

   * Thingy:52 nodes with temperature, humidity, CO₂, barometric pressure and PIR sensors, plus HC-SR04 ultrasonic where applicable.
   * BLE GATT service exposing buffered readings.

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

## DIKW Pyramid`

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
![Screen Shot 2025-05-15 at 09 31 04 am](https://github.com/user-attachments/assets/39c8d262-4b0f-4f66-a812-e4c68f9961ca)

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


## Sensor Integration

### Thingy:52 Onboard Sensors

* **Temperature (HTS221)** – I²C sensor providing ambient temperature (–40 to +125 °C) with ±0.3 °C accuracy.
* **Humidity (HTS221)** – I²C sensor measuring relative humidity (0 – 100 % RH) with ±3 % RH accuracy.
* **Barometric Pressure (LPS22HB)** – I²C sensor for ambient pressure (260 – 1260 hPa) with ±0.1 hPa resolution.
* **Gas / eCO₂ & TVOC (CCS811)** – I²C air‑quality sensor outputting equivalent CO₂ (ppm) and total VOC (ppb).

### Ultrasonic Sensor

* **Principle:** measures the time-of-flight of an ultrasonic pulse to determine distance to the water surface.
* **Interface:**  integrated by connecting  Trigger and Echo pins to GPIO pins on the Disco L475 IOT01 board; pulse width timer capture calculates range and then this information will be forwarded to the base node.
* **Calibration:** converted into reservoir %‑full using known container depth; ±5 % accuracy targeted.

