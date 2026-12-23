# Overview
This document contains tests I ran for the phase 1 network.

# Connectivity Test
To ensure basic connectivity of the devices, I pinged both Corp-R1 and the Backup-Srv from the Admin-PC

| Device | Test | Result |
| :---: | :---: | :---: |
| Admin-PC | 10.10.10.1 | Success |
| Admin-PC | 10.10.10.10 | Success |

Below is a screenshot of the successful pings from Admin-PC to Corp-R1 and the Backup-Srv

![Admin-PC Pings](./images/phase-1-admin-pc-pings.png)

# Configuration Management on a Router Tests

First, before running any test, I took a look at the ``startup-config`` files on Corp-R1 to get a sense of my approved baseline.

To do this, I ran:
```
en
Class26!
show start
```

Below I have attached images of the output:

![Corp-R1 Startup Config](./images/phase-1-start-config1.png)
![Corp-R1 Startup Config pt2](./images/phase-1-start-config2.png)
![Corp-R1 Startup Config pt2](./images/phase-1-start-config3.png)

# Simulating Drift

To simulate drift, I ran the below commands (these are unauthorized changes)
```
conf t
username hacker privilege 15 secret Gotcha1!
no banner motd
end
```
![Drift Creation](./images/phase-1-drift-creation.png)

To detect the drift, I compared the current configuration with the baseline configuration using the commands below.

Current
```
show run
```

Notice that the hacker username shows up in the running configuration. I also noticed that there was no banner motd in the running config. 
![Hacker User Present](./images/phase-1-hacker-user-present.png)

Baseline
```
show start
```

Notice that the banner motd is still present in the startup configuration. I also noticed that the hacker username was nowhere to be found in the startup config.
![Banner MOTD Present](./images/phase-1-start-banner-present.png)

# Baseline Restoration

In the event of an unauthorized user like in this scenario, we can reload the router to restore back to baseline.

```
reload
n
```
(Hit enter)

After the reboot

```
en
Class26!
```

Notice that the banner motd greets us as we log in again, just as it did before the drift occurred.
![Banner MOTD Back](./images/phase-1-baseline-banner.png)

```
show run
```

Notice that like before, the hacker username is now gone from the running config.
![No More Hacker User](./images/phase-1-no-hacker.png)

# Recovering From the Backup

Disasters happen. In this scenario, the configuration was erased.

```
erase start
```
_(Hit enter)_

```
reload
n
```
_(Hit enter)_

After the reboot

```
n
```

As we can see, the router has no configurations: no banner motd, no password needed to enter privileged exec mode.
![Router Configs Gone](./images/phase-1-erased-router-config.png)

To recover from the backup, I had to give ``G0/0/0`` its address back so that it could reach the backup server.

```
en
conf t
int g0/0/0
ip add 10.10.10.1 255.255.255.0
no shut
```

![Router Interface Address Config](./images/phase-1-router-int-config-restored.png)

I then had to copy the baseline file I created earlier to the router's startup configuration.

```
end
copy tftp start
10.10.10.10
Corp-R1-baseline.cfg
```
_(Hit enter)_

Here we can see that the copying of the baseline configuration from the tftp server to the router was successful
![Baseline Copied to Router](./images/phase-1-baseline-copied.png)

```
reload
n
```
_(Hit enter)_

Below, we now see the banner motd and that a password had to be entered to access privileged exec mode.
![Reload with Baseline Restored](./images/phase-1-reload-successful.png)

# Testing Telnet for Remote Access
I wanted to see what Telnet would look like with a local user. To set this up, I ran the commands below on Corp-R1.

```
en
Class26!
conf t
user admin sec Adm1n26!
line vty 0 4
login local
transport input telnet
end
```

![Configuring Telnet](./images/phase-1-telnet-config.png)

I then switched from ``Realtime`` to ``Simulation`` mode and edited filters to show only Telnet.
From the Admin-PC's command prompt, I entered the commands below.

```
telnet 10.10.10.1
admin
Adm1n26!
```

![Connecting via Telnet](./images/phase-1-telnet-connection.png)

Looking at the packets and piecing them together, I can see both the username and password in plaintext (each letter was listed individually in their own telnet packet). I have pieced the username below for viewing. While I could do the same for the password, I believe showing the username in plaintext is sufficient to show that the telnet payload is **not** encrypted.

Username in Plaintext

![Username in Plaintext](./images/phase-1-username-in-plaintext-pt1.png)

![Username in Plaintext](./images/phase-1-username-in-plaintext-pt2.png)

![Username in Plaintext](./images/phase-1-username-in-plaintext-pt3.png)

![Username in Plaintext](./images/phase-1-username-in-plaintext-pt4.png)

![Username in Plaintext](./images/phase-1-username-in-plaintext-pt5.png)

As Telnet is not the safe option for remote access, I switched to SSH after completion of this test (see the [day 1 config file](../configs/Phase-1.md))

# Testing the Newly Configured SSH 
I wanted to see how the SSH payloads compared to that of Telnet. 

I switched from ``Realtime`` to ``Simulation`` mode and edited filters to show only SSH.
From the Admin-PC's command prompt, I entered the commands below.

```
ssh -l admin 10.10.10.1
Adm1n26!
```

![SSH Access to Corp-R1](./images/phase-1-ssh-access-success.png)

The expected result of encrypted payloads is seen below (each packet looked like this, so to save space I've only included the one image below).

![SSH Payload](./images/phase-1-ssh-payload.png)

To show that telnet is no longer allowed, see below for an image showing that telnet access is now refused.

![Telnet Denied](./images/phase-1-telnet-refused.png)


_**This concludes the test for phase 1**_
