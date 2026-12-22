# Overview
This file contains tests that I ran for the day 2 portion of my project.

# Testing the Server
To see that TACACS+ access is working from the admin computer, I ran the command below.

```
ssh -l tacadmin 10.10.10.1
Tac26!
```
_Despite not having configured these login credentials on the router, since they were configured in the ``AAA-Srv``, it worked._

![Access Success via tacadmin Account](./images/day-2-tacadmin-access-success.png)

I also wanted to be sure that if a wrong password was entered, that it would correctly deny access.

```
ssh -l tacadmin 10.10.10.1
localadmin
Tac26!
```

As expected, access was denied until the correct password was entered.

![Access Denied Wrong Password](./images/day-2-tacacs-wrong-pass.png)
