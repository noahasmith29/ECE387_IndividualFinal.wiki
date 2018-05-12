**Basic Functions**
The Weather Alarm Clock is created utilizing mainly the Arduino Uno and the corresponding Ethernet shield along with various other actuators to display the information the shield obtains from the internet. The Ethernet shield accesses the information from the internet through two forms, API and NTP packets. The Ethernet shield relays the information onto the Uno and the Uno parses the information from these two different sources, displaying it on the actuators for the system.

**API**
An API (application programming interface) is a system that is designed for easy and effective communication between software components. Ideally, this allows for programmers to access the information needed to implement their systems with the predefined building blocks created by the API. In the case of this project, the weather information is obtained through an API on openweathermap.org. The Arduino Ethernet Shield access the API through HTTP requests sent to the server. The server processes the request which has multiple parts specified in the code such as the type of data (current weather vs weather forecast), the location, and other components. A valid key supplied by the website must also be submitted or the website will refuse access to their information. A GET command is then sent by the shield with the proper information and the website returns the information in JSON format, which can be read with a JSON parsing tool or as a regular String object, which is what this project treats it as. By knowing the proper location of the temperature and wind speed in the String, the Uno is able to parse it to find the information and store it in an instance variable to use for displaying purposes.

**NTP**


**RGB LED/Buttons**
The RGB LED displays the weather info by lighting up based upon certain thresholds taken from the weather API. The RGB works by having three separate LEDs inside of the led that light up at various strength depending on the desired color. Because of this, the RGB LED takes up three digital pins which have to be PWM pins marked by the tilda next to the pin. It has to be PWM because those digital pins are the ones on the Arduino that can send a signal of varying strength (0-5V) to control the strength of the various LEDs inside of the RGB LED. The buttons utilized in this project are fairly simple as well, with two pins on either side of the button. The two pins next to each other are electrically connected by default and the connection is broken when the button is pressed. This means that the Arduino has to read a LOW signal from the button input pin to determine if it is pressed. 

Various resistors and wires were utilized in this project as well to properly control the current between components and the Arduino Uno.

