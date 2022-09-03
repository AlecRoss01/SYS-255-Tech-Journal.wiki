* Must initially connect the firewall to both the LAN network and WAN network
* Then must use firewall cmd to set each of the connections to the correct ip address and interfaces
* Then boot workstation and rename computer and create a new admin profile under your own name
* With new admin adjust network settings so that the workstations ip, default gateway and subnet mask are setup properly
* once all that is setup, navigate to pfsense via a webrowser and set hostname, the domain name, the primary DNS and allow private networks
* if everything works properly, whoami, hostname, ping -n google.com should all work and return proper responses
