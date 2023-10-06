# Frequently Asked Questions

The following are common questions on how to configure and setup a [Zerodark](https://www.zerodark.io/) sensor.

## Do I need Docker installed to setup a sensor?

Yes, you need Docker installed to run your own sensor. To install Docker, visit the [Docker Website](https://docs.docker.com/get-docker/) for instructions for your operating system.

## What type of configuration options are there?

- **Persistent Configuration**: By default sensors are ephemeral, requiring you to unadopt and readopt. You can make the configuration of a sensor persist via a configuration file by creating a Docker volume mount to the directory: `/websensor/mount`. This can be done via: `-v /full-path-to-save-configuration:/websensor/mount`.
  
- **Listening Port**: Setting the port(s) your sensor listens on can be done via the Docker flag `-p`. The sensor exposes both HTTP and HTTPS (with a self-signed certificate). This can be done via `-p 8888:80 -p 8443:443`.
  
- **Custom Server Header**: This sets the header that the server responds with like `apache`. This can be done by setting an environment variable called `SERVER_HEADER`. This can be done via `-e SERVER_HEADER="My New Server"`.
  
- **Custom SSL Certificate**: You can replace the self-signed SSL certificate by using a Docker volume mount to the directory: `/websensor/ssl`. This can be done via `-v /Users/bob/ssl:/websensor/ssl`.
  
- **Docker Logging Option**: Docker logs can lead to the disk being full. To address this, you can restrict your logs size by using: `--log-opt max-size=10m --log-opt max-file=3`.

## Can I build a sensor using a pre-made container image?

Yes, you can use our pre-made container image on [Docker Hub](https://hub.docker.com/r/zerodarkio/websensor) to get a sensor up and running with ease. You can use the following command to pull down this image: `sudo docker pull zerodarkio/websensor:beta`.

## How can I build a container image from source?

You can find the source code for our sensor on our [Github](https://github.com/zerodarkio/websensor) page. To build from source, you can follow these commands:

- `git clone https://github.com/zerodarkio/websensor`
- `cd websensor`
- `sudo docker build --no-cache -t websensor .`

## I've got my container image, how do I run it?

Now that you have the image, you can run it using the following command, please note that you can modify this with the various configuration options: 

`sudo docker run --log-opt max-size=10m --log-opt max-file=3 -d -e SERVER_HEADER="apache" -v /root/sensor_config/:/websensor/mount -p 8888:80 -p 8443:443 websensor`

---

[← Back to Home](https://github.com/yourusername/Zerodark-Web-Sensor/wiki) | [← Customization Guide](https://github.com/yourusername/Zerodark-Web-Sensor/wiki/Customization-Guide)

