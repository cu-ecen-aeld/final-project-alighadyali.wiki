# Overview
The goal of this project is to utilize the knowledge gained during the course to build a custom image using the latest linux kernel and Yocto. Embedded Linux is used a lot in automotive applications and for my project I will implement a program that captures canbus data and trasfers it to a cloud based MQTTT broker. The application that runs the MQTT client will run in a docker container. I
Include at least one block diagram showing all hardware components and interactions.

![Diagram](diagram.png)


# Target Build System
I will be using Yocto.

# Hardware Platform
I will use a Raspberry Pi5 for this project. The hardware is similar to a mid-level automotive SBC used as a gateway device. I am doing this project by myself so I cannot implement a hardware canbus driver in the time assigned to complete this project. I will enable virtual can in the linux kernel and write a program that run at startup using systemd. This program will simulate canbus data from a single id with random data. 

I will source the Rpi5 myself.

# Open Source Projects Used
I will be using the following yocto layers to build support for docker.
- meta-openembedded/meta-python
- meta-openembedded/meta-networking
- meta-openembedded/meta-filesystems
- meta-virtualization

I will also use
- [Paho MQTT C++](https://github.com/eclipse/paho.mqtt.cpp) library from eclipse for running the MQTT client.
- I will use the free MQTT broker available at test.mosquitto.org.
- I will use MQTT.fx; a free MQTT client to show the data being received from the MQTT broker.

# Previously Discussed Content
Creation of custom layers, adding layers from open embedded. Systemd services. Using syslog for debugging.

# New Content
Enabling Docker on target device, building a c++ project inside a docker container and releasing an image to docker hub.

# Shared Material
N/A

# Group Overview
N/A

## Team project members:
Ali Ghadyali 

# Source Code Organization

Buildroot or Yocto Repository will be hosted at [Rpi5 Image](https://github.com/cu-ecen-aeld/final-project-alighadyali)

Canbus simulator code will be hosted in in a repository at [cansim](https://github.com/alighadyali/cansim)

Sim to MQTT container and code will be hosted in a repository at [cansim-mqtt](https://github.com/alighadyali/cansim_mqtt)

# Schedule Page
[Schedule](https://github.com/users/alighadyali/projects/1)

# Video Demo Page
[Final-Project-Demo-Video](https://github.com/cu-ecen-aeld/final-project-alighadyali/wiki/Final-Project-Demo-Video)