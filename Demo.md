There is a complex example in the examples directory, Demo
Here's a summary:

This Arduino program demonstrates functionalities for an ESP8266, ESP32, or Raspberry Pi Pico W (with WiFi) using libraries like ElegantOTA, TaskSched, TelnetSpy, and PubSubClient. Here's a breakdown of its key features:

**Network Connection and Management:**

- Connects to a specified WiFi network (SSID and password are defined in the code).
- Implements a retry mechanism if the initial connection attempt fails.
- Obtains the IP address once connected and logs it.

**Web Server:**

- Starts a basic web server that serves a simple message ("Hi! I am ESP8266.") when a client connects to the root path (`/`).

**Over-the-Air (OTA) Updates:**

- Integrates the ElegantOTA library for receiving firmware updates wirelessly.
- Provides callbacks for handling different stages of the OTA update process (start, progress, and end).

**MQTT Communication:**

- Connects to an MQTT broker (mosquitto.org in this example) using the PubSubClient library.
- Publishes a message to a topic ("test/connection") with the device's IP address upon successful connection.
- Regularly checks the connection status and attempts to reconnect if the connection is lost.

**Task Scheduling:**

- Utilizes the TaskSched library to manage and schedule different tasks within the program.
- Defines multiple tasks for various purposes:
    - Connecting to the network
    - Waiting for network connection
    - Connecting to the MQTT broker
    - Waiting for MQTT connection
    - Performing actions if connected (potentially user-defined logic)
    - Handling reconnection attempts for both network and MQTT
- The `runForever` task continuously checks the network and MQTT connection status and triggers reconnection attempts if necessary.

**Telnet Support:**

- Includes the TelnetSpy library to allow users to connect and interact with the device using a Telnet client.
- Provides welcome messages and disconnection notifications for Telnet sessions.

**Serial Communication:**

- Uses the `Serial` object for logging information and debugging purposes.
- Prints messages throughout the program's execution to track different stages and events.

**Overall, this program demonstrates a versatile setup for an ESP-based device with features for network connectivity, web server functionality, OTA updates, MQTT communication, task scheduling, Telnet support, and informative serial communication.** 