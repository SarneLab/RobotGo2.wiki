# How to Run the Project (Remote Control via Ethernet)

## 1. Hardware & Network Setup
* [cite_start]Connect your computer directly to the Unitree Go2 robot using an Ethernet cable[cite: 157]. [cite_start]If your computer does not have a built-in Ethernet port, use a USB to Ethernet adapter[cite: 171].
* [cite_start]Open your computer's network settings and navigate to the **Wired** connection settings[cite: 174].
* [cite_start]Change the **IPv4 Method** to **Manual**[cite: 176].
* Configure the connection with the following details:
  * [cite_start]**Address:** `192.168.123.222` [cite: 176, 177]
  * [cite_start]**Netmask:** `255.255.255.0` [cite: 178]
* Apply the changes. [cite_start]To verify the connection, open a terminal and ping the robot's motion controller[cite: 197, 198, 201]:
  ```bash
  ping 192.168.123.161