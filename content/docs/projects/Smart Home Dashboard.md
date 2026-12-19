+++
title = "Smart Home Dashboard"
+++

I'm already running [HomeAssistant](https://www.home-assistant.io/) in a VM on my server, which serves as the smart home hub for my home.
There are many things I'd like to see at a glance without pulling out my phone, so I wanted to create a dashboard in my office.

## Execution

The first step was hardware. I already have a [Raspberry Pi 3B+](https://www.raspberrypi.com/products/raspberry-pi-3-model-b-plus/)
from an old project, so I found a compatible [7" Raspberry Pi Screen](https://www.amazon.com/dp/B0D3QB7X4Z). 

I needed it to launch directly to the HomeAssistant page in the browser on startup, so I'd never need a mouse and keyboard. 
A project called [TouchKio](https://github.com/leukipp/touchkio) does exactly that. Paired with the HomeAssistant 
[Kiosk mode plugin](https://github.com/NemesisRE/kiosk-mode) it goes from a powered off state to the correct full-screen page.

## Usage

TouchKio adds the Pi as a HomeAssistant device via MQTT. I then use the ping of my PC to control the screen on/off.

I currently have a basic clock and weather widget, temperature and air quality sensors for my office, and a TODO list 
that gets populated by automations to add reminder items on schedules - think "clean office" added weekly.

I also have a few conditional cards. If my either of my local DNS servers go down, it's important that I fix it. I have
a ping setup for both of them with [Uptime Kuma](https://uptimekuma.co/) and the card alerts me if either are offline. I
have another card that shows cleaning info (progress, time, current room) only while my Roborock vacuum is out cleaning.