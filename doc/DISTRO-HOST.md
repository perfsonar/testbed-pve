# Mesh Host Build Notes

## Container

Build the same as the mesh host except:

 * 100 GB Disk
 * 512 MiB RAM
 
Network:
 * Bridge: `bridge_b`
 * IPv4: `163.253.37.188/27       GW 163.253.37.161`
 * IPv6: `2001:468:2620:31::28/64 GW 2001:468:2620:31::1`

DNS:
 * Domain: `ps.ns.internet2.edu`
 * Servers: `1.1.1.1,8.8.8.8`

Options:
 * Start at Boot: Yes


## Build

Do same bootstrap as mesh host.


Host ps-dev-distro
  #Hostname download.ps.ns.internet2.edu
  Hostname 163.253.37.188
  Port 48108
  User distro

