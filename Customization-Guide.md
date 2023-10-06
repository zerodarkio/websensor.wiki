# Customization Guide

[Zerodark](https://www.zerodark.io/) Web Sensor offers a variety of customization options to tailor the honeypot according to your requirements. This guide explores how you can change server headers, utilize your own SSL certificates, and manage logging for better insights.

## Changing Server Header

You can customize the server header returned by passing the `SERVER_HEADER` environment variable when executing the Docker container:

```bash
docker run -e SERVER_HEADER="bobs server" -v /Users/bob/mount:/websensor/mount -p 8888:80 websensor
```

Resulting Server Header:

```plaintext
HTTP/1.1 200 OK
Date: Thu, 20 Oct 2022 10:30:58 GMT	
Content-Type: text/html; charset=utf-8
Content-Length: 14
Connection: keep-alive
Server: bobs server
```

## SSL Certificate

By default, the sensor generates a self-signed certificate. To use your own certificate:

1. Combine your certificate and private key into a file named `server.pem`.
2. Place `server.pem` in `/websensor/ssl`.
3. Utilize a Docker volume mount `-v` to use it:

```bash
docker run -v /Users/bob/mount:/websensor/mount -v /Users/bob/ssl:/websensor/ssl -p 8888:80 -p 8443:443 websensor
```

## Logging

Docker logs can lead to the disk being full, to address this we can set restrict our logs size by using the arguments `--log-opt max-size=10m --log-opt max-file=3`.

```bash
docker run -d --log-opt max-size=10m --log-opt max-file=3 -v /Users/bob/mount:/websensor/mount -v /Users/bob/ssl:/websensor/ssl -p 8888:80 -p 8443:443 websensor
```
## Customization via Zerodark Platform

The [Zerodark platform](https://www.zerodark.io/) significantly enhances the customization capabilities of the Zerodark Web Sensor. It provides a user-friendly interface to tailor the responses sent for a particular URL, allowing for a more targeted and insightful data capture. 

Here are the key customization features available through the Zerodark platform:

### Customize Responses

- **Headers**: Customize the headers in the HTTP response to emulate different server behaviors or to meet specific testing requirements.
- **Response Codes**: Modify the HTTP response codes to mimic various server responses and analyze the behavior of incoming requests.
- **Content Type**: Adjust the Content Type header to simulate different file types and observe how the requester interacts with various content types.
- **Redirects**: Set up URL redirects to observe how the requester follows the redirection and interacts with the destination URL.

![Customized Honeypot Responses](https://www.zerodark.io/img/customizable-responses.png)

### Filter Traffic

- **Ignore Specific IPs**: Filter out traffic from certain IP addresses that do not contribute valuable data to your threat intelligence feed.
- **Ignore URL Paths**: Exclude specific URL paths from being captured to focus on the data that is most relevant to your analysis.

These customization options allow for a more refined control over the data being captured, ensuring that the intelligence gathered is pertinent and actionable. By utilizing the Zerodark platform, you can tailor the honeypot to better meet your security and intelligence objectives, making your threat intel feed more precise and informative.


## Support

If you have any queries or encounter issues with customization, feel free to open an [issue](https://github.com/zerodarkio/websensor/issues) on GitHub.

---

[← Back to Home](https://github.com/zerodarkio/websensor/wiki) | [← Installation Guide](https://github.com/zerodarkio/websensor/wiki/Installation-Guide)
```