1. The Local Server Manager is probably the easiest way to begin the configuration changes.
2. Another way to change Ethernet adapter options for IPv4 properties is via the network icon on the bottom-right in the task bar. 
3. installing the ADDS Role. Open server Manager. select add roles and features. Select Active Directory Domain Services->Add Features.  Pick Active Directory Domain Services.
4.After installing configure server to be the primary domain controller for my domain.  Select the link to Promote this server to a domain controller.
5.  When your host is added, the capability to resolve a host by its hostname is enabled.  The reverse is not true.  We cannot get a hostname by IP address until we create a reverse lookup zone.
6.Add a reverse primary lookup for all IP addresses in the 10.0.5.0/24 Network by selecting the New Zone options from the right-click context menu as shown below.  Use the defaults, and add a Network ID for 10.0.5.
