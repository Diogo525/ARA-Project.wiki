IPv4 Subnetworks

Here is the list of all subnetworks:

| P2P networks         | IPv4 Subnetwork Address | Broadcast Address   |
| :------------------: |:-----------------------:| :------------------:|
| Aveiro <-> EmpA1     | 10.0.128.0/30           | 10.0.128.3/30       |
| Aveiro <-> EmpB1     | 10.0.128.4/30           | 10.0.128.7/30       |
| Lisboa <-> Oeiras    | 10.0.128.8/30           | 10.0.128.11/30      |
| Oeiras <-> EmpC      | 10.0.128.16/30          | 10.0.128.19/30      |
| Ethernet Core        | 10.0.0.0/17             | 10.0.127.255/17     |
| netD1                | 192.168.1.0/25          | 192.168.1.255/25    |

| Vlans Oeiras         | IPv4 Subnetwork Address | Broadcast Address   |
| :------------------: |:-----------------------:| :------------------:|
| EmpA2                | 192.168.1.248/30        | 192.168.1.251/30    |
| EmpB2                | 192.168.1.252/30        | 192.168.1.255/30    |

| Corporates           | IPv4 Subnetwork Address | Broadcast Address   |
| :------------------: |:-----------------------:| :------------------:|
| Corporate Client A1  | 110.1.1.0/25            | 110.1.1.127/25      |
| Corporate Client A2  | 110.1.1.128/25          | 110.1.1.255/25      |
| Corporate Client B1  | 111.1.1.0/25            | 111.1.1.127/25      |
| Corporate Client B2  | 111.1.1.128/25          | 111.1.1.255/25      |
| Corporate Client C   | 112.1.1.0/24            | 112.1.1.255/24      |

| Datacenters          | IPv4 Subnetwork Address | Broadcast Address   |
| :------------------: |:-----------------------:| :------------------:|
| Datacenter Lisboa    | 10.2.128.0/17           | 10.2.128.255/17     |
| Datacenter Oeiras    | 10.2.0.0/18             | 10.2.63.255/18      |
| Datacenter Aveiro    | 10.2.64.0/18            | 10.2.127.255/18     |

| ISP PT1 (AS40000)    | IPv4 Subnetwork Address | Broadcast Address   |
| :------------------: |:-----------------------:| :------------------:|
| netL1                | 65.0.1.0/24             | 65.0.1.255/24       |

| ISP ES (AS20000)     | IPv4 Subnetwork Address | Broadcast Address   |
| :------------------: |:-----------------------:| :------------------:|
| netM1                | 190.100.1.0/24          | 190.100.1.255/24    |
| netM2                | 190.200.1.0/24          | 190.200.1.255/24    |

| External BGP peering links | IPv4 Subnetwork Address | Broadcast Address   |
| :------------------------: |:-----------------------:| :------------------:|
| Madrid <-> Lisboa2         | 5.4.4.0/30              | 5.4.4.3/30          |
| Madrid <-> Porto           | 5.4.4.4/30              | 5.4.4.7/30          |
| Lisboa1 <-> Lisboa2        | 5.4.4.8/30              | 5.4.4.11/30         |
| Lisboa1 <-> Madrid         | 5.4.4.12/30             | 5.4.4.15/30         |

| Internet Core        | IPv4 Subnetwork Address |
| :------------------: |:-----------------------:|
| Internet Core        | 2.2.2.0/24              |

| Routers              | IPv4 Loopback 0 Address |
| :------------------: |:-----------------------:|
| EmpB1                | 10.2.128.0/17           |
| Aveiro               | 10.2.0.0/18             |
| Lisboa2              | 10.2.64.0/18            | 
| Oeiras               | 10.2.128.0/17           |
| EmpA1                | 10.2.0.0/18             |
| Porto                | 10.2.64.0/18            | 
| EmpA2                | 10.2.128.0/17           |
| EmpB2                | 10.2.0.0/18             |
| EmpC                 | 10.2.64.0/18            | 

