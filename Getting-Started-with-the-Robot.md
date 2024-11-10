# Prerequisites

To start working with the robots you need:
1. A host PC with WIFI or Ethernet
2. A wireless router with access point capabilities
3. A bluetooth remote control

# Prepare the Host PC
1. To use the GUI, install nodejs ([Node JS Prebuilt Installer](https://nodejs.org/en/download/prebuilt-installer))
2. Clone the repository
3. Navigate to /software/host/scioi_robot_manager/extensions/gui/nodejs_gui/frontend and open a terminal in the folder
4. Execute `npm install` in the folder 
5. Install Python 3.10
6. Install the requirements listed in /software/host/scioi_robot_manager/requirements.txt
7. Power and pair the bluetooth remote control to the host pc

# Prepare the Network
1. Power the WIFI Router
2. If necessary, create a new wireless network

# Setting up network in the robot
1. Power the robot
2. Connect the robot via USB-C to the host PC to enter the RNDIS network (Ethernet over USB)
3. If using Windows and RNDIS has not been configured before: Wait for a couple of minutes, then open up Windows Update. Navigate to optional updates, and install the RNDIS/USB-Gadget driver
4. Open up a terminal and ssh onto the robot, using the credentials on the robot (e.g. `ssh lehmann@twipr1`)
5. Set up the wifi network using `sudo raspi-config` and then navigating to `Interface Options`
6. Reboot the robot and unplug from USB
7. Connect the host pc to the wireless network and try to connect to the robot via ssh

# Starting the Demo
1. Power the robot
2. On the host pc, navigate to /software/host/scioi_robot_manager/ and execute the `main.py` file using Python 3.10
3. This should automatically open a browser window with the GUI
4. Connect to the robot via ssh
5. On the robot navigate to the software using `cd software`
6. Execute the main script using `python3 ./main.py` (on older versions `python3 ideenexpo.py`)
7. The robot should appear in the list of robots in the host GUI
8. Right-click on the robot and assign the controller