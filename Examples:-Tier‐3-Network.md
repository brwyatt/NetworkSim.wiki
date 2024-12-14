File: [`./examples/Tier3Network.nsj`](https://raw.githubusercontent.com/brwyatt/NetworkSim/refs/heads/main/examples/Tier3Network.nsj)

Creates a Core switch, 1 Aggregation switches connected to the core, 4 Access switches split between the Aggregation switches, a DHCP server (connected to an Aggregation switch with increased bandwidth), and 50 clients randomly connected to the Access switches.

Simplified ASCII diagram:
```
              Core
              /  \
         -----    ------
        |               |
      Agg0 - DHCP     Agg2
      /  \            /  \
  Acc0    Acc2    Acc3    Acc4
 / | \   / | \   / | \   / | \
A  B  C D  E  F G  H  I J  K  L
```

Screenshot:
![Screenshot](https://github.com/user-attachments/assets/951f6a08-2709-41d8-9381-a1a8a7d9e768)

