# Welcome to the HA-GarageDoor wiki!

this is my lil garage door home automation project.

## Hardware:
* MCU - https://wiki.wemos.cc/products:d1:d1_mini_lite
* Temperature Monitor - https://wiki.wemos.cc/products:d1_mini_shields:sht30_shield
* Relay board - https://www.sainsmart.com/sainsmart-2-channel-5v-relay-module-for-arduino-raspberry-pi.html
* custom HW - 2 opto-isolators for garage input. [image](https://github.com/KevinOsi/HA-GarageDoor/blob/master/circuit%201.png?raw=true)


## MQTT details
note! the standard pubsub buffer settings for the ESP need to be bumped up to ensure longer MQTT messages can get through. These are probably fine but its a good idea to bump them up to be safe.

### open command example:
    `Topic - Home/Garage/1/Relays`
    `Msg - {"Device":"ESP Garage","System":"Garage Door A","Action":1}`

### Lockout:
    `Topic - Home/Garage/1/Relays`
    `Msg  - {"Device":"ESP Garage","System":"Garage Door A","LockOut":1}`

### typical return values:
    `Msg - { Device: "ESP Garage", System: "Sensor-Ctrl Garage", Temperature: 33.88, Humidity: 31.14 }`
    `Msg - { Device: "ESP Garage", Status: "Closed", Lockout: 1 }`
