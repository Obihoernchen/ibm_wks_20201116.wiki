Tip: Save `/root/ocp4/auth` files until you have a proper authentication set up. Delete kubeadmin afterwards.


### Add additional htpasswd users
```
htpasswd -b /root/users.htpasswd <user_name> <password>
oc create secret generic htpass-secret --from-file=htpasswd=/root/users.htpasswd -n openshift-config --dry-run=client -o yaml > users.yaml
oc replace -f users.yaml -n openshift-config
```