# Unitree Go2 - Execution Instructions

## Option A: Remote Control via Ethernet (Running on PC)

### 1. Hardware & Network Setup
* [cite_start]Connect your computer and the robot using an ETHERNET cable[cite: 157].
* [cite_start]Navigate to your computer's wired network settings (IPv4) and set the method to **Manual**[cite: 174, 176].
* [cite_start]Enter the Address: `192.168.123.222`[cite: 176].
* [cite_start]Enter the Netmask: `255.255.255.0`[cite: 178].
* Apply the settings and verify the connection by running: 
  ```bash
  ping 192.168.123.161