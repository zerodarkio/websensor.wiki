# Installation Guide

Welcome to the Installation Guide for Zerodark Web Sensor. This guide will walk you through the steps required to set up the web sensor on your machine and get it running seamlessly.

## Prerequisites

- Docker installed on your machine.
- A [Zerodark account](https://beta.zerodark.io/accounts/register/).
- Storage: ~1.5gb (docker image)
- RAM:  512mb

Runs on the smallest [DigitalOcean](https://www.digitalocean.com/?refcode=feb322742094&utm_campaign=Referral_Invite&utm_medium=Referral_Program&utm_source=badge) droplet and you can get $200 credit to use for the first 60 days with this [referral link](https://www.digitalocean.com/?refcode=feb322742094&utm_campaign=Referral_Invite&utm_medium=Referral_Program&utm_source=badge).

## Steps

1. **Build Docker Container:**
    - Open your terminal.
    - Navigate to the directory containing the Dockerfile for Zerodark Web Sensor.
    - Run the following command to build the Docker container into an image:
      ```bash
      sudo docker build --no-cache -t websensor .
      ```

2. **Execute Docker Container:**
    - Run the following command to execute the container, which will create a mount point for the sensor's configuration and set it to listen on port 8888 over HTTP and 8443 for HTTPS on all interfaces.
      ```bash
      docker run -v /Users/bob/mount:/websensor/mount -p 8888:80 -p 8443:443 websensor
      ```

3. **Retrieve Sensor ID and External IP:**
    - Once the container is running, retrieve your sensor ID and external IP from `/Users/bob/mount/sensor.conf`.
    - Visit [Zerodark Sensor Adoption](https://beta.zerodark.io/sensor/adopt) to register your sensor.

4. **Monitoring Traffic:**
    - After registering, it will take a few minutes for the captured traffic to start appearing in your Zerodark account.

## Customization

For customization options like changing server headers and utilizing your own SSL certificates, visit the [Customization Guide](https://github.com/zerodarkio/websensor/wiki/Customization-Guide).

## Support

If you encounter any issues or have questions, feel free to open an [issue](https://github.com/zerodarkio/websensor/issues) on GitHub.

---

[← Back to Home](https://github.com/zerodarkio/websensor/wiki)
