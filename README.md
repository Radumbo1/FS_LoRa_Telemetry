# Formula Student Wireless Telemetry Sub-system

This is the sub-system that handles data transmission from an electric vehicle to a **Road-Side Unit**, covering a distance of **~400m**, using **LoRa with FH-SS** as a transmission medium and **Docker-hosted InfluxDB and Grafana** for the software stack custom-made for the ART TU E17 electric vehicle ECU, having a refresh time of **1 second**.

It was developed during my 2nd year volunteering at **ART TU Cluj-Napoca Formula Student Team** and also served as my bachelor thesis subject. (2024 - 2025)

If you want to skip the boring details and just see the system, **click [here.](#screenshots)**

## Table of Contents
- [Installation](#installation)
- [Usage](#usage)
- [Features](#features)
- [Screenshots](#screenshots)

# Installation

**Hardware Side**

For the hardware side of the project, I used:

- Arduino MKR WAN 1310
- MicroUSB cable
- 868 ISM-Band LoRa compatible U.FL Antenna

**Software Side**

For the software side of the project, I used:

- Latest version of **Docker**
- Latest version of **Python**

**Python Libraries**

- serial
- os
- influxdb_client
- dotenv
- tkinter

**Docker Images**

To download and use the Docker images, make sure you're in the same directory as the docker-compose.yml file and just run in Windows Powershell:

```bash
docker compose up -d
```

# Usage

The first step is to run the Docker containers, using this command in Powershell:

```bash
docker compose up -d
```

Connect the **Arduino MKR WAN 1310** board to a USB port on your laptop and in the same directory as "transferScript.py" run this command in Windows Powershell:

```bash
python transferScript.py
```

Type in the **COM port** that is next to the Arduino MKR WAN 1310 and wait for the "Connected at 9600 baud" message:

![screenshot](pictures/serialPort.png)

Using any browser, type this address and make an account (it's stored locally, so don't worry):

```bash
localhost:300
```

Now wait for the data and wait for the pretty pictures! (see [Screenshots](#screenshots))

To close the system, just type in:

```bash
docker compose down
```

# Features

Using a **P2P connection** between the TX and RX, I was able to bypass using services like **The Things Network**, having done my own LoRa settings and implementing an **AES-128 CTR encryption**. To account for the large volume of data, I implemented **Frequency Hopping Spread Spectrum** spanning across 7 frequencies.

The system is tailored to the ART TU E17 ECU, so the connection to it is done with **ISO-TP 15765-2 CAN Bus** with a very specific message structure that can be adapted to your needs.

**InfluxDB** handles all the data by storing it locally and provides a very fast data transmission speed, making it perfect for the real-time application alongside **Grafana**.

I also included an implementation for uploading the data to a Firebase cloud, but the implementation is not that smooth. I also included a tool for interpreting that data.

# Screenshots

This is the real-time, wireless telemetry sub-system in action:

![screenshot](pictures/monopostPeCircuitPfoaiaia.jpeg)

And this is the dashboard that the team sees while the vehicle is in motion:

![screenshot](pictures/in_motion.png)

Following this, this is how the dashboard looks when the car is static:

![screenshot](pictures/static_car.jpeg)

And the workings of the P2P LoRa connection with AES-128 encryption:

![screenshot](pictures/SerialTransmitterReceiver.png)

And the data plotter with the data downloaded from the Cloud (Firebase):

![screenshot](pictures/meas-Pchg_plotter_dummy.png)



