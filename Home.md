# Setup from scratch

This is one way to setup the Raspberry Pi. You will need a Micro SD Card Reader.

### Raspberry pi
1. Install Raspberry Pi OS Lite via [Raspberry pi imager](https://www.youtube.com/watch?v=ntaXWS8Lk34).
    * Enable SSH and set a username/password.
    * Configure Wireless LAN.
1. SSH into the pi: `ssh <username>@<ip-address>` 
    * Find raspberry pi's IP: `arp -na | grep "b8:27:eb\|dc:a6:32"`.
    * In case of MITM attack warning: `ssh-keygen -R <ip-address>`.
1. Install [Docker](https://docs.docker.com/engine/install/raspbian/#install-using-the-repository) (Raspbian version).
1. Install Homeassistant container [via Docker compose](https://www.home-assistant.io/installation/raspberrypi#docker-compose).
    * Follow the guide through exposing Zigbee components in Docker compose.
    * In case of permission denied: `sudo`.

### Home Assistant
1. Visit `http://<ip-address>:8123/config/integrations/dashboard`.
    * Sonoff Zigbee 3.0 (antenna Integration) should be auto-detected and ready to be configured. 
    * `sudo docker compose restart -d` if Integration is not visible.
1. Visit `http://<ip-address>:8123/config/devices/dashboard`.
    *  Put Zigbee switch in pairing mode
    *  Add it via "Add device"
1. Visit`http://<ip-address>:8123/developer-tools/state`.
    * Get the switch entity ID e.g. `switch.innr_sp_220_switch`.
    * **This ID is needed by *adhan-homeassistant-pi***.
1. Visit `http://<ip-address>:8123/profile`
    * In "Long-Lived Access Tokens", create a new token.
    * **This Token is needed by *adhan-homeassistant-pi***.

### Adhan-homeassistant-pi
1. Clone the repo and build the dockerfile.
    * `sudo docker build . --file Dockerfile --tag adhan-homeassistant-pi-image:latest`
1. 