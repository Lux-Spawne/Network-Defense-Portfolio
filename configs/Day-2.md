# Topology Overview

For day 2 today, I will be adding a staff LAN as well as a AAA server and a RADIUS server.
The new device additions to day 1:
- 2 Server-PT
- A 2960-24TT switch
- A PC-PT

# Initial Device Settings

| Device | Model | Connects to | Address |
| :---: | :---: | :---: | :---: |
| AAA-Srv | Server-PT | Corp-SW Fa0/4 | 10.10.10.11/24, gateway 10.10.10.1 |
| RADIUS-Srv | Server-PT | Corp-SW Fa0/5 | 10.10.10.12/24, gateway 10.10.10.1 |
| Staff-SW | 2960-24TT | Corp-R1 G0/0/1 to Fa0/1 | N/A |
| Staff-PC | PC-PT | Staff-SW Fa0/2 | 10.10.20.10/24, gateway 10.10.20.1 |

<!--# Initial Router Configurations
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
You can find a screenshot of the above configurations [here](./day-1-router-configs-initial.png).

# Admin-PC Configuration
I applied a static IP address to the Admin-PC: an ipv4 10.10.10.20 with a subnet mask of 255.255.255.0

The default gateway (Corp-R1) was set as 10.10.10.1

I also changed the display name to "Admin-PC".
Below is a screenshot of these configurations.

![Day 1 Admin-PC Configs](./day-2-admin-pc-config.png)

# Backup-Srv Configurations
I applied a static IP address to the Backup-Srv: an ipv4 10.10.10.10 with a subnet mask of 255.255.255.0

The default gateway (Corp-R1) was set as 10.10.10.1

I set the display name to Backup-Srv and I also went into the services to turn TFTP *on*.
Below are screenshots of these configurations.

![Day 1 Backup-Srv Configs](./day-1-backup-srv-config.png)
![Day 1 Backup-Srv TFTP Service](./day-1-backup-srv-tftp.png)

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

![Corp-R1 Baseline Backup](./day-1-router-baseline-backup.png)

We can now see the baseline backup file in the Backup-Srv TFTP list of files.

![Baseline Backup File](./day-1-baseline-file.png)
-->
