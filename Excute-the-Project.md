# Unitree Go2 - Execution Instructions

This guide covers the setup and execution process for the Unitree Go2 project, including remote control via Ethernet and onboard execution.

---

## Option A: Remote Control via Ethernet (Running on PC)

### 1. Hardware & Network Setup
* Connect your computer and the robot using an **Ethernet cable**.
* Navigate to your computer's wired network settings (IPv4) and set the method to **Manual**.
* Enter the following configuration:
  * **Address:** 192.168.123.222
  * **Netmask:** 255.255.255.0
* Apply the settings and verify the connection by running:
  `ping 192.168.123.161`

### 2. Environment & Dependencies
Create and activate a virtual environment to isolate the project:

`python3 -m venv my_venv`

`source my_venv/bin/activate`

Ensure you have the required dependencies installed:
* python >= 3.8
* cyclonedds == 0.10.2
* numpy
* opencv-python

### 3. Unitree SDK Installation
Navigate to your home directory and install the necessary tools:

`cd ~`

`sudo apt install python3-pip`

`git clone https://github.com/unitreerobotics/unitree_sdk2_python.git`

`cd unitree_sdk2_python`

`pip3 install -e .`

### 4. Run the Project
Navigate to your project directory and execute the script:

`python yolo_follow.py`

---

## Option B: Onboard Execution (Running on the Robot via Wi-Fi)

### 1. Connection Setup
* Connect the Wi-Fi dongle to the robot.
* Connect your PC to the robot's Wi-Fi network (e.g., DroneBlocks-Go2-001).
* **Default Password:** 00000000

### 2. Remote Access via SSH (VS Code)
1. Open **VS Code** and ensure the **Remote-SSH** extension is installed.
2. Open the Command Palette (Ctrl + Shift + P) and select **Remote-SSH: Add New SSH Host**.
3. Enter the SSH address based on your connection:
   * **Wi-Fi:** unitree@10.42.0.1
   * **Ethernet:** unitree@192.168.123.18
4. Connect and enter the default password: 123
5. If prompted to choose a ROS version, select **foxy**.

### 3. Run the Project
> Note: The Unitree SDK and essential libraries (such as numpy and ultralytics) are pre-installed on the robot's onboard computer.

1. Use VS Code to open the project folder on the robot.
2. Run your script directly from the integrated terminal:

`python yolo_follow.py`

---

For further explanations and comprehensive technical details, please refer to the full manual:

[Unitree Go2 Technical Guide](https://docs.google.com/document/d/14_qHkVyDAV9-awSuEr1Pa4G2HZZrMQGCJ11ud12n6Hk/edit?usp=sharing).