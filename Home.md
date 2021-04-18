Welcome to the COEN446 wiki!

# 1. Files description:
> * **broker.py:** Contains the code to start the [Eclipse Mosquitto ](https://mosquitto.org/), which is the MQTT broker of choice that we decided to use for this project. 
> * **ManagementAPP.py:** Contains the implementation of our management app, which can be used to enter new user information including their name and preferred temperature, these information will be published to the broker and then the `thermostat app` will be able to collect those information and set the house temperature appropriately when that person enters or leaves the house.
> * **SmartDoorLocker.py:** Contains the implementation of our smart door locker app, which can be used to detect if a person is entering or leaving the house. This information will be published to the MQTT broker and the `thermostat app` will be able to collect those information to determine who is currently inside the house and set the temperature accordingly to their referred temperature.
> * **thermostat.py:** Contains the implementation of our thermostat app, which can be used to control the temperature inside the house depending on who's currently inside the house. If there is no one inside the house, the house will be set to a default 25 Celsius degrees setting.

# 2. Software requirements:
> * [python3](https://www.python.org/download/releases/3.0/): Programing language selection for this project
> * [pip for python3](https://pypi.org/project/pip/): Installer tool to install package for python3.
> * [paho-mqtt 1.5.1](https://pypi.org/project/paho-mqtt/): MQTT Python client library selection for this project
> * [Eclipse Mosquitto](https://mosquitto.org/): MQTT Python broker selection for this project

# 3. Operating system requirements:
> * [Ubuntu Version 20.04.2 LTS](https://ubuntu.com/)

# 4. Tools installation instruction:
> ## a. Install python3
> * First you can open a terminal window and use this command to check if Python3 is already installed on your machine<br/>
> ```
> python3 --version
> ```
> * If `python3` is not installed, use this command to install `Python 3.8`
> ```
> sudo apt-get install python3.8
> ```
> ## b. Install pip
> * If you have `Python` version >= 3.4 installed, you should already have pip installed. Use this command to confirm.
> ```
> pip3 --version
> ```
> * If `pip3` is not installed, use this command to install `pip3`
> ```
> sudo apt install python3-pip
> ```
> ## c. Install paho-mqtt client library
> * Use this command to install `paho-mqtt` python client library
> ```
> pip3 install paho-mqtt
> ```
> ## d. Install Mosquitto MQTT broker
> * When you run `broker.py` script, it will attempt to install Mosquitto MQTT broker if it hasn't been installed in your machine yet. If the script fail to install, visit https://mosquitto.org/download/ for more details.

# 5. How to use our program:
> **NOTE:** Make sure that no other program is using port 1883 (reserved for MQTT)
> * Install all required software as listed above 
> * On your Linux machine, navigate to the folder that contains all 4 files `ManagementAPP.py`, `broker.py`, `SmartDoorLocker.py`, `thermostat.py`
> * Open 4 terminal consoles, run the following commands, one on each terminal window
> ```
> python3 broker.py
> ```
> [[https://github.com/NK2306/COEN446/blob/main/images/Broker.PNG]]
> * The image shown above for `broker` was taken after running other 3 processes, therefore you can see that there are some connection notifications shown in the console
> ```
> python3 ManagementAPP.py
> ```
> [[https://github.com/NK2306/COEN446/blob/main/images/Management.PNG]]
> ```
> python3 SmartDoorLocker.py
> ```
> [[https://github.com/NK2306/COEN446/blob/main/images/Smart.PNG]]
> ```
> python3 thermostat.py
> ```
> [[https://github.com/NK2306/COEN446/blob/main/images/Thermostat.PNG]]
