
output
```
NAME:   esteemed-squid
LAST DEPLOYED: Thu Nov  1 11:44:12 2018
NAMESPACE: default
STATUS: DEPLOYED

RESOURCES:
==> v1beta1/PodDisruptionBudget
NAME                          AGE
esteemed-squid-consul-server  0s

==> v1/Pod(related)

NAME                            READY  STATUS             RESTARTS  AGE
esteemed-squid-consul-khgkh     0/1    ContainerCreating  0         0s
esteemed-squid-consul-server-0  0/1    Pending            0         0s
esteemed-squid-consul-server-1  0/1    Pending            0         0s
esteemed-squid-consul-server-2  0/1    Pending            0         0s

==> v1/ConfigMap

NAME                                 AGE
esteemed-squid-consul-client-config  0s
esteemed-squid-consul-server-config  0s

==> v1/Service
esteemed-squid-consul-dns     0s
esteemed-squid-consul-server  0s
esteemed-squid-consul-ui      0s

==> v1/DaemonSet
esteemed-squid-consul  0s

==> v1/StatefulSet
esteemed-squid-consul-server  0s


```

`kubectl get svc`

```
NAME                           TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)                                                                   AGE
esteemed-squid-consul-dns      ClusterIP   10.97.0.61      <none>        53/TCP,53/UDP                                                             8m
esteemed-squid-consul-server   ClusterIP   None            <none>        8500/TCP,8301/TCP,8301/UDP,8302/TCP,8302/UDP,8300/TCP,8600/TCP,8600/UDP   8m
esteemed-squid-consul-ui       ClusterIP   10.110.78.164   <none>        80/TCP                                                                    8m
kubernetes                     ClusterIP   10.96.0.1       <none>        443/TCP                                                                   15m
 
```

`kubectl get pods`

```
NAME                             READY   STATUS    RESTARTS   AGE
esteemed-squid-consul-khgkh      0/1     Running   0          14m
esteemed-squid-consul-server-0   0/1     Pending   0          14m
esteemed-squid-consul-server-1   0/1     Running   0          14m
esteemed-squid-consul-server-2   0/1     Pending   0          14m
```

`kubectl describe pods  esteemed-squid-consul-server-0`

Version 3 appears to fail with following reasons - needs to be running to port forward it - currently pending:
```

 Type     Reason            Age                   From               Message
  ----     ------            ----                  ----               -------
  Warning  FailedScheduling  22m                   default-scheduler  persistentvolumeclaim "data-esteemed-squid-consul-server-0" not found
  Warning  FailedScheduling  22m (x3 over 22m)     default-scheduler  pod has unbound PersistentVolumeClaims
  Warning  FailedScheduling  6m48s (x55 over 22m)  default-scheduler  0/1 nodes are available: 1 node(s) didn't match pod affinity/anti-affinity, 1 node(s) didn't satisfy existing pods anti-affinity rules.
  Warning  FailedScheduling  21s (x6 over 52s)     default-scheduler  0/1 nodes are available: 1 node(s) didn't match pod affinity/anti-affinity, 1 node(s) didn't satisfy existing pods anti-affinity rules.

```
