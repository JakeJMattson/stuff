+++
title = "Roborock Server"
+++

I have the [Roborock Saros 20](https://us.roborock.com/pages/roborock-saros-20) to clean my home, but hate using cloud services, 
especially ones that are attached to a camera. I want to be able to continue using the smart features without compromising my
privacy/security practices.

## Execution

The [local_roborock_server](https://github.com/Python-roborock/local_roborock_server) on GitHub was exactly what I needed to solve this problem.
Trying to use my existing Caddy reverse proxy caused me a lot of headaches, so I ended up assigning the local server its own IP instead and
providing the certs to that container instead.

```yaml
roborock:
  image: ghcr.io/python-roborock/local_roborock_server
  restart: unless-stopped
  networks:
    roborock:
      ipv4_address: 192.168.1.11
  ports:
    - 555:555
    - 8881:8881
  volumes:
    - ${ROBOROCK}:/data
    - ${CERTS}/api-roborock.jakejmattson.me:/data/certs
```
Then I added a Caddy entry just to keep the cert renewed with no upstream
```
api-roborock.jakejmattson.me {}
```

Using my [AdGuard](https://adguard.com/en/welcome.html) setup from [Network Ad Blocking]({{< relref "docs/projects/Network Ad Blocking" >}}), 
I was able to create a DNS rewrite `api-roborock.jakejmattson.me` -> `192.168.1.11`. When the vacuum attempts to onboard, 
it connects to the local server instead of the Roborock cloud. 

The [official docs](https://python-roborock.github.io/local_roborock_server/) were extremely helpful with setup and debugging.

## Usage

When attempting to use the alternative LocalRock app on my phone, I had issues connecting to the server with custom DNS due to my VPN.
Since iOS doesn't support split tunneling per app, I opted to connect the local server to HomeAssistant instead. Now I can 
control everything from [HomeAssistant](https://www.home-assistant.io/), which is ideal anyway.

As a bonus, I added a conditional card to my [Dashboard]({{< relref "docs/projects/Smart Home Dashboard" >}}) that displays 
cleaning progress.