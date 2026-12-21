# Overview

This document will contain things such as:

•	What almost didn't work, and how I figured out the fix

•	Assumption I had going in that turned out to be wrong

•	If I explained this lesson to someone earlier in their journey, what would I tell them?

# GitHub learnings - Day 1
I initially had an interesting time in linking to files in other folders. In the main ``README.md`` file, I utilized the format ``[link title](folder-name/file-name.md)``. Thinking I could do this for linking the respective ``Day-1.md`` file in the topology file's ``README.md`` doc, I stubbornly thought that doing that format would work. When it didn't I then tried: ``[configs folder](Network-Defense-Portfolio/configs/Day-1.md)`` which also didn't work. A quick google searched informed me that the correct formatting is: ``[link title](../folder-name/file-name.md)``. After making this change, the link worked as initially intended. With that knowledge in mind, I noticed that my ``pre-router-configs-Day-1.png`` image was not loading in the topology ``README.md`` file and was linked as: ``[Pre-Configurations Day 1](topology/pre-router-configs-Day-1.png)``. Without the need to Google, I surmised that since the image is in the same folder (root) as the ``README.md`` I was trying to add it to, the correct format was: ``[link title](./file-name.md)``. After making that fix, the image loaded as intended.
