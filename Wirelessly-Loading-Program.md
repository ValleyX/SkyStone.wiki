# Starting with the Robot Controller Phone you wish to program:

* Open up FTC application
* Select Program and Manage
* You will see a wireless network name like: DIRECT-4z-12841-A-RC
* From your laptop select the Wifi list.  Since we have 2 network interfaces on each laptop select the new one with a number such as Wi-Fi5.  There you should see the wireless network name in the list. Select that.  And when it asks you for the passphrase use the passphrase listed on the phone.  You will then be connected to the phones network.


***
Only need to do this if phone has been power-cycled or Android Studio has been closed and reopened.  
* Connect a USB cable from the PC to the Robot Controller phone.  (The phone may ask if OK to use USB, click the box for always OK)
* From Android Studio: click the play button.   
* You will see a pop up for Select Deployment Target
* Select the only target there and wait for completion.
* From Android studio: select Tools->External Tools->Enable ADB over TCP/IP
* Remove USB cable
* From Android studio: select Tools->External Tools->Connect to ADB over Wifi Direct
* From Android Studio: click the play button again.  Now the only deployment target will be the Wi-fi one.
* Now you can make changes and click play to deploy to robot via wi-fi by just hitting play

