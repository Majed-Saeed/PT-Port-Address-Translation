# Packet Tracer – Configuring Port Address Translation (PAT)

## About this Lab
This project demonstrates my ability to configure and troubleshoot Port Address Translation (PAT) in Cisco Packet Tracer.  
It includes NAT pool overload and PAT using a single public IP address.

## Skills Shown
- Cisco IOS configuration
- NAT and PAT setup
- Static routing
- Network verification and troubleshooting

## Lab Objectives
1. Build and configure the network topology.
2. Configure NAT pool overload for multiple hosts.
3. Configure PAT using the interface IP.
4. Verify translations with `show ip nat translations` and `show ip nat statistics`.

## Addressing Table

| Device  | Interface | IP Address      | Subnet Mask       | Default Gateway |
|---------|-----------|-----------------|-------------------|-----------------|
| Gateway | G0/1      | 192.168.1.1     | 255.255.255.0     | N/A             |
| Gateway | S0/0/1    | 209.165.201.18  | 255.255.255.252   | N/A             |
| ISP     | S0/0/0    | 209.165.201.17  | 255.255.255.252   | N/A             |
| ISP     | Lo0       | 192.31.7.1      | 255.255.255.255   | N/A             |
| PC-A    | NIC       | 192.168.1.20    | 255.255.255.0     | 192.168.1.1     |
| PC-B    | NIC       | 192.168.1.21    | 255.255.255.0     | 192.168.1.1     |
| PC-C    | NIC       | 192.168.1.22    | 255.255.255.0     | 192.168.1.1     |

## Files
- `PAT-Config.pkt` → Cisco Packet Tracer lab file
- `README.md` → Documentation
