# CANSAT-Team-Udupi-
Avionics code for Team UDUPI DTU's CanSat (CanSat India 2025): sensor integration, LoRa telemetry and SD card data logging for atmospheric data collection.

# CanSat Avionics – Team UDUPI DTU

Avionics code for Team UDUPI DTU's CanSat entry in CanSat India (Team No. 2024-ASI-CanSat-073, Delhi Technological University). The CanSat is a can-shaped satellite for atmospheric data collection and environmental analysis. This repo covers sensor reading, telemetry and parachute-release logic written for Arduino.

## Hardware

| Component | Purpose |
|---|---|
| BME680 | Temperature, pressure, humidity, altitude |
| MPU6050 | Acceleration and angular rate |
| GPS module | Position |
| MQ135 | Air quality |
| LoRa module | Wireless telemetry |
| Servo | Parachute release |

## Repository structure

| Folder | Contents |
|---|---|
| `newest_complete_code` | BME680 altitude monitoring with servo release on descent below a target altitude |
| `mpu_gps_bme_code` | Combined MPU6050, GPS and BME680 readings |
| `mpu_angle_Readings` | MPU6050 angle readings |
| `mq-135_sih_code` | MQ135 air-quality readings |
| `bme_gps_gui_code` | BME680 and GPS data for a ground-station display |
| `LoRaSender` | LoRa transmitter (on the CanSat) |
| `LoRaReceiver` | LoRa receiver (ground station) |

## Software requirements

- Arduino IDE
- Libraries (install from Library Manager): `Adafruit BME680`, `Adafruit Unified Sensor`, `Servo`, and the LoRa library used in `LoRaSender`/`LoRaReceiver`

## How to run

1. Open the `.ino` file inside the folder you want in the Arduino IDE.
2. Install the libraries above.
3. Select your board and port, then upload.
4. Open the Serial Monitor at 9600 baud.

## Known limitations

- The descent trigger in `newest_complete_code` compares consecutive readings, so it needs a fast descent rate to fire.
- Altitude is measured relative to sea level (1013.25 hPa), not relative to the launch site.

## Credits

Developed by Team UDUPI DTU under Prof. Rinku Sharma. Avionics subdivision: Adishree Sahoo (electrical components, data logging, camera integration) and teammates.
