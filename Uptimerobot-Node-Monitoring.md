# Uptimerobot Node Monitoring

You can monitor your own node by setting up the Uptimerobot.com service.

1. Go to [Uptimerobot.com](https://uptimerobot.com/) and set up an account

2. Add a new monitor

![Add](https://i.imgur.com/sRgQc4T.png)

3. Enter the following information:

Name | Value
-----|------
Monitor Type | Port
Friendly Name | Nano Node
IP (or URL or Host) | *Your Node IP*
Port | Custom Port
Custom Port | 7075
Monitoring Interval | 5 Minutes

4. Go to [My Settings](https://uptimerobot.com/dashboard#mySettings) on top of the page

5. On the bottom right at *Monitor-Specific API Keys* choose the created monitor and copy the API key

6. Now paste it in the `config.php` so you get something like:
```
$uptimerobotApiKey = 'm123456789-f833c1a5126ceb216c012345';
```
Don't forget to delete the leading slashes!