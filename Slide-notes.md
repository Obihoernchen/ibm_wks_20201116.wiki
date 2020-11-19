### Networks
Service and Pod SDN needs to have seperate networks!   
Do not use IPs from an existing corporate network!

Use big subnets as each pod gets an IP.

### Storage
Usually should be outside of OCP cluster.

Often seen: https://github.com/NetApp/trident

### Registry storage

- Storage should be easily extensible
- at the very least 100GB