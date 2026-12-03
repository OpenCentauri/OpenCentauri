# OctoEverywhere
<p align="center"><img src="https://octoeverywhere.com/img/logo.png" alt="OctoEverywhere's Logo" style="width:100px" /></p>
OctoEverywhere is a free, community-driven cloud service and plugin that adds remote access, webcam streaming, and AI-powered print failure detection to 3D printers. It lets you monitor and control your printer from anywhere without setting up port forwarding or a VPN

Due to the RAM limitations of the Centauri Series of machines OctoEverywhere cannot be directly installed on the machine as recommended in their documentation for Klipper installations, however it can be installed on a different PC using docker an article about such can be found here: [OctoEverywhere Docker Compose](https://blog.octoeverywhere.com/klipper-companion-docker-docker-compose-setup-guide/). Below is an example Docker Compose

One small caveat is the `MOONRAKER_PORT` variable must be defined with `80`
Here is a recommended docker compose, please ensure `PRINTER_IP` is set to the IP of your printer
```
version: '2'
services:
  octoeverywhere-klipper-companion:
    image: octoeverywhere/octoeverywhere:latest
    environment:
        # Required to set the Docker container in Klipper Companion mode.
      - COMPANION_MODE=klipper
      - PRINTER_IP=192.168.1.1
      - MOONRAKER_PORT=80

    volumes:
      # This can also be an absolute path as well.
      - ./data:/data
```

More information can be found on their [website](https://octoeverywhere.com/) their [Github](https://github.com/QuinnDamerell/OctoPrint-OctoEverywhere) 
