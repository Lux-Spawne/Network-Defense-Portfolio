# Topology Overview

For day 1 today, I will be creating "Lux-Spawne Corp", a singular subnet.
This network will have:
- An ISR4331 router
- A 2960-24TT switch
- A Server-PT
- A PC-PT

# Initial Device Settings

| Device | Model | Interface | Address |
| :---: | :---: | :---: | :---: |
| Corp-R1 | 4331 | G0/0/0 | 10.10.10.1/24 |
| Corp-SW | 2960 | Fa0/1 (to R1), Fa0/2, Fa0/3 | N/A |
| Backup-Srv | Server-PT | Fa0 | 10.10.10.10/24, gateway 10.10.10.1; Services > TFTP *On* |
| Admin-PC | PC-PT | Fa0 | 10.10.10.20/24, gateway 10.10.10.1 |
