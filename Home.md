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
> ## Broker.py 
> > ```
> > python3 broker.py
> > ```
> > [[https://github.com/NK2306/COEN446/blob/main/images/Broker.PNG]]
> > * The image shown above for `broker` was taken after running other 3 processes, therefore you can see that there are some connection notifications shown in the console

***

> ## Management.py 
> > ```
> > python3 ManagementAPP.py
> > ```
> > [[https://github.com/NK2306/COEN446/blob/main/images/Management2.PNG]]
> > * The user is prompted to enter their name and preferred temperature
> > * When the input is invalid ( name has to be alphabetical and temperature has to be a number) the program will prompt the user to re-enter the information
> > * In the example shown above, the user enter name and preferred temperature for 2 users, Khoi who prefers the temperature to be 10 degrees Celsius and Mariya who prefers the temperature to be 30 degrees Celsius

***

> ## SmartDoorLocker.py 
> > ```
> > python3 SmartDoorLocker.py
> > ```
> > [[https://github.com/NK2306/COEN446/blob/main/images/Smart.PNG]]
> > * The user is first prompted to indicate if the person is entering or leaving the house
> > * Then the user is prompted to enter the name of the person who is entering or leaving the house
> > * After collecting the 2 information mentioned above, the application will then publish the message to the `Broker` and the `Thermostat` application will then collect and use that information to calculate the preferred temperature for the house

***

> ## thermostat.py 
> > ```
> > python3 thermostat.py
> > ```
> > [[https://github.com/NK2306/COEN446/blob/main/images/Thermostat5.PNG]]
> > * When the new user information is received by the `Thermostat`, it will display the name and preferred temperature of said user. We can see that in the image shown above, the application has received information for Khoi and Mariya
> > * When there is no one in the house in the beginning, the default temperature is set to 25 degrees Celsius
> > * As shown in the image of `SmartDoorLocker` section, first the user named "Khoi" will enter the house, and he has a preferred temperature of 10 so the house's temperature is set to 10 degrees Celsius
> > * Then after that, the user named "Mariya" will enter the house, and she has a preferred temperature of 30 so the house's temperature is set to `(10 + 30) / 2 = 20` degrees Celsius since that's the average of both preferred temperature of everyone inside the house at the moment
> > * Lastly, the user named "Khoi" will leave the house and therefore the temperature of the house is now set to 30 since only user "Mariya" is inside the house

