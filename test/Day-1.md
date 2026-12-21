# Overview
This document contains tests I ran for the Day 1 network.

# Connectivity Test
To ensure basic connectivity of the devices, I pinged both Corp-R1 and the Backup-Srv from the Admin-PC

| Device | Test | Result |
| :---: | :---: | :---: |
| Admin-PC | 10.10.10.1 | Success |
| Admin-PC | 10.10.10.10 | Success |

Below is a screenshot of the successful pings from Admin-PC to Corp-R1 and the Backup-Srv

![Admin-PC Pings](./day-1-admin-pc-pings.png)

# Configuration Management on a Router Tests

First, before running any test, I took a look at the ``startup-config`` files on Corp-R1 to get a sense of my approved baseline.

To do this, I ran:
```
en
Class26!
show start
```

Below I have attached images of the output:

![Corp-R1 Startup Config](./day-1-start-config1.png)
![Corp-R1 Startup Config pt2](./day-1-start-config2.png)
![Corp-R1 Startup Config pt2](./day-1-start-config3.png)
