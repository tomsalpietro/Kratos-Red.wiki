# Kratos Red Wiki

The goal of this project is to utilise the [AMG8833](https://www.sparkfun.com/products/14607) GRIDEYE sensor to non-intrusively detect a person's respiratory rate, using the [MAX30102](https://www.maximintegrated.com/en/products/interface/sensor-interface/MAX30102.html) heart rate detection sensor to detect the person's heart rate.


# Kratos-Red-1 Team Overview
## Ryan
Will be in charge of:
* MAX30102 Heart Rate Sensor
* nrf52840 Dongle Wireless Communication
* Web Dashboard
* Python Data Processing

Ryan will be first completing the i2c integration between the Particle Argon and the MAX30102, which will allow the heart beat to be derived when a finger is placed on the sensor.  Next, the nrf dongle wireless communication will be implemented, which will allow remote-to-PC communication, using GATT profiling from the Particle Argon. This data can be processed and uploaded to a [web dashboard](tago.io).  Ryan's main role in the previous practicals was working on the nrf58240 to receive remote data and process it using Python, therefore, he will be working on the processing and receiving of data from the Particle Argon.

## Tom
Will be in charge of 
* AMG8833 GRID-EYE Sensor
* Particle Argon Wireless Communication
* Python Data Processing
* AI/ML Processing

Tom will be first integrating the I2C interface between the Particle Argon and the AMG8833. This will allow for temperature detection and, ultimately, respiratory/heart rate when pointed at a person's upper body. Furthermore, the wireless interface (BLE) will be implemented which will allow remote-to-PC communication, using GATT profiles. This data will be processed in the base station. Tom's roles in the previous pracs consisted of: configuring the 'peripheral' role of GATT communication, sending data to a base station and processing data on the base station.

## Team Photo
The team consists of Ryan Ward (Left) and Tom Salpietro (Right)

![Team Photo](https://github.com/rwardd/Kratos-Red/blob/main/photos/teamphoto.jpg)


# Kratos-Red-2 Project Overview

Short Title: Kratos-Red

Long Title: Heart Rate, Blood Oxygen and Respiratory Rate detection using AMG8833 GRID-EYE and MAX30102

The project Overview including Scenario Description, KPIs, System Overview, Sensor Integration, Wireless Network Communication and Algorithm Schemes used are shown below.

Currently a WIP and will be updated and maintained throughout the project.

## Kratos-Red-2.1 Project Scenario Description
The CSSE4010 Kratos-Red project aims to detect a person's respiratory rate, heart rate and blood oxygen concentration using minimal intrusion, i.e. very little sensor contact.  This will be accomplished by using the AMG8833 GRID-EYE sensor array and the MAX30102 Heart Rate and Oximeter Pulse sensor. The respiratory rate will be attempted to be tracked while a person is moving, and the heart rate and blood oxygen will be attempted to be measured from all fingers on the persons hand (instead of just the one pointer finger). The project will use two microcontrollers to handle the data communication, utilising the Zephyr RTOS and the BLE architecture. BLE GATT will be used, with the Particle Argon acting as the server and the nrf dongle acting as the client.

## Kratos-Red-2.2 Key Performance Indicators
A list of KPIs are shown below:
### KPI 1

Can measure respiratory rate of person at 1m away
### KPI 2

Can measure heart rate of person with 90% accuracy
### KPI 3

Can measure blood oxygen levels of person with 90% accuracy
### KPI 4

Wireless Communication of sensor data between Remote and PC using BLE GATT

### KPI 5
Use Signal Processing, Sensing and Time Synchronisation techniques to process data

### KPI 6
6. Ensure hardware and software can be deployed in the field

### KPI 7

Display Heart Rate, Blood Oxygen and Respiratory Rate with respect to time on web dashboard
### KPI 8

Display Biometrics on an OLED screen
### KPI 9

Update/Refresh rate of minimum 4Hz

## Kratos-Red-2.3 System Overview
![Block Diagram](https://github.com/rwardd/Kratos-Red/blob/main/photos/blockdiagram1.jpg)

The system consists of two sensors: AMG8833 (Top Left) & MAX30102 (Bottom Left). The sensors transfer data to the Particle Argon via I2C. The data is stored in GATT buffers, which the NRF52840 Dongle reads from. The neccesary data is sent via serial to the PC which processes the data and uploads it to a dashboard. The image below is the general software flow for the embedded devices:
![Block Diagram](https://github.com/rwardd/Kratos-Red/blob/main/photos/softwareflow.jpg)

## Kratos-Red-2.4 Sensor Integration
The system utilises two sensors: AMG8833 & MAX30102. 
The AMG8833 is a high precisioninfrared array sensor. It interfaces via I2C and the data consists of 64, 16-bit integers which represent the temerature at each pixel in the 8x8 array. 
The MAX30102 is a High-Sensitivity Pulse Oximeter and Heart-Rate Sensor. It also interfaces via I2C and produces a variety of data such as: heart rate, oxygen saturation and temperature. The Argon reads 1 internal FIFO register on the MAX30102 which contains an 8 bit integer representing the data collected from the on board IR LED.
The sensors are integrated to form a biometric sensor hub. Since both sensors are interfaced via I2C, the SDA and SCL lines of each sensor is connected to the Particle Argon's SDA and SCL lines. The I2C addresses of the AMG8833 and MAX30102 are 0x69 and 0x57, respectively. This allows a "multi slave" interface on the device. 

## Kratos-Red-2.5 Wireless Network Communication
To create a hand-held device, the Particle Argon will communicate with the NRF52840 Dongle via Bluetooth Low Energy (BLE). The 8x8 grid will be stored using GATT characteristics on the Argon and the Dongle will read from the local GATT profile on the Argon. Reading from a GATT profile will maintain a high refresh rate (minimum 4 Hz) to allow for calculation of heart rate, respiratory rate and other vital biometric measurements.
The wireless message protocol diagram is shown below:


![Block Diagram](https://github.com/rwardd/Kratos-Red/blob/main/photos/wirelessprotocol.jpg)

## Kratos-Red-2.6 Algorithm Schemes Used
There will be multiple algorithms to measure both the heart rate and blood oxygen of the user. These include signal filtering algorithms, as well as an SPO2 algorithm to measure blood oxygen level.

The SPO2 Algorithm comes in the form: 

```SPO2 = aR^2 + bR + c```

Where a, b and c are constants provided by the datasheet, and R is calculated by:

```R = ((AC_red)/(DC_red))/((AC_ir)/(DC_ir))```


# Kratos-Red-3 Equipment
Equipment Used in Project:
1. Particle Argon
2. [MAX30102](https://www.aliexpress.com/item/4000084867130.html?spm=a2g0o.order_list.0.0.23eb1802KcGsAK) Heart Rate Sensor
3. [Panasonic AMG8833 GRID-EYE Sensor](https://www.sparkfun.com/products/14607?_ga=2.96708764.288585131.1652335703-1549753644.1547615195)
4. nrf52840 Dongle
5. Wires
6. J-Link Edu Programmer 
7. Zephyr RTOS

# Kratos-Red-5 Configurability and Deployment
The max30102 sensor is able to be configured to read temperature as well, by changing the source code to enable registers that measure temperature.  This was omitted in the project, as the GRID-EYE sensor automatically detects temperature. The GRID-EYE can also be configured to be used as a simple detection system at around 7m of range. 

The physical and software setup is quite simple. The physical setup involves fixing the GRID-EYE sensor to an elevated position, aimed at the head of the subject. The max30102 needs to be applied at a constant pressure, so an apparatus is used to do so.  In order to build in the field, the following command can be run for the argon (when in the working directory):

```west build -b particle_argon -- -DSHIELD=ssd1306_128x64```

and for the dongle:

```west build -p auto```










