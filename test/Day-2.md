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
randompassword
Tac26!
```

As expected, access was denied until the correct password was entered.

![Access Denied Wrong Password](./images/day-2-tacacs-wrong-pass.png)

Out of curiosity, I wanted to see if the ``localadmin`` account would be able to log in, so I ran the commands below.

```
ssh -l localadmin 10.10.10.1
Local26!
```

Since the AAA-Srv's AAA service is **On**, I was not able to login with this username.

![Localadmin Login Fail](./images/day-2-localadmin-login-fail.png)

## Testing the Fallback
I wanted to see if I could still remotely login to the centralized servers if for some reason AAA was turned off.

To do this, on the ``AAA-Srv`` I set the AAA service to **Off**.

![AAA Service Off](./images/day-2-aaa-service-off.png)

I then ran the commands below:
```
ssh -l localadmin 10.10.10.1
Local26!
```

With the AAA service **Off**, I was now able to access Corp-R1 via the ``localadmin`` user.

![Localadmin Login Success](./images/day-2-localadmin-login-success.png)
