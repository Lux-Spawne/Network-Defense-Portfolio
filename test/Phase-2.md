# Overview
This file contains tests that I ran for the phase 2 portion of my project.

# Testing the Server
To see that TACACS+ access is working from the admin computer, I ran the command below.

```
ssh -l tacadmin 10.10.10.1
Tac26!
```
_Despite not having configured these login credentials on the router, since they were configured in the ``AAA-Srv``, it worked._

![Access Success via tacadmin Account](./images/phase-2-tacadmin-access-success.png)

I also wanted to be sure that if a wrong password was entered, that it would correctly deny access.

```
ssh -l tacadmin 10.10.10.1
randompassword
Tac26!
```

As expected, access was denied until the correct password was entered.

![Access Denied Wrong Password](./images/phase-2-tacacs-wrong-pass.png)

Out of curiosity, I wanted to see if the ``localadmin`` account would be able to log in, so I ran the commands below.

```
ssh -l localadmin 10.10.10.1
Local26!
```

Since the AAA-Srv's AAA service is **On**, I was not able to login with this username.

![Localadmin Login Fail](./images/phase-2-localadmin-login-fail.png)

## Testing the Fallback
I wanted to see if I could still remotely login to the centralized servers if for some reason AAA was turned off.

To do this, on the ``AAA-Srv`` I set the AAA service to **Off**.

![AAA Service Off](./images/phase-2-aaa-service-off.png)

I then ran the commands below:
```
ssh -l localadmin 10.10.10.1
Local26!
```

With the AAA service **Off**, I was now able to access Corp-R1 via the ``localadmin`` user.

![Localadmin Login Success](./images/phase-2-localadmin-login-success.png)

I then set the AAA-Srv AAA service back to **On**.

## RADIUS Testing
Lastly, I wanted to test out logging in after switching over to RADIUS. To do this, I first needed to go into ``Corp-R1`` and switch from TACACS+ to RADIUS using the commands below.

```
localadmin
Local26!
en
Class26!
conf t
aaa authentication login VTY-LOGIN group radius local
end
```

![Corp-R1 Radius Config](./images/phase-2-radius-local.png)

Then to test access, I ran the command below from the Admin-PC command prompt.

```
ssh -l radadmin 10.10.10.1
Rad26!
```

As expected, I was able to successfully access Corp-R1 via the ``radadmin`` user.

![Radadmin Login Success](./images/phase-2-radadmin-success.png)

To see whether or not ``tacadmin`` still worked, I then entered the command below.

```
ssh -l tacadmin 10.10.10.1
Tac26!
```

As expected, after switching to RADIUS, the tacadmin user no longer granted us access.

![Tacadmin Login Fail](./images/phase-2-tacadmin-fail.png)

# Back to TACACS+ with Accounting
After completing the tests above, I wanted to use TACACS+, as it offers full packet encryption. RADIUS on the other hand only encrypts the password in the access-request packet.

To do this, I ran the following commands.

```
conf t
aaa authentication login VTY-LOGIN group tacacs+ local
```

I also wanted to include accounting, so I ran the commands below.

```
aaa accounting exec default start-stop group tacacs+
end
```

![TACACS+ restored and Accounting Enabled](./images/phase-2-tacacs-and-accounting.png)

# Host-Based Firewall Testing

Admin-PC to Backup-Srv and AAA-Srv Ping Tests

| Device | Test Command | Result |
| :---: | :---: | :---: |
| Admin-PC | ping 10.10.10.10 | Successful |
| Admin-PC | ping 10.10.10.11 | Successful |

![Ping Test Before Firewall Config](./images/phase-2-ping-test-before-firewall.png)

I wanted to see a host-based firewall in action, specifically denying the ability to ping the Backup server from the Admin-PC. To do this, I configured the settings below within the Backup-Srv's firewall.

## Rule 1


Action: **Deny**

Protocol: **ICMP**

Remote IP: ``10.10.10.20``

Remote Wildcard Mask: ``0.0.0.0``

_(Hit **Add**)_


## Rule 2

Action: **Allow**

Protocol: **IP**

Remote IP: ``0.0.0.0``

Remote Wildcard Mask: ``255.255.255.255``

_(Hit **Add**)_


I then turned the firewall **On**.

![Backup-Srv Firewall Rules](./images/phase-2-backup-srv-firewall.png)

## Test
Now that the Backup-Srv's firewall is configured, I proceeded with the below tests.

| Device | Test Command | Result |
| :---: | :---: | :---: |
| Admin-PC | ping 10.10.10.10 | Failed |
| Admin-PC | ping 10.10.10.11 | Successful |

![Ping Test After Firewall Config](./images/phase-2-ping-test-after-firewall.png)

Out of curiosity, I wanted to see if accessing the backups was still possible from Corp-R1, as this would be important to still have access to in case of an emergency. I ran the commands below.

```
localadmin
Local26!
en
Class26!
copy run tftp
10.10.10.10
```
_(Hit enter)_

As we can see below, despite not being able to ping the Backup-Srv from the Admin-PC, I was still able to backup and access backups from the server.

![Corp-R1 Able to Backup to Backup-Srv](./images/day-2-backup-corp-r1-works.png)

_Testing of a host-based firewall on ``Backup-Srv`` is complete. As it's not the best option (alone) in terms of firewall protections (see [key findings](../key-findings.md#day-2-findings), I set the firewall to **Off** for now._
