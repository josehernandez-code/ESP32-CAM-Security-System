
# ESP32-CAM Secure Wireless Surveillance System

**Student:** Jose Hernandez  
**Course:** CSN 150 – Cybersecurity  
**Assignment:** Final Project  
**Date:** December 20, 2026

---

## 1. Project Overview

The purpose of this project is to create a wireless surveillance system using an ESP32-CAM microcontroller. The device creates its own password-protected Wi-Fi access point, allowing users to access a live camera feed through a web browser without requiring an internet connection or external router.

This project demonstrates how cybersecurity concepts can be applied to Internet of Things (IoT) devices to restrict unauthorized access and improve network security.

## 2. Project Objectives

- Develop a functional wireless surveillance system.
- Establish a password-protected wireless network.
- Restrict unauthorized network access.
- Provide real-time video monitoring.
- Demonstrate practical cybersecurity and IoT concepts.

## 3. Problem Statement

Traditional internet-connected surveillance systems can be exposed to unauthorized access and network security threats. They may also depend on an existing network to operate.

This project addresses these concerns by creating an independent wireless network that requires a password to connect. This reduces external network exposure and allows local monitoring without relying on an internet connection.

## 4. Hardware and Software Requirements

### Hardware

- ESP32-CAM microcontroller
- OV2640 camera module
- ESP32-CAM-MB USB programming board
- USB data cable
- Computer or smartphone

### Software

- Arduino IDE
- ESP32 board package by Espressif Systems
- CameraWebServer example
- Web browser

## 5. Installation and Configuration

### Step 1: Install Arduino IDE

Download and install Arduino IDE from the official Arduino website.

### Step 2: Install ESP32 Board Support

Open Arduino IDE and navigate to the Boards Manager. Search for ESP32 and install the board package developed by Espressif Systems.

### Step 3: Connect the ESP32-CAM

Connect the ESP32-CAM to the ESP32-CAM-MB programming board and plug it into the computer using a USB data cable.

Select the appropriate ESP32-CAM board and COM port in Arduino IDE.

### Step 4: Configure the Camera Web Server

Open the CameraWebServer example included with the ESP32 board package.

Select the appropriate camera model and modify the wireless configuration to operate in Access Point mode rather than Station mode.

### Step 5: Configure Wireless Security

Assign a custom network name (SSID) and a strong Wi-Fi password. Configure the ESP32-CAM to establish its own wireless access point using the `WiFi.softAP()` function.

### Step 6: Upload the Program

Compile the program and upload it to the ESP32-CAM. Once the upload is complete, restart the device if necessary.

Open the Serial Monitor at 115200 baud to verify the device's startup information.

### Step 7: Connect to the Wireless Network

Open the Wi-Fi settings on a computer or smartphone. Locate the ESP32-CAM wireless network and enter the configured password.

### Step 8: Access the Live Camera Feed

Open a web browser and enter the default access point IP address:


Once the camera web server loads, select **Start Stream** to begin live video monitoring.

## 6. Cybersecurity Functions

- **Authentication:** Requires users to provide the correct Wi-Fi password before joining the network.
- **Access Control:** Restricts network access to devices that possess the correct credentials.
- **Network Isolation:** Operates independently from external routers and internet-connected networks.
- **Physical Security:** Provides live video monitoring of a designated area.
- **IoT Security:** Demonstrates how basic security measures can be implemented on a microcontroller.

## 7. Security Limitations

Although the wireless network is password-protected, the default camera web server does not provide separate user authentication or HTTPS encryption. Any device successfully connected to the access point may be able to access the camera feed.

Future improvements could include application-level authentication, encrypted communication, and connection logging.

## 8. Troubleshooting and Challenges

One of the errors i encountered working on my project was that the network itself would not show up at all.

The way I fixed this issue was to define which camera model I was using which was the CAMERA_MODEL_AI_THINKER as the default was set to CAMERA_MODEL_ESP_EYE

Actual challenges encountered and their solutions will be documented after testing the device.

## 9. Project Testing

The following tests will be performed to verify functionality and security:

| Test | Expected Result | Actual Result |
| --- | --- | --- |
| Wireless access point | Network appears in Wi-Fi settings | Success |
| Incorrect password | Connection is rejected | Success |
| Correct password | Connection is established | Success |
| Web server access | Camera interface loads | Success |
| Live video stream | Camera displays live footage | Success |
| Offline operation | Camera works without internet | Success |

## 10. Screenshots and Project Images

- Figure 1: ![image alt](https://github.com/josehernandez-code/ESP32-CAM-Security-System/blob/f0a717a2feae6da749e3884ded9215aa20e5f0cc/20261113_173500.png)

  
- Figure 2: ![image alt](https://github.com/josehernandez-code/ESP32-CAM-Security-System/blob/495a18a20758ae90f1d4e05edec3e62bda4d09b0/image.png)


- Figure 3: ![image alt](https://github.com/josehernandez-code/ESP32-CAM-Security-System/blob/495a18a20758ae90f1d4e05edec3e62bda4d09b0/image2.png)


- Figure 5: ![image alt](https://github.com/josehernandez-code/ESP32-CAM-Security-System/blob/495a18a20758ae90f1d4e05edec3e62bda4d09b0/image3.png)


## 11. Conclusion

This project demonstrates how an ESP32-CAM can be used to develop a low-cost wireless surveillance system while incorporating fundamental cybersecurity concepts. By establishing a password-protected access point, the device reduces its dependence on external networks and restricts unauthorized wireless connections.

The project provides practical experience with microcontrollers, wireless networking, access control, and IoT security.

## 12. Resources and References

- [Random Nerd Tutorials – ESP32-CAM: Set Access Point for Web Server](https://randomnerdtutorials.com/esp32-cam-access-point-ap-web-server/)

- [Arduino IDE](https://www.arduino.cc/en/software)

- [Espressif Systems – Arduino ESP32 Documentation](https://docs.espressif.com/projects/arduino-esp32/en/latest/)

- [Espressif Systems – Arduino ESP32 GitHub Repository](https://github.com/espressif/arduino-esp32)
