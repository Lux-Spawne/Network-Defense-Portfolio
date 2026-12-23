# Topology Overview

For phase 2 today, I will be adding a staff LAN as well as a AAA server and a RADIUS server.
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
Looking at the [phase 2 topology](../topology/Phase-2.md) we can see that the link lights between the Staff-SW and Corp-R1 are down (red). To remedy this, I ran the below commands (or at least once I fixed the typo I did).

```
en
Class26!
conf t
int g0/0/1
ip add 10.10.20.1 255.255.255.0
no shut
end
```

![Corp-R1 Staff LAN Side](./images/phase-2-staff-lan-connected.png)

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

![AAA-Srv Configured](./images/phase-2-aaa-srv-config.png)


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

![RADIUS-Srv Configured](./images/phase-2-rad-srv-config.png)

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

### Corp-R1 Commands Troubleshooting

When I ran the ``radius-server host 10.10.10.12`` command, I got an error ``% Invalid input detected at '^' marker.``.

![Error](./images/phase-2-command-error.png)

I tried ``radius?`` and got the message ``% Unrecognized command``. Based on something I recalled from class, I tried running aaa new-model as it was mentioned that radius-server won't work until aaa is turned on via the aaa new-model command.  

```
aaa new-model
radius-server host 10.10.10.12
```
When I ran the ``radius-server host 10.10.10.12`` command, I got the error above again: ``% Invalid input detected at '^' marker.``.

I tried ``radius?`` and it simply output ``radius``, which told me that there was a radius command, but in a different format than I was familiar with.

Learning from yesterday on the importance of remembering that in the real world, time is valuable, I did a quick google search to see what the issue could be.
I found that the radius-server command was deprecated. Using the configuration below, I was finally able to set up the TACACS+ and RADIUS servers:

```
username localadmin secret Local26!
tacacs-server host 10.10.10.11
tacacs-server key tacacspa55
aaa new-model
aaa authentication login default local
aaa authentication login VTY-LOGIN group tacacs+ local
line vty 0 4 
login authentication VTY-LOGIN
radius server host 
address ipv4 10.10.10.12
key radiuspa55
```

![Error and the Fixed Commands](./images/phase-2-corp-r1-troubleshooting-and-fix.png)

# Setting up a Standard ACL and VTY Access-Class

