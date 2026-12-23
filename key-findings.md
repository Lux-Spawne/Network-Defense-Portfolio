# Overview

This document will contain notes on things I discovered during the course of my project.

# Phase 1 Findings

Out of curiosity, I decided to look into shortened router configuration commands, as well as commands (in general) that would have been useful during this phase 1 portion of my project.

One command that would have been useful (when showcasing the unauthorized account) was:
```
show run | include user
```

This would have made the rogue account stand out more and simpler in terms of grabbing a screenshot for evidence of it being present as well as after it was removed.

Some commands I already knew I could shorten, however there were some I was unaware of how to shorten, and for others I could have shortened them even more. A list of some handy ones I can keep in mind for next time is below.

reload
```
rel
```

enable secret
```
en sec
```

show run
```
sh run
```

show start
```
sh start
```

show run | include user
```
sh ru | i user
```

I also figured out on my own that I can in fact make the hyperlinks I create in files jump to where I want in another folder and file. For example, in my ``/test/Day-1.md``, I wanted to make a hyperlink to a section of my ``/configs/Day-1.md`` that it related to. I simply modified the end of the link I had created with ``Day-1.md#testing-telnet-for-remote-access`` and now the link jumps to the desired section for the reader's ease of use.

# Phase 2 Findings
While going through the [Backup-Srv firewall config tests](./test/Day-2.md#test), I found that instead of using **Add** (which I left in the test document as a learning experience example), I should have used the **Save** button. When I used the **Add** button, it added the rules into the table, but did not actually save them, which allowed me to still be able to ping the ``Backup-Srv`` from the ``Admin-PC`` even though it should not have.

Regarding using a [host-based firewall](./test/Day-2.md#test), it's not ideal (by iteself) as the firewall protected exactly one machine (``Backup-Srv``), but it did so even for traffic from the same switch, which no router ACL can see. Considering that there are more devices that need to be protected, using a router ACL would help in protecting many hosts. In a defense-in-depth approach, we would use both.
