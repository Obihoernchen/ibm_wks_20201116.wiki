5 Services are needed
* DHCP (IP + tftpboot config)
* DNS (with wildcards for API, apps etc.)
* tftpboot (for kickstart)
* Apache (for ignition file and RHCOS images)
* HAProxy ()
* NTP (Time sync for certificates)

For disconnected installation also local registry.