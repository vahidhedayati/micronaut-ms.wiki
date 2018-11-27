The short answer is there is no easy way,

1. ssh into minikube vm 

```
minikube ssh
```


Once in  run:
```
docker ps|grep stock
```

This will narrow down your search 
```
c16190c6f100        7e6670bf27d8                  "/bin/sh -c 'java ${…"   10 minutes ago      Up 10 minutes                                                                            k8s_waiter_stock-deployment-7b4c696bcc-tgxds_default_34d6c175-e752-11e8-8533-0800277a7b8a_5
0bc3a24209fd        k8s.gcr.io/pause-amd64:3.1    "/pause"                 11 minutes ago      Up 11 minutes                                                                            k8s_POD_stock-deployment-7b4c696bcc-tgxds_default_34d6c175-e752-11e8-8533-0800277a7b8a_3
```

Take the last part of the argument and run :
```
# docker kill {dockerId}
docker kill k8s_POD_stock-deployment-7b4c696bcc-tgxds_default_34d6c175-e752-11e8-8533-0800277a7b8a_3
```

This will force the image to be restarted - this happened a few times after running launch-minikube.sh script where apps were not able to connect to consul.

Restarting image fixes the issue.

Find and kill in 1 line :
```
sudo docker ps |grep stock|grep POD|awk '{print "sudo docker kill "$NF}'|/bin/sh
k8s_POD_stock-9f77d5668-57t6x_default_82049913-f221-11e8-9436-0800273830e5_2
$ sudo docker ps |grep front|grep POD|awk '{print "sudo docker kill "$NF}'|/bin/sh
```




Port forward issues
----
```
1113 16:14:13.927878    7865 portforward.go:331] an error occurred forwarding 8080 -> 8080: error forwarding port 8080 to pod 5447164c2d047f7b7252a5bfaae08cc7928b1736f1ae746e396343682013d0c7, uid : container not running (5447164c2d047f7b7252a5bfaae08cc7928b1736f1ae746e396343682013d0c7)
```

Sometimes you have the correct port forwarding but you get odd error and it does not port forward:
```
ps auwx|grep kubectl

mx1       7809  0.0  0.3  49268 27776 pts/3    Sl   16:01   0:00 kubectl port-forward kindled-monkey-consul-server-0 8500:8500
mx1       7842  0.0  0.4  49524 33756 pts/3    Sl   16:02   0:00 kubectl port-forward react-deployment-7cc9df6f98-zg59r 3000:3000
mx1       7865  0.0  0.4  49524 33036 pts/3    Sl   16:02   0:00 kubectl port-forward front-deployment-66dcc76ddc-5bdxx 8080:8080
mx1       8331  0.0  0.0  14352   968 pts/3    S+   16:14   0:00 grep kubectl


## Now issue a kill to the specific forwarding causing issue
kill -9 7865 

##Relaunch it 
kubectl port-forward front-deployment-66dcc76ddc-5bdxx 8080:8080&
````

This Fixes the port forwarding oddities

To restart an image you can also :

```
kubectl delete pod {podName}
kubectl apply -f filename.yaml 
```
