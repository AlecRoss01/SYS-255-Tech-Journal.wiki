* explanation of setting up windows dhcp with windows server manager https://www.techtarget.com/searchnetworking/tip/A-guide-to-Windows-DHCP-server-configuration#:~:text=To%20add%20DHCP%20using%20Server,DHCP%20in%20the%20Roles%20list.&text=Install%20the%20DHCP%20role%20by,it%20by%20selecting%20Tools%20%3E%20DHCP.

* explanation without GUI https://4sysops.com/archives/how-to-install-a-dhcp-server-on-server-core/

* while both give good explanations, the main issue was that remote connection and management of DHCP via AD server is done by adding the DHCP Server Tools feature under the Remote Server Administration tools feature in adding roles and features.
* This allows GUI management of the Windows Server Core server, without needing Command Prompt or Powershell
* future server management core servers (Such as in this case AD) requires features to manage the other servers remotely