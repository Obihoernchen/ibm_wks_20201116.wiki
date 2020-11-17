Get Nodes

```
[root@bastion ~]# oc get nodes
NAME                       STATUS   ROLES    AGE     VERSION
master01.ocp4.h7.rhaw.io   Ready    master   4h4m    v1.18.3+002a51f
master02.ocp4.h7.rhaw.io   Ready    master   4h4m    v1.18.3+002a51f
master03.ocp4.h7.rhaw.io   Ready    master   4h4m    v1.18.3+002a51f
node01.ocp4.h7.rhaw.io     Ready    worker   3h52m   v1.18.3+002a51f
node02.ocp4.h7.rhaw.io     Ready    worker   3h52m   v1.18.3+002a51f
node03.ocp4.h7.rhaw.io     Ready    infra    3h52m   v1.18.3+002a51f
node04.ocp4.h7.rhaw.io     Ready    infra    3h52m   v1.18.3+002a51f
node05.ocp4.h7.rhaw.io     Ready    worker   3h52m   v1.18.3+002a51f
node06.ocp4.h7.rhaw.io     Ready    worker   3h52m   v1.18.3+002a51f
```

Get Cluster operators

```
[root@bastion ~]# oc get co
NAME                                       VERSION   AVAILABLE   PROGRESSING   DEGRADED   SINCE
authentication                             4.5.6     True        False         False      3h41m
cloud-credential                           4.5.6     True        False         False      4h2m
cluster-autoscaler                         4.5.6     True        False         False      3h54m
config-operator                            4.5.6     True        False         False      3h55m
console                                    4.5.6     True        False         False      3h44m
csi-snapshot-controller                    4.5.6     True        False         False      3h48m
dns                                        4.5.6     True        False         False      4h
etcd                                       4.5.6     True        False         False      3h59m
image-registry                             4.5.6     True        False         False      3h37m
ingress                                    4.5.6     True        False         False      3h48m
insights                                   4.5.6     True        False         False      3h55m
kube-apiserver                             4.5.6     True        False         False      3h58m
kube-controller-manager                    4.5.6     True        False         False      3h58m
kube-scheduler                             4.5.6     True        False         False      3h59m
kube-storage-version-migrator              4.5.6     True        False         False      3h48m
machine-api                                4.5.6     True        False         False      3h55m
machine-approver                           4.5.6     True        False         False      3h58m
machine-config                             4.5.6     True        False         False      4h
marketplace                                4.5.6     True        False         False      3h54m
monitoring                                 4.5.6     True        False         False      3h47m
network                                    4.5.6     True        False         False      4h1m
node-tuning                                4.5.6     True        False         False      4h1m
openshift-apiserver                        4.5.6     True        False         False      3h55m
openshift-controller-manager               4.5.6     True        False         False      3h55m
openshift-samples                          4.5.6     True        True          True       3h52m
operator-lifecycle-manager                 4.5.6     True        False         False      4h
operator-lifecycle-manager-catalog         4.5.6     True        False         False      4h
operator-lifecycle-manager-packageserver   4.5.6     True        False         False      3h55m
service-ca                                 4.5.6     True        False         False      4h1m
storage                                    4.5.6     True        False         False      3h55m
```

Get all running pods

```
[root@bastion ~]# oc get pods --all-namespaces
NAMESPACE                                          NAME                                                         READY   STATUS      RESTARTS   AGE
openshift-apiserver-operator                       openshift-apiserver-operator-6646b897b8-xch5j                1/1     Running     2          4h4m
openshift-apiserver                                apiserver-5b4fdbb6b6-2p9w5                                   1/1     Running     0          3h38m
openshift-apiserver                                apiserver-5b4fdbb6b6-r4szw                                   1/1     Running     0          3h39m
openshift-apiserver                                apiserver-5b4fdbb6b6-x5tq4                                   1/1     Running     0          3h39m
openshift-authentication-operator                  authentication-operator-9fbfc77cf-4fwhd                      1/1     Running     2          4h4m
# [...]
```

Get logs 

```
oc get events -n <namespace>
```

Switch namespace

```
oc project <namespace>
```