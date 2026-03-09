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
2. Virtual Environment Setup

    It is highly recommended to isolate the project dependencies by creating a Python virtual environment. Run the following command in your terminal:

Bash

python3 -m venv my_venv

(Note: You can replace my_venv with your preferred environment name) 

Activate the virtual environment:

Bash

source my_venv/bin/activate

Ensure pip is installed on your system:

Bash

    sudo apt install python3-pip

3. Unitree SDK Installation

    Navigate to your home directory (or your preferred workspace):

Bash

cd ~

Clone the official Unitree Python SDK repository:

Bash

git clone https://github.com/unitreerobotics/unitree_sdk2_python.git

Enter the cloned directory:

Bash

cd unitree_sdk2_python

Install the SDK and its requirements in editable mode:

Bash

    pip3 install -e .

4. Execute the Project

    Navigate to the directory where you cloned or saved this project.

    Run the main script using Python:
    Bash

python <project_name>.py