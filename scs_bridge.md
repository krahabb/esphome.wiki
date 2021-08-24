The scs_bridge component allows EspHome to interface with BTicino/Legrand SCS bus. It provides raw send/receive of message frames for the bus in order to interact with all of the physical devices connected.

You can find a more or less detailed documentation of the bus protocol [here](http://guidopic.altervista.org/alter/eibscsgt.html) thanks to [GuidoPic](http://guidopic.altervista.org/alter/chisiamo.html) which did all of the hard work. He also built different hardware and software [implementations](http://guidopic.altervista.org/alter/espscsgate.html) in order to integrate this bus into modern IoT environments but my work, beside the general protocol info he discovered, is not based on these implementations.

Actual implementation uses 2 GPIO lines to receive and transmit (the bus itself is an asynchronous serial protocol implementation similar to KNX).
Once a frame is correctly received it can be forwarded to HA (sample config below) or processed in place. I don't have the 'big picture' of the protocol itself so I've just trial-errored my devices in order to get them work with HA. I only have roller-shutters and 2-wires video-doorbell tho in my BTicino setup so there's not much knowledge I can share. The covers are discovered and exposed to HA automatically so you don't have to play with device addresses in configuration. 
Still this implementation is raw/unstable, so, when you boot your ESP, it doesn't know of any device until it broadcasts some message on the bus (by just using it the physical way). I'm tyding up things in order to better manage this behaviour but, if your devices are not appearing in HA try to reload the esphome integration for the node so it 'refreshes' the HA entities.

```yaml
substitutions:
  device_name: scs-bridge

esphome:
  name: $device_name
  platform: ESP8266
  board: d1_mini

wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password

# Enable Home Assistant API
api:
  password: !secret api_password
  services:
    - service: scs_send
      variables:
        payload: string
        repeat: int
      then:
        - scs_bridge.send:
            payload: !lambda 'return payload;'
            repeat: !lambda 'return repeat;'
ota:
  password: !secret ota_password

scs_bridge:
  id: my_bridge
  rx_pin: GPIO4
  tx_pin: GPIO5
  scs_cover_name: '${device_name}_'
  on_frame_received:
    - homeassistant.event:
        event: esphome.scs_frame
        data:
          payload: !lambda 'return payload;'

cover:
```