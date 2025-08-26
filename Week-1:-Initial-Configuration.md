## Summary:

This course uses the ProxMox portal in order to manage a network of virtual machines, The first week consisted mainly of accessing these machines through the portal and making initial configurations to the machines to tailor them to the individual students assigned IPs.

## Assignments:

### Pre-Lab 1

Pre-Lab 1 mainly consisted of accessing the ProxMox Suite and accessing the machines, snapshots were also taken of the machines unconfigured, original states.

### Lab 1

Lab 1 mainly consisted of configuring the virtual machine network to be usable via the students assigned IP address and the class WAN. The process of achieving the configuration involved the reconfiguring of the firewall VMs IPs and the creation of a new local admin on the workstation VM.

## Research References:

- [Digital Citizen](https://www.digitalcitizen.life/change-ip-address-windows/): This source provided valuable information on how to set an IPv4 address for an ethernet adapter, while it did not provide the exact fix I was looking for it pointed me well in the direction of what I needed to do and provided enough insight for me to figure it out.
- [GeekForGeeks](https://www.geeksforgeeks.org/techtips/how-to-use-the-tracert-traceroute-command-in-windows/): This source provided insight on the syntax of the `tracert` command.
- [pfsense](https://www.pfsense.org/our-services/): This source provides information on the functions and mission statement of the pfsense software.

## Important concepts and tools:

- ProxMox: ProxMox provides a suite of tools for virtualization as well as other functions which helps to enhance server management.

- ViewPortal: Viewportal allows the networks of VMs, which would otherwise be inaccessible, to be access remotely via a simulated VM run on the Champlain server.

- PFSense: PFSence is a firewall and router software made to provide a robust network security and management.

## Important URLs:

ProxMox: https://prox01.cyber.local

ViewPortal: https://viewportal.champlain.edu/portal/webclient/#/desktop