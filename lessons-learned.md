# Overview

This document will contain things such as:

•	What almost didn't work, and how I figured out the fix

•	Assumption I had going in that turned out to be wrong

•	If I explained this lesson to someone earlier in their journey, what would I tell them?

# GitHub learnings
I initially had an interesting time in linking to files in other folders. In the main ``README.md`` file, I utilized the format ``[link title](folder-name/file-name.md)``. Thinking I could do this for linking the respective ``Day-1.md`` file in the topology file's ``README.md`` doc, I stubbornly thought that doing that format would work. When it didn't I then tried: ``[configs folder](Network-Defense-Portfolio/configs/Day-1.md)`` which also didn't work. A quick google searched informed me that the correct formatting is: ``[link title](../folder-name/file-name.md)``. After making this change, the link worked as initially intended.
