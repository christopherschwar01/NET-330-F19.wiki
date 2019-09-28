
###     Setting DHCP Pools

**Example from lab
* Create a Pool for each of your FacStaff, Student, Lab1, and Lab2 VLANs
*     Default gateway is the router address for that VLAN (e.g. FacStaff, Student...)
*     Leave DNS at 0.0.0.0
*     Start IP address -the first IP that you want to assign (I suggest starting at 20,50, or 100)
*     Subnet Mask for that VLAN- get this correct!
*     Maximum Users - set this close to the requirements in your Subnet Table
*     TFTP leave at 0.0.0.0

**Working with serverPool**
* Change the Start Address of serverPool to 100 in the last octet
*     serverPool is the Default Pool and cannot be removed.
*     You will use this pool for VLAN 1 Management
* Assign IP helper addresses to VLANs
*     East-Core-Switch is the router for your VLANs. Remember - DHCP requests are broadcasts and cannot cross a router without help!
*     To get DHCP broadcasts from your user VLANs (100, 110, 130, 140), you need to tell the router to forward them to your DHCP server.
*     This is done with the "ip helper-address" vlan interface configuration
*         On East-Core-Switch, go into the interface configuration for FacStaff VLAN 100 (config t, interface vlan 100)
*         Use "ip helper-address" to provide the IP address of the DHCP server
*         Repeat steps for each user vlan
* Access DHCP server pool settings from Services tab.

###     Setting up IP Helper Address
IV. Configure DHCP Relay (Lab Example)

*     East-Core-Switch is the router for your VLANs. Remember - DHCP requests are broadcasts and cannot cross a router without help!
*     To get DHCP broadcasts from your user VLANs (100, 110, 130, 140), you need to tell the router to forward them to your DHCP server.
*     This is done with the "ip helper-address" vlan interface configuration
*         On East-Core-Switch, go into the interface configuration for FacStaff VLAN 100 (config t, interface vlan 100)
*         Use "ip helper-address" to provide the IP address of the DHCP server
*         Repeat steps for each user vlan
