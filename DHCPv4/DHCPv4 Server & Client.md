# DHCPv4 Server and Client

**Notes on the functionality of DHCPv4 Server & Client; with PacketTracer Project (DHCP SetUp.pkt) attached.**

**In the practical demonstration, R1 (Router) has been configured as DHCPv4 server to provide IP addresses to both LAN1 and LAN2 (Clients) networks.**

#

Dynamic Host Configuration Protocol v4 (DHCPv4) saves administrators lot of time by assigning IPv4 addresses and other network configuration information (i.e, setting up leases) dynamically especially within large networks.

A dedicated DHCPv4 server is scalable and easy to manage; it is more suitable in large/enterprise networks. In a smaller network a **Cisco router** can be configured to provide DHCPv4 services without the need of a dedicated server.

The DHCPv4 server dynamically assigns or leases an IPv4 address from a pool of addresses. The addresses have a limited period of time chosen by the server, or until the client no longer needs the address. If the lease expires the client must ask for another address, typically will be reassigned the same address.

## Steps to obtain a lease
When clients (mostly end-devices) want to join a network they must undergo the following four-step process to obtain a lease:
 1. Client: DHCPDISCOVER (*The client searches for the IP address*).
 2. Server: DHCPOFFER (*The server offers the available address*).
 3. Client: DHCPREQUEST (*The client accepts the given address*).
 4. Server: DHCPACK (*The server acknowledges that the client accepted the address*).

## Steps to renew a lease
Before the lease expires, the client begins the following two-step process to renew the lease with the DHCPv4 Server:
 1. Client: DHCPREQUEST
 2. Server: DHCPACK