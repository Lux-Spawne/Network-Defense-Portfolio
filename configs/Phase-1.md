# Topology Overview

For phase 1 today, I will be creating "Lux-Spawne Corp", a singular subnet.
This network will have:
- An ISR4331 router
- A 2960-24TT switch
- A Server-PT
- A PC-PT

# Initial Device Settings

| Device | Model | Interface | Address |
| :---: | :---: | :---: | :---: |
| Corp-R1 | 4331 | G0/0/0 | 10.10.10.1/24 |
| Corp-SW | 2960 | Fa0/1 (to R1), Fa0/2, Fa0/3 | N/A |
| Backup-Srv | Server-PT | Fa0 | 10.10.10.10/24, gateway 10.10.10.1; Services > TFTP *On* |
| Admin-PC | PC-PT | Fa0 | 10.10.10.20/24, gateway 10.10.10.1 |

# Initial Router Configurations
Below are the initial configuration commands I ran on Corp-R1.
```
en
conf t
ho Corp-R1
enable secret Class26!
banner motd # Authorized Access Only! #
int g0/0/0
ip add 10.10.10.1 255.255.255.0
no shut
end
copy run start
```
You can find a screenshot of the above configurations [here](./images/phase-1-router-configs-initial.png).

# Admin-PC Configuration
I applied a static IP address to the Admin-PC: an ipv4 10.10.10.20 with a subnet mask of 255.255.255.0

The default gateway (Corp-R1) was set as 10.10.10.1

I also changed the display name to "Admin-PC".
Below is a screenshot of these configurations.

![Phase 1 Admin-PC Configs](./images/phase-1-admin-pc-config.png)

# Backup-Srv Configurations
I applied a static IP address to the Backup-Srv: an ipv4 10.10.10.10 with a subnet mask of 255.255.255.0

The default gateway (Corp-R1) was set as 10.10.10.1

I set the display name to Backup-Srv and I also went into the services to turn TFTP *on*.
Below are screenshots of these configurations.

![Phase 1 Backup-Srv Configs](./images/phase-1-backup-srv-config.png)
![Phase 1 Backup-Srv TFTP Service](./images/phase-1-backup-srv-tftp.png)

# Corp-R1 Baseline Backup
The goal here is to make a backup of the approved baseline for the Corp-R1 router. This is so that I can run tests (found here: [test](../test/Day-1.md) that may affect the startup-config worry free, so that in the event of unwanted changes (or wanting to return back to the baseline), I can do so.

The commands I ran via Corp-R1:
```
en
Class26!
copy start tftp
10.10.10.10
Corp-R1-baseline.cfg
```

Below is a screenshot of these commands being run.

![Corp-R1 Baseline Backup](./images/phase-1-router-baseline-backup.png)

We can now see the baseline backup file in the Backup-Srv TFTP list of files.

![Baseline Backup File](./images/phase-1-baseline-file.png)

# SSH for Remote Access Configuration

After seeing how telnet payloads are not encrypted (see the [phase 2 test file](../test/Phase-1.md#testing-telnet-for-remote-access)), allowing for us to see the login details in plaintext, I decided to configure SSH on Corp-R1.

```
en
Class26!
conf t
ip domain-name luxspawnecorp.local
crypto key generate rsa
2048
ip ssh version 2
line vty 0 4
transport input ssh
end
```

![SSH Configured](./images/phase-1-ssh-configured.png)


_**This completes phase 1 configurations**_
