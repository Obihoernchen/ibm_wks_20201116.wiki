Bastion node with 5 Services are needed:
* DHCP (IP + tftpboot config)
* DNS (with wildcards for API, apps etc.)
* tftpboot (for kickstart)
* Apache (for ignition file and RHCOS images)
* HAProxy ()
* NTP (Time sync for certificates)
* local registry (if air-gapped installation)

Often customer has the services already and you just need the Bastion node for the delta (registry etc.), not for everything.
But there are customers who want to have everything separate, then you need to install a full-blown bastion server, and probably HA as well.

https://docs.openshift.com/container-platform/4.5/installing/install_config/installing-restricted-networks-preparations.html#installation-adding-registry-pull-secret_installing-restricted-networks-preparations

**Tip**: Have a Nexus based repository mirror available on a USB stick or something for easier setup

Intermediate certificates are valid for 1h / 24h only. Be careful! But there is a command to force a certificate renewal.
The following link provides instructions to manually rotate certificates: https://docs.openshift.com/container-platform/4.5/security/certificates/service-serving-certificate.html#manually-rotate-service-ca_service-serving-certificate

If you reinstall a cluster, always move the old ocp4 directory as it can contain old outdated certificates.

Master nodes should be dedicated and should not schedule jobs, there for set `mastersSchedulable` to false in manifest files.

**Be careful, CN name of mirror certificate and URL has to match everywhere!!!**
