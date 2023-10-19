In this manual, we will walk you through the setup of your Arduino and accompanying components for plant identification and health assessment. By utilizing a moisture sensor, a weather API, and AI vision, we can determine a plant's need for water. The results are visualized on an LED strip, where a green light indicates the plant is well-hydrated, orange suggests it might need watering, and red signals an immediate need for water.

### Requirements
**Hardware**
* Arduino, for this manual I am using the NodeMCU https://www.seeedstudio.com/NodeMCU-v2-Lua-based-ESP8266-development-kit.html

* Grove - Vision AI Module. https://www.seeedstudio.com/Grove-Vision-AI-Module-p-5457.html

* Capacitive Soil Moisture Sensor https://www.tinytronics.nl/shop/en/sensors/liquid/capacitive-soil-moisture-sensor-module-with-cable

* Ledstrip 

* USB C - USB C cable

* Wires to connect


**Accounts**
* Roboflow account (optional)

* Google Account/ Google drive account 

* OpenWeather account 


Bronnen:
* https://wiki.seeedstudio.com/Grove-Vision-AI-Module/


### Drivers
**MAC**
1. Download the driver from this link: [Silicon Labs CP210x USB-to-UART Bridge VCP Drivers](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers?tab=downloads).

1. After the driver is downloaded, unzip the VCP file.

1. Open the unpacked file with the .dmg extension. This will open a folder.

1. Inside the opened folder, you will find the installation program for the CP210x VCP Driver. Start the installation by double-clicking it.

1. During the installation, a dialog box may open asking for permission to install. Enter your administrator password to proceed.

1. Upon completion of the installation, go to "System Preferences" on your Mac.

1. Navigate to "Security & Privacy" and click on the "General" tab.

1. If the driver installation was successful, you should see a message indicating that the CP210x VCP Driver is blocked because it's from an unidentified developer.

1. Click the "Allow" button to permit the driver and ensure it can be used.

**WINDOWS**
1. Download the "CP210x VCP Windows" driver from this link: [Silicon Labs CP210x USB-to-UART Bridge VCP Drivers](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers?tab=downloads).

1. After the download is complete, unzip the downloaded file.

1. Determine whether you need the 64-bit or 32-bit version of the driver. To check if your Windows is 32-bit or 64-bit, follow these steps:

* Right-click on "This PC" or "My Computer" on your desktop or in the Start menu.
* Select "Properties" to open the System properties window.
* Under the "System" section, you'll find the system type (32-bit or 64-bit).
* Once you've determined your system type, run the appropriate ".exe" file included in the downloaded driver package.

4. Follow the installation procedure as prompted.

5. After the installation is complete, you can verify whether the drivers were successfully installed:

* Connect the NodeMCU (via USB) to your laptop.
* Open "Start" and go to "Settings" > "Devices" > "Bluetooth & other devices."
* Under the "Other devices" section, you should see the 'Silicon Labs...' device listed. Make a note of the COM port used.

### Setup your board
1. Download and install the Arduino IDE if you do not have it installed already.
2. Go to Preferences > Additional Boards Manager URLs and add the following URL: `http://arduino.esp8266.com/stable/package_esp8266com_index.json`. You can add multiple URLs by separating them with commas.
3. Click "OK."
4. Navigate to the menu Tools > Board > Boards Manager.
5. Look for "esp8266" by ESP8266 Community in the list.
6. Click on "Install."
7. Once the installation is complete, click "OK."



### Set up the hardware.

| NodeMCU | Grove - Vision AI module | Ledstrip | Moisture Sensor |
|--------------|--------------|--------------|--------------|
| ![NodeMCU](https://github.com/D0nnaz/DET-IoT/assets/92280247/8ec811e7-76d1-4658-a11b-281f331331c7) [Source image](https://quartzcomponents.com/products/nodemcu-development-board) | ![Grove - Vision AI module](https://github.com/D0nnaz/DET-IoT/assets/92280247/76ccf4bc-f00f-484f-8adb-36e13875b214) [Source image](https://wiki.seeedstudio.com/Grove-Vision-AI-Module/) | ![Ledstrip](https://github.com/D0nnaz/DET-IoT/assets/92280247/33feea9e-ab72-448f-80b4-e5bd5c5aa803) [Source image](https://www.circuitgeeks.com/ws2812b-addressable-rgb-led-strip-with-arduino/) | <img src="https://github.com/D0nnaz/DET-IoT/assets/92280247/c71c666c-25f2-4456-96b2-4c5db7321210" width="5000" alt="Moisture Sensor" /> [Source](https://arduino-projekte.info/produkt/kapazitiver-hygrometer-bodenfeuchtesensor-v2-0-moisture-sensor/)


### Skip to the results
In the next sections, you can join me as I walk you through my process. But if you're just looking for the completed code and want to copy and paste it, feel free to skip ahead to [The Results](#the-results).


### Weather API
<img width="872" alt="Scherm­afbeelding 2023-10-14 om 14 58 29" src="https://github.com/D0nnaz/DET-IoT/assets/92280247/7ff47e8a-68f7-4303-8ba6-3beadc042084">

<img width="673" alt="Scherm­afbeelding 2023-10-14 om 15 10 41" src="https://github.com/D0nnaz/DET-IoT/assets/92280247/8cd9afbe-9383-492c-b5e5-deb9a36953d2">
1. Open a web browser and go to https://openweathermap.org/appid/.

1. Click on the "Sign up" button and create a free account.

1. Visit this link: https://home.openweathermap.org/api_keys to obtain your API key.

1. On the API keys tab, you will find a default key (highlighted within a red rectangle in the figure above); this is a unique key required for fetching data from the website. Copy and paste this key somewhere, as you'll need it shortly.

1. To retrieve weather information for your chosen location, input the following URL:
1. http://api.openweathermap.org/data/2.5/weather?q=yourCityName,yourCountryCode&APPID=yourUniqueAPIkey
1. Replace yourCityName with the city you want data for, yourCountryCode with the country code for that city, and yourUniqueAPIkey with the unique API key from step 4. For instance, the updated API URL for the city of Amsterdam, NL, would be:
1. http://api.openweathermap.org/data/2.5/weather?q=Amsterdam,NL&APPID=801d2603e9f2e1c70e042e4f5f6e0---

1. Copy and paste your URL into your web browser, and the API will return a wealth of information pertaining to your local weather. We received the following information about the weather in Amsterdam, Netherlands, on the day this tutorial was written.


![image](https://github.com/D0nnaz/DET-IoT/assets/92280247/ae6e9a94-097b-47b2-abdd-113584318e43)


<img width="1249" alt="Scherm­afbeelding 2023-10-14 om 15 15 55" src="https://github.com/D0nnaz/DET-IoT/assets/92280247/7a19b73f-1b4f-4e97-ad81-ba31c2ee40ff">





https://github.com/D0nnaz/DET-IoT/assets/92280247/662d5648-7329-4dcb-ad11-5d4565a55ec2


### The results

