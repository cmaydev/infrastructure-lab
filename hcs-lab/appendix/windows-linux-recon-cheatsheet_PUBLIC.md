# Windows and Linux connectivity reference

Historical lab reference for comparing networking troubleshooting commands. These commands are examples; their execution is not independently verified here. Restrict discovery to networks you are authorized to administer.

## Neighbor and ARP tables

- Linux: `ip neigh`, `ip neigh show nud reachable`
- Windows: `Get-NetNeighbor`, `Get-NetNeighbor -AddressFamily IPv4`, `arp -a`

## Reachability

- Linux: `ping -c 1 192.0.2.1`
- Windows: `Test-Connection 192.0.2.1 -Count 1`

## TCP port reachability

- Linux: `nc -zv 192.0.2.1 22`
- Windows: `Test-NetConnection 192.0.2.1 -Port 22`

## DNS resolution

- Linux: `dig example.com`, `getent hosts example.com`
- Windows: `Resolve-DnsName example.com`, `nslookup example.com`

## Interfaces and addresses

- Linux: `ip addr`, `ip -4 addr`
- Windows: `Get-NetIPAddress`, `Get-NetIPAddress -AddressFamily IPv4`

The addresses are documentation examples. Substitute an authorized lab target for actual testing. The earlier reference has been preserved in Git history.
