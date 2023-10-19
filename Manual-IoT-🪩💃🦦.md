In this manual, we will walk you through the setup of your Arduino and accompanying components for plant identification and health assessment. By utilizing a moisture sensor, a weather API, and AI vision, we can determine a plant's need for water. The results are visualized on an LED strip, where a green light indicates the plant is well-hydrated, orange suggests it might need watering, and red signals an immediate need for water.

***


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
***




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
***

### Setup your board
1. Download and install the Arduino IDE if you do not have it installed already.
2. Go to Preferences > Additional Boards Manager URLs and add the following URL: `http://arduino.esp8266.com/stable/package_esp8266com_index.json`. You can add multiple URLs by separating them with commas.
3. Click "OK."
4. Navigate to the menu Tools > Board > Boards Manager.
5. Look for "esp8266" by ESP8266 Community in the list.
6. Click on "Install."
7. Once the installation is complete, click "OK."


***

### Set up the hardware.

| NodeMCU | Grove - Vision AI module | Ledstrip | Moisture Sensor |
|--------------|--------------|--------------|--------------|
| ![NodeMCU](https://github.com/D0nnaz/DET-IoT/assets/92280247/8ec811e7-76d1-4658-a11b-281f331331c7) [Source image](https://quartzcomponents.com/products/nodemcu-development-board) | ![Grove - Vision AI module](https://github.com/D0nnaz/DET-IoT/assets/92280247/76ccf4bc-f00f-484f-8adb-36e13875b214) [Source image](https://wiki.seeedstudio.com/Grove-Vision-AI-Module/) | ![Ledstrip](https://github.com/D0nnaz/DET-IoT/assets/92280247/33feea9e-ab72-448f-80b4-e5bd5c5aa803) [Source image](https://www.circuitgeeks.com/ws2812b-addressable-rgb-led-strip-with-arduino/) | <img src="https://github.com/D0nnaz/DET-IoT/assets/92280247/c71c666c-25f2-4456-96b2-4c5db7321210" width="5000" alt="Moisture Sensor" /> [Source](https://arduino-projekte.info/produkt/kapazitiver-hygrometer-bodenfeuchtesensor-v2-0-moisture-sensor/)
***


### Skip to the results
In the next sections, you can join me as I walk you through my process. But if you're just looking for the completed code and want to copy and paste it, feel free to skip ahead to [The Results](#the-results).

***

### Weather API
![image](https://github.com/D0nnaz/DET-IoT/assets/92280247/ae6e9a94-097b-47b2-abdd-113584318e43)


1. Open a web browser and go to https://openweathermap.org/appid/.

1. Click on the "Sign up" button and create a free account.

1. Visit this link: https://home.openweathermap.org/api_keys to obtain your API key.

1. On the API keys tab, you will find a default key (highlighted within a red rectangle in the figure above); this is a unique key required for fetching data from the website. Copy and paste this key somewhere, as you'll need it shortly.

1. To retrieve weather information for your chosen location, input the following URL:
1. http://api.openweathermap.org/data/2.5/weather?q=yourCityName,yourCountryCode&APPID=yourUniqueAPIkey
1. Replace yourCityName with the city you want data for, yourCountryCode with the country code for that city, and yourUniqueAPIkey with the unique API key from step 4. For instance, the updated API URL for the city of Amsterdam, NL, would be:
1. http://api.openweathermap.org/data/2.5/weather?q=Amsterdam,NL&APPID=801d2603e9f2e1c70e042e4f5f6e0---

1. Copy and paste your URL into your web browser, and the API will return a wealth of information pertaining to your local weather. We received the following information about the weather in Amsterdam, Netherlands, on the day this tutorial was written.

10. Open a new sketch and paste the following code:

````
/*
  Rui Santos
  Complete project details at Complete project details at https://RandomNerdTutorials.com/esp8266-nodemcu-http-get-open-weather-map-thingspeak-arduino/
*/
#include <ESP8266WiFi.h>
#include <ESP8266HTTPClient.h>
#include <WiFiClient.h>
#include <Arduino_JSON.h>
#include "Seeed_Arduino_GroveAI.h"
#include <Wire.h>

GroveAI ai(Wire);
uint8_t state = 0;

const char* ssid     = "REPLACE_WITH_YOUR_SSID";
const char* password = "REPLACE_WITH_YOUR_PASSWORD";

// Your Domain name with URL path or IP address with path
String openWeatherMapApiKey = "REPLACE_WITH_YOUR_OPEN_WEATHER_MAP_API_KEY";
// Example:
//String openWeatherMapApiKey = "bd939aa3d23ff33d3c8f5dd1dd4";

// Replace with your country code and city
String city = "Amsterdam";
String countryCode = "NL";

// THE DEFAULT TIMER IS SET TO 10 SECONDS FOR TESTING PURPOSES
// For a final application, check the API call limits per hour/minute to avoid getting blocked/banned
unsigned long lastTime = 0;
// Timer set to 10 minutes (600000)
//unsigned long timerDelay = 600000;
// Set timer to 10 seconds (10000)
unsigned long timerDelay = 10000;

String jsonBuffer;

void setup() {
  Wire.begin();
  Serial.begin(115200);

    Serial.println("Begin");

  if (ai.begin(ALGO_OBJECT_DETECTION, (MODEL_INDEX_T)0x01)) {
    Serial.print("Version: ");
    Serial.println(ai.version());
    Serial.print("ID: ");
    Serial.println(ai.id());
    Serial.print("Algo: ");
    Serial.println(ai.algo());
    Serial.print("Model: ");
    Serial.println(ai.model());
    Serial.print("Confidence: ");
    Serial.println(ai.confidence());
    state = 1;
  } else {
    Serial.println("Algo begin failed.");
  }

  WiFi.begin(ssid, password);
  Serial.println("Connecting");
  while(WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println("");
  Serial.print("Connected to WiFi network with IP Address: ");
  Serial.println(WiFi.localIP());
 
  Serial.println("Timer set to 10 seconds (timerDelay variable), it will take 10 seconds before publishing the first reading.");
}



void loop() {
  // Send an HTTP GET request
  if ((millis() - lastTime) > timerDelay) {
    // Check WiFi connection status
    if(WiFi.status()== WL_CONNECTED){
      String serverPath = "http://api.openweathermap.org/data/2.5/weather?q=" + city + "," + countryCode + "&APPID=" + openWeatherMapApiKey;
      
      jsonBuffer = httpGETRequest(serverPath.c_str());
      Serial.println(jsonBuffer);
      JSONVar myObject = JSON.parse(jsonBuffer);
  
      // JSON.typeof(jsonVar) can be used to get the type of the var
      if (JSON.typeof(myObject) == "undefined") {
        Serial.println("Parsing input failed!");
        return;
      }
    
      Serial.print("JSON object = ");
      Serial.println(myObject);
      Serial.print("Temperature: ");
      Serial.println(myObject["main"]["temp"]);
      Serial.print("Pressure: ");
      Serial.println(myObject["main"]["pressure"]);
      Serial.print("Humidity: ");
      Serial.println(myObject["main"]["humidity"]);
      Serial.print("Wind Speed: ");
      Serial.println(myObject["wind"]["speed"]);
    }
    else {
      Serial.println("WiFi Disconnected");
    }
    lastTime = millis();
  }
}

String httpGETRequest(const char* serverName) {
  WiFiClient client;
  HTTPClient http;
    
  // Your IP address with path or Domain name with URL path 
  http.begin(client, serverName);
  
  // Send HTTP POST request
  int httpResponseCode = http.GET();
  
  String payload = "{}"; 
  
  if (httpResponseCode>0) {
    Serial.print("HTTP Response code: ");
    Serial.println(httpResponseCode);
    payload = http.getString();
  }
  else {
    Serial.print("Error code: ");
    Serial.println(httpResponseCode);
  }
  // Free resources
  http.end();

  return payload;
}

````

11. Fill in these pieces:
* const char* ssid     = "REPLACE_WITH_YOUR_SSID";
* const char* password = "REPLACE_WITH_YOUR_PASSWORD";
* String openWeatherMapApiKey = "REPLACE_WITH_YOUR_OPEN_WEATHER_MAP_API_KEY";

12. Run code
***


$${\color{red}ERROR!}$$

<img width="872" alt="Scherm­afbeelding 2023-10-14 om 14 58 29" src="https://github.com/D0nnaz/DET-IoT/assets/92280247/7ff47e8a-68f7-4303-8ba6-3beadc042084">

If you're encountering a 401 error when trying to access the OpenWeatherMap API, there are several potential reasons why your API key might not be functioning as expected. One key point to note is that it can take up to 2 hours for your API key to become active after obtaining it. Therefore, if you're currently facing this error, you can continue with your work, and by the time you're done, your API key should hopefully be activated and fully functional. If it still doesn't work after 2 hours, double-check your key, ensure you've followed the steps correctly, and verify that you've used the correct country code.

<img width="636" alt="Scherm­afbeelding 2023-10-19 om 02 44 27" src="https://github.com/D0nnaz/DET-IoT/assets/92280247/35560b3a-9117-40dd-adc1-a4efb2cebdc1">

If your output in the serial monitor looks like this, you need to check two things:
1. Verify your Wi-Fi credentials and ensure you are connected to the correct network.
1. Change the baud rate to 115200.

***

### Grove - Vision AI
**Option 1**
1. Download the model-1.uf2 from my github

### The results

https://github.com/D0nnaz/DET-IoT/assets/92280247/662d5648-7329-4dcb-ad11-5d4565a55ec2


### Sources:
* https://wiki.seeedstudio.com/Grove-Vision-AI-Module/
* https://randomnerdtutorials.com/esp8266-nodemcu-http-get-open-weather-map-thingspeak-arduino/
