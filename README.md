# Enterprise Network Infrastructure & Security

A segmented network for a company with four departments (Administration, IT, Finance and Guest Wi-Fi), built in Cisco Packet Tracer.

## What I configured

- VLANs and 802.1Q trunking
- Inter-VLAN routing (router-on-a-stick)
- DHCP for each department and static addresses for servers
- WPA2 Guest Wi-Fi
- Extended ACLs to isolate guests and protect Finance
- Port security, with unused ports shut down

**Devices:** 1 × 2911 router, 2 × 2960 switches, 1 access point, PCs, a laptop and servers.

## Addressing

| VLAN | Department | Network | Gateway |
|------|------------|---------|---------|
| 10 | Administration | 192.168.10.0/24 | 192.168.10.1 |
| 20 | IT | 192.168.20.0/24 | 192.168.20.1 |
| 30 | Finance | 192.168.30.0/24 | 192.168.30.1 |
| 40 | Guest Wi-Fi | 192.168.40.0/24 | 192.168.40.1 |
| 99 | Native / Management | 192.168.99.0/24 | 192.168.99.1 |

## Security policy

| From | Allowed | Blocked |
|------|---------|---------|
| Administration | Admin, IT, Internet | Finance |
| IT | Admin, Finance, IT, Internet | Guest |
| Finance | Finance, IT, Internet | Admin, Guest |
| Guest Wi-Fi | Own gateway, Internet | Admin, IT, Finance |

## Troubleshooting

I investigated and fixed nine faults:

1. PC assigned to the Finance VLAN
2. Access port left in VLAN 1
3. Wrong gateway on the Finance server
4. Wrong subnet mask and gateway on a PC
5. Guest VLAN missing from a trunk
6. Router interface shut down
7. Wrong 802.1Q encapsulation
8. ACL applied in the wrong direction
9. Native VLAN mismatch

Full details and screenshots are in the [troubleshooting log](Network_Troubleshooting_Log_Completed.docx).

## Skills demonstrated

Network segmentation, routing and switching, access control, fault diagnosis and technical documentation.

## Author

**Dimpho Natasha Phutheho**
[LinkedIn](https://linkedin.com/in/dimpho-phutheho-b06a31302) · [GitHub](https://github.com/NatashaDimp)

