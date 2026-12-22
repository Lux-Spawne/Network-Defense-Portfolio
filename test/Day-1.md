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

# Simulating Drift

To simulate drift, I ran the below commands (these are unauthorized changes)
```
conf t
username hacker privilege 15 secret Gotcha1!
no banner motd
end
```
![Drift Creation](./day-1-drift-creation.png)

To detect the drift, I compared the current configuration with the baseline configuration using the commands below.

Current
```
show run
```

Notice that the hacker username shows up in the running configuration. I also noticed that there was no banner motd in the running config. 
![Hacker User Present](./day-1-hacker-user-present.png)

Baseline
```
show start
```

Notice that the banner motd is still present in the startup configuration. I also noticed that the hacker username was nowhere to be found in the startup config.
![Banner MOTD Present](./day-1-start-banner-present.png)
