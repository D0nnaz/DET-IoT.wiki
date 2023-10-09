In this manual, we will guide you through the process of setting up your Arduino and components to identify plants and determine their health status. A green light will illuminate when the plant is healthy, a red light will indicate a sick plant, and an orange light will signify no plant detected. This functionality is achieved using the Grove - Vision AI Module.

### Requirements

**Hardware**
* Arduino, for this manual I am using the NodeMCU https://www.seeedstudio.com/NodeMCU-v2-Lua-based-ESP8266-development-kit.html

* Grove - Vision AI Module. https://www.seeedstudio.com/Grove-Vision-AI-Module-p-5457.html

* Ledstrip

* USB C - USB C cable

* Wires to connect


**Accounts**
* Roboflow account (optional)

* Google Account?


Bronnen:
* https://wiki.seeedstudio.com/Grove-Vision-AI-Module/


### Step 1 Setup your board
1. Download and install the Arduino IDE if you do not have it installed already.
2. Go to Preferences > Additional Boards Manager URLs and add the following URL: `http://arduino.esp8266.com/stable/package_esp8266com_index.json`. You can add multiple URLs by separating them with commas.
3. Click "OK."
4. Navigate to the menu Tools > Board > Boards Manager.
5. Look for "esp8266" by ESP8266 Community in the list.
6. Click on "Install."
7. Once the installation is complete, click "OK."


### Set up the hardware.
 | NodeMCU | Grove - Vision AI module | Ledstrip |
|--------------|--------------|--------------|
| ![Afbeelding 1](https://github.com/D0nnaz/DET-IoT/assets/92280247/dd37dd53-024f-46b2-8542-9174eaa47e1f) _Source image: https://quartzcomponents.com/products/nodemcu-development-board_| ![Afbeelding 2](https://github.com/D0nnaz/DET-IoT/assets/92280247/76ccf4bc-f00f-484f-8adb-36e13875b214) _Source image https://wiki.seeedstudio.com/Grove-Vision-AI-Module/_| ![Afbeelding 3](https://github.com/D0nnaz/DET-IoT/assets/92280247/33feea9e-ab72-448f-80b4-e5bd5c5aa803) _Source image: https://www.circuitgeeks.com/ws2812b-addressable-rgb-led-strip-with-arduino/_|

### Set up file
Connect to the right board and port.

<img width="242" alt="Scherm­afbeelding 2023-10-09 om 21 33 32" src="https://github.com/D0nnaz/DET-IoT/assets/92280247/c914dac7-6d4a-47dc-9cf8-c9786cfb9e7b">

Paste the following code:


<img width="114" alt="Scherm­afbeelding 2023-10-09 om 21 31 35" src="https://github.com/D0nnaz/DET-IoT/assets/92280247/3132f831-add4-4792-8f75-4668bfd4accf">

