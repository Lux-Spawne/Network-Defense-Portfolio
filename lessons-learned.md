# Overview

This document will contain things such as:

•	What almost didn't work, and how I figured out the fix

•	Assumption I had going in that turned out to be wrong

# GitHub Learnings - Phase 1
I initially had an interesting time in linking to files in other folders. In the main ``README.md`` file, I utilized the format ``[link title](folder-name/file-name.md)``. Thinking I could do this for linking the respective ``Day-1.md`` file in the topology file's ``README.md`` doc, I stubbornly thought that doing that format would work. When it didn't I then tried: ``[configs folder](Network-Defense-Portfolio/configs/Day-1.md)`` which also didn't work. A quick google searched informed me that the correct formatting is: ``[link title](../folder-name/file-name.md)``. After making this change, the link worked as initially intended. With that knowledge in mind, I noticed that my ``pre-router-configs-Day-1.png`` image was not loading in the topology ``README.md`` file and was linked as: ``[Pre-Configurations Day 1](topology/pre-router-configs-Day-1.png)``. Without the need to Google, I surmised that since the image is in the same folder (root) as the ``README.md`` I was trying to add it to, the correct format was: ``[link title](./file-name.md)``. After making that fix, the image loaded as intended.

# Server Host-Based Firewall Learnings - Phase 2
While trying to run a [phase 2 test](./test/Day-2.md#test), I was trying to show how the ``Admin-PC`` was able to ping the ``AAA-Srv``, but not the ``Backup-Srv`` due to me configuring a host-based firewall on the ``Backup-Srv`` that denied **ICMP** from the ``Admin-PC``. Despite having the [correct settings and rules applied](./test/images/day-2-backup-srv-firewall.png), I was still able to **ping** the ``Backup-Srv``, even though I was not supposed to. I first tried toggling the firewall **On** and **Off**, making sure to forward time a bit, before running the **ping** test again. No luck. I then clicked on **Rule 1** and then **Save**. I did the same for **Rule 2**. After that, I tried the **ping** test again, and it worked as it was initially expected to.

## GitHub Learnings - Phase 2
In hindsight, I should have made an ``images`` folder for each of the main folders sooner. Having these ``images`` folders cleans up the appearance of the files, making it easier for others to navigate the documents I have. As I had waited until the middle of inputting phase 2 of my project, I had a decent amount of file moving and fixing of broken links to go through before I could continue updating the project with new information/findings. 
