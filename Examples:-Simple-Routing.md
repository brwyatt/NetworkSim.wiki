File: [`./examples/SimpleRouting.nsj`](https://raw.githubusercontent.com/brwyatt/NetworkSim/refs/heads/main/examples/SimpleRouting.nsj)

Contains two networks connected with a router. Each network has a switch, a DHCP server, and 4 clients. The router will route packets between the two networks.

Simplified ASCII diagram:
```
         Router
        /      \
     SW0        SW2
    / | \      / | \
DHCP  A0 A2  B1 B2  DHCP
```

Screenshot:
![Screenshot 2024-12-14 09 38 35](https://github.com/user-attachments/assets/1e7266b5-fb69-49a4-9302-98cae8aab8c9)