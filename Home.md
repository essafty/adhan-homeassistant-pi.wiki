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
1. Install and Run Homeassistant container(I use [Docker compose](https://www.home-assistant.io/installation/raspberrypi#docker-compose).
    * Follow the guide through exposing Zigbee components.

### Home Assistant
1. Visit `http://<ip-address>:8123` for initial setup.
1. Visit `http://<ip-address>:8123/config/integrations/dashboard`.
    * Sonoff Zigbee 3.0 (antenna Integration) should be auto-detected and ready to be configured. 
    * `sudo docker compose restart -d` if Integration is not visible.
1. Visit `http://<ip-address>:8123/config/devices/dashboard`.
    *  Put Zigbee switch in pairing mode.
    *  From Zigbee coordinator, "Add device via this device".
1. Visit`http://<ip-address>:8123/developer-tools/state`.
    * Get the switch entity ID e.g. `switch.innr_sp_220_switch`.
    * **This ID is needed by *adhan-homeassistant-pi***.
    * There will be multiple entities associated with our switch e.g. like switch.innr_sp_220_startup behavior. We are interested in entity ID with _switch suffix.
1. Visit `http://<ip-address>:8123/profile`
    * In "Long-Lived Access Tokens", create a new token.
    * **This Token is needed by *adhan-homeassistant-pi***.

### Adhan MP3
* Replace the sample Adhan mp3 file by uploading it to the raspberry pi via (for example):
    * `scp adhan.mp3 <username>@<ip-address>:/home/<username>/adhan-homeassistant-pi/`.

### Adhan-homeassistant-pi
* Clone the repo.
* There are two ways to run adhan-homeassistant-pi:
    1. Docker Compose: 
        * open docker-compose.yml and change these 4 arguments.
            * `switch_id`: from earlier e.g. `switch.innr_sp_220_switch`
            * `homeassistant_ip`:  Home assistant IP with port e.g. `http://192.168.178.58:8123/`
            * `homeassistant_token`: long lived access token from earlier.
        * `sudo docker compose up -d`

    1. Docker:

	```sh
	docker build --no-cache --tag adhan-homeassistant-pi-image:latest .
	docker run \
		--detach \
		--restart unless-stopped \
		--device /dev/snd \
		-e switch_id=<ADD_ME> \
		-e homeassistant_ip=<ADD_ME> \  # e.g. http://192.168.178.58:8123
		-e homeassistant_token=<ADD ME> \
		adhan-homeassistant-pi-image:latest```