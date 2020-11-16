Bastion node with 5 Services are needed:
* DHCP (IP + tftpboot config)
* DNS (with wildcards for API, apps etc.)
* tftpboot (for kickstart)
* Apache (for ignition file and RHCOS images)
* HAProxy ()
* NTP (Time sync for certificates)
* local registry (if air-gapped installation)

For disconnected installation also local registry.

Often customer has the services already and you just need the Bastion node for the delta (registry etc.), not for everything.
But there are customers who want to have everything separate, then you need to install a full-blown bastion server, and probably HA as well.
