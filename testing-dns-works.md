```
$kubectl get pod -n kube-system
NAME                                        READY   STATUS    RESTARTS   AGE
coredns-c4cffd6dc-gftxp                     1/1     Running   4          9d
default-http-backend-544569b6d7-btwmr       1/1     Running   4          9d
etcd-minikube                               1/1     Running   0          9m
kube-addon-manager-minikube                 1/1     Running   4          9d
kube-apiserver-minikube                     1/1     Running   0          9m
kube-controller-manager-minikube            1/1     Running   0          9m
kube-dns-86f4d74b45-hggpz                   3/3     Running   16         9d
kube-proxy-j28cq                            1/1     Running   0          8m
kube-scheduler-minikube                     1/1     Running   1          5d
kubernetes-dashboard-6f4cfc5d87-q64f6       1/1     Running   12         9d
nginx-ingress-controller-8566746984-689dn   1/1     Running   11         9d
storage-provisioner                         1/1     Running   13         9d
tiller-deploy-6fd8d857bc-cmnqd              1/1     Running   4          9d

$ kubectl get pod
NAME                                      READY   STATUS    RESTARTS   AGE
billing-deployment-5fc8c4d5df-wpwts       1/1     Running   8          9d
front-deployment-675d65cc45-dpcbs         1/1     Running   5          9d
hoping-alligator-consul-6qp7x             1/1     Running   4          9d
hoping-alligator-consul-server-0          1/1     Running   4          9d
kafka-broker0-68fbd98956-rhpb9            1/1     Running   9          9d
mongodb-744f8f5d4-2mt4f                   1/1     Running   4          9d
react-deployment-5d5ff45f64-j8sbh         1/1     Running   4          9d
stock-deployment-65d8d7bd94-2lwqw         1/1     Running   7          9d
waiter-deployment-7f7775f7bb-27mq2        1/1     Running   7          9d
zipkin-deployment-5bf954f879-7697g        1/1     Running   4          9d
zookeeper-deployment-1-796f9d9bcc-mr77z   1/1     Running   4          9d


$kubectl exec stock-deployment-65d8d7bd94-2lwqw -- nslookup google.com

nslookup: can't resolve '(null)': Name does not resolve

Name:      google.com
Address 1: 216.58.212.174 ams15s22-in-f174.1e100.net
Address 2: 2a00:1450:4009:800::200e lhr25s11-in-x0e.1e100.net

```

https://stackoverflow.com/questions/53282613/ideal-settings-for-kubernetes-dns-to-use-systemd-resolvd-entires

As of Kubernetes v1.12, CoreDNS is the recommended DNS Server, replacing kube-dns. 