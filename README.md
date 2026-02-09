1. Arduino IDE settings
Ensure you have selected the correct board before uploading:


Go to Tools > Board.


Select ESP32 Dev Module (or the type you have, such as DOIT ESP32 DEVKIT V1).


Ensure you have selected the correct port connected to the module.


2. Important technical notes for ESP32
Serial Monitor speed: Make sure the Serial Monitor speed is set to 115200 to see the output (such as the password that will be captured).


Power stability: The ESP32 consumes more power than the ESP8266 when WiFi is enabled, so it is preferable to connect it to a good power source.


Browser security: Since you are using "Captive Portal" (mandatory login page), phones will display an alert to the user that "the network does not have an internet connection", which is normal for this type of code.


3. How to run the tool (step by step)
Upload the code to the module.


Open your phone and search for a WiFi network named "Hacker" (password: 0123456789).


Once connected, open your browser and type in any address (or wait for the management page to appear automatically).


On the management page, select the target network and press Start EvilTwin.


Now the "Dr. Hacker" network will disappear and a network with the same name as the target network will appear without a password.


When the victim connects and enters the password, it will immediately appear on the management page (after returning to the Dr. Hacker network) or in the Serial Monitor.
