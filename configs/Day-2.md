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

# Setting Up Staff LAN Connectivity
Looking at the [day 2 topology](../topology/Day-2.md) we can see that the link lights between the Staff-SW and Corp-R1 are down (red). To remedy this, I ran the below commands (or at least once I fixed the typo I did).

```
en
Class26!
conf t
int g0/0/1
ip add 10.10.20.1 255.255.255.0
no shut
end
```

![Corp-R1 Staff LAN Side](./day-2-staff-lan-connected.png)

# Setting Up Login Centralization with TACACS+ and RADIUS

## AAA-Srv
First, after setting up the IP address for the AAA-Srv, I set the AAA service to ``On`` and then added in the following ``Network Configuration`` settings below.

Client Name: ``Corp-R1``
Client IP: ``10.10.10.1``
Secret: ``tacacspa55``
Server Type: ``Tacacs``

And then clicked **Add**.

In the ``User Setup`` settings, I entered the following:

Username: ``tacadmin``
Password: ``Tac26!``

And then clicked **Add**.

![AAA-Srv Configured](./day-2-aaa-srv-config.png)


## RADIUS-Srv
Then, after setting up the IP address for the RADIUS-Srv, I set the AAA service to ``On`` and then added in the following ``Network Configuration`` settings below.

Client Name: ``Corp-R1``
Client IP: ``10.10.10.1``
Secret: ``radiuspa55``
Server Type: ``Radius``

And then clicked **Add**.

In the ``User Setup`` settings, I entered the following:

Username: ``radadmin``
Password: ``Rad26!``

And then clicked **Add**.

![RADIUS-Srv Configured](./day-2-rad-srv-config.png)

## Corp-R1
On Corp-R1, I then ran the commands below.

```
en
Class26!
conf t
username localadmin secret Local26!
tacacs-server host 10.10.10.11
tacacs-server key tacacspa55
radius-server host 10.10.10.12
```

When I ran the ``radius-server host 10.10.10.12`` command, I got an error ``% Invalid input detected at '^' marker.``.

![Error](./day-2-command-error.png)


