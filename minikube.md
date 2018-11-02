This is trying to follow https://mfarache.github.io/mfarache/Deploying-Micronaut-Kubernetes/

which has been done on mac - the following instructions are done an Ubuntu based Linux machine


Docker needs to be installed
```
apt-get install docker
 sudo apt install docker.io
sudo apt-get install virtualbox virtualbox-ext-pack
```



[Install Minikube, Kubectl, and Virtualbox on Ubuntu](https://gist.github.com/osowski/adce22b01fadd6e2bc3331c066d7d612)
But you need to update the release version otherwise things wont work:

```
#Installing VirtualBox
#echo "Installing VirtualBox........................"
#sudo apt-get install virtualbox

#Installing kubectl https://kubernetes.io/docs/getting-started-guides/kubectl/
echo "Installing kubectl..........................."
wget https://storage.googleapis.com/kubernetes-release/release/v1.12.2/bin/linux/amd64/kubectl
chmod +x kubectl
sudo mv kubectl /usr/local/bin/kubectl

#Installing minikube https://github.com/kubernetes/minikube/releases
echo "Installing minikube.........................."
curl -Lo minikube https://storage.googleapis.com/minikube/releases/v0.30.0/minikube-linux-amd64 && chmod +x minikube && sudo cp minikube /usr/local/bin/ && rm minikube


```

Before I continue I should talk about what has happened or about to happen. Please ensure you have upto date versions as above. 
I ended up running the original script first which installed lots of old stuff - to clear out was a little long winded.

1. [To clear out](https://stackoverflow.com/questions/35169724/vm-in-virtualbox-is-already-locked-for-a-session-or-being-unlocked)
 
`rm -rf ~/.minikube` 

Please note a `.kube` folder is also generated in the users HOME folder.
 
If you had started vm with old minikube you may also need to unlock them:

`VBoxManage -nologo list vms`


```
"<inaccessible>" {27c2e11c-2fa4-4d1d-b433-82c2d6abc8e3}
"<inaccessible>" {6a1cce2b-bf51-4e36-8ad6-82ee9e968790}
"<inaccessible>" {6ce2c247-bc81-4d08-9f02-92e41d7486d7}
"minikube" {573aa01a-3882-4932-bce3-a48733cf99c8}
"<inaccessible>" {f4847d82-558e-40a4-89f4-69a6cc37eef7}
```

`vboxmanage startvm 573aa01a-3882-4932-bce3-a48733cf99c8  --type emergencystop`


This should release the minikube in virtualbox - there maybe multiple items - for me this reappeared but was no longer locked when I re-ran above command.

I was then able to proceed and repeat below:




```

minikube start
 
kubectl config use-context minikube
``` 


Installing Helm
First we'll install the helm command-line utility on our local machine. Helm provides a script that handles the installation process on MacOS, Windows, or Linux.

Change to a writable directory and download the script from Helm's GitHub repository:
```
cd /tmp
curl https://raw.githubusercontent.com/kubernetes/helm/master/scripts/get > install-helm.sh

chmod u+x install-helm.sh

./install-helm.sh

helm init
```

```
git clone https://github.com/hashicorp/consul-helm.git
cd consul-helm
git checkout v0.1.0
cd ../
helm install ./consul-helm




```


output 
```
helm install ./consul-helm
NAME:   linting-starfish
LAST DEPLOYED: Thu Nov  1 13:02:29 2018
NAMESPACE: default
STATUS: DEPLOYED

RESOURCES:
==> v1/StatefulSet
NAME                            AGE
linting-starfish-consul-server  1s

==> v1beta1/PodDisruptionBudget
linting-starfish-consul-server  1s

==> v1/Pod(related)

NAME                              READY  STATUS             RESTARTS  AGE
linting-starfish-consul-kv7cs     0/1    ContainerCreating  0         1s
linting-starfish-consul-server-0  0/1    Pending            0         1s
linting-starfish-consul-server-1  0/1    Pending            0         1s
linting-starfish-consul-server-2  0/1    Pending            0         1s

==> v1/ConfigMap

NAME                                   AGE
linting-starfish-consul-client-config  1s
linting-starfish-consul-server-config  1s

==> v1/Service
linting-starfish-consul-dns     1s
linting-starfish-consul-server  1s
linting-starfish-consul-ui      1s

==> v1/DaemonSet
linting-starfish-consul  1s




```

```
 kubectl get pods
```

Produces
```
NAME                               READY   STATUS    RESTARTS   AGE
linting-starfish-consul-kv7cs      0/1     Running   0          34s
linting-starfish-consul-server-0   0/1     Pending   0          34s
linting-starfish-consul-server-1   0/1     Running   0          34s
linting-starfish-consul-server-2   0/1     Pending   0          34s
```

```
kubectl get svc
```

Produces
```
NAME                             TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)                                                                   AGE
kubernetes                       ClusterIP   10.96.0.1       <none>        443/TCP                                                                   4m
linting-starfish-consul-dns      ClusterIP   10.102.33.171   <none>        53/TCP,53/UDP                                                             51s
linting-starfish-consul-server   ClusterIP   None            <none>        8500/TCP,8301/TCP,8301/UDP,8302/TCP,8302/UDP,8300/TCP,8600/TCP,8600/UDP   51s
linting-starfish-consul-ui       ClusterIP   10.99.58.150    <none>        80/TCP                                                                    51s

                                       3m
```

```
kubectl port-forward linting-starfish-consul-server-1     8500:8500
```
Produces
```
Forwarding from 127.0.0.1:8500 -> 8500
Forwarding from [::1]:8500 -> 8500
```



```
docker run -d -p 9411:9411 openzipkin/zipkin

```


vi zipkin.yaml
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: zipkin-deployment
  labels:
    app: zipkin
spec:
  replicas: 1
  selector:
    matchLabels:
      app: zipkin
  template:
    metadata:
      labels:
        app: zipkin
    spec:
      containers:
      - name: zipkin
        image: openzipkin/zipkin:latest
        ports:
        - containerPort: 9411
```

`kubectl apply -f zipkin.yaml`


output
```
deployment.apps/zipkin-deployment created
```



`kubectl expose deployment/zipkin-deployment --type="NodePort" --port 9411`

`kubectl get service  zipkin-deployment -o yaml --export`

```
apiVersion: v1
kind: Service
metadata:
  creationTimestamp: null
  labels:
    app: zipkin
  name: zipkin-deployment
  selfLink: /api/v1/namespaces/default/services/zipkin-deployment
spec:
  externalTrafficPolicy: Cluster
  ports:
  - port: 9411
    protocol: TCP
    targetPort: 9411
  selector:
    app: zipkin
  sessionAffinity: None
  type: NodePort
status:
  loadBalancer: {}
```

`kubectl describe node minikube | grep IP` 

output
```
InternalIP:  10.0.2.15
```
  
  
`kubectl describe svc zipkin-deployment`

output
```   
Name:                     zipkin-deployment
Namespace:                default
Labels:                   app=zipkin
Annotations:              <none>
Selector:                 app=zipkin
Type:                     NodePort
IP:                       10.110.100.78
Port:                     <unset>  9411/TCP
TargetPort:               9411/TCP
NodePort:                 <unset>  32032/TCP
Endpoints:                172.17.0.9:9411
Session Affinity:         None
External Traffic Policy:  Cluster
Events:                   <none>
```

http://10.0.2.15:32032/zipkin/





``` 
micronaut-ms$ ./gradlew assemble
``` 


``` 
sudo docker build -t beer-billing .
``` 

output
``` 
Sending build context to Docker daemon 219.7 MB
Step 1/4 : FROM openjdk:8u171-alpine3.7
 ---> 1caad94162ef
Step 2/4 : RUN apk --no-cache add curl
 ---> Using cache
 ---> 40d3d713baa9
Step 3/4 : COPY build/libs/*-all.jar beer-billing.jar
 ---> a656c09518bd
Removing intermediate container 1536305beb57
Step 4/4 : CMD java ${JAVA_OPTS} -jar beer-billing.jar
 ---> Running in 6a19fc66613e
 ---> aa3636d0bc39
Removing intermediate container 6a19fc66613e
Successfully built aa3636d0bc39
``` 

``` 
cd ../beer-waiter/
sudo docker build -t beer-waiter .
``` 

output

``` 
Sending build context to Docker daemon 219.6 MB
Step 1/4 : FROM openjdk:8u171-alpine3.7
 ---> 1caad94162ef
Step 2/4 : RUN apk --no-cache add curl
 ---> Using cache
 ---> 40d3d713baa9
Step 3/4 : COPY build/libs/*-all.jar beer-waiter.jar
 ---> e5bbbbc57a0d
Removing intermediate container 9be7ad08a2c4
Step 4/4 : CMD java ${JAVA_OPTS} -jar beer-waiter.jar
 ---> Running in 5450196643b6
 ---> e2b8644dbf6b
Removing intermediate container 5450196643b6
Successfully built e2b8644dbf6b
``` 


``` 
cd ../beer-stock/
sudo docker build -t beer-stock .
``` 
output
``` 
Sending build context to Docker daemon 220.6 MB
Step 1/4 : FROM openjdk:8u171-alpine3.7
 ---> 1caad94162ef
Step 2/4 : RUN apk --no-cache add curl
 ---> Using cache
 ---> 40d3d713baa9
Step 3/4 : COPY build/libs/*-all.jar beer-stock.jar
 ---> 2ed272c7d05c
Removing intermediate container 8123717fa768
Step 4/4 : CMD java ${JAVA_OPTS} -jar beer-stock.jar
 ---> Running in b313a94f7b0e
 ---> f24cb0bc00bb
Removing intermediate container b313a94f7b0e
Successfully built f24cb0bc00bb
``` 

``` 
cd ../beer-front/
sudo docker build -t beer-front .
``` 

output
``` 
Sending build context to Docker daemon   230 MB
Step 1/4 : FROM openjdk:8u171-alpine3.7
 ---> 1caad94162ef
Step 2/4 : RUN apk --no-cache add curl
 ---> Using cache
 ---> 40d3d713baa9
Step 3/4 : COPY build/libs/*-all.jar beer-front.jar
 ---> 14a3625d7ae4
Removing intermediate container 2ae89b0712da
Step 4/4 : CMD java ${JAVA_OPTS} -jar beer-front.jar
 ---> Running in 7166e3919e45
 ---> 5f58db6ed83c
Removing intermediate container 7166e3919e45
Successfully built 5f58db6ed83c
``` 

```
cd ../frontend/react/
sudo docker build -t react .
```

output
```
Sending build context to Docker daemon 116.6 MB
Step 1/6 : FROM node:latest
 ---> d0d12094f6ab
Step 2/6 : RUN mkdir -p /usr/src/app
 ---> Using cache
 ---> 7276c903527f
Step 3/6 : WORKDIR /usr/src/app
 ---> Using cache
 ---> 50df5a7e0f00
Step 4/6 : COPY package.json /usr/src/app/
 ---> 0f51396fe433
Removing intermediate container 7b19e1526406
Step 5/6 : RUN npm install
 ---> Running in f8f67a40c6ff
npm WARN deprecated browserslist@2.11.3: Browserslist 2 could fail on reading Browserslist >3.0 config used in other tools.
npm WARN deprecated browserslist@1.7.7: Browserslist 2 could fail on reading Browserslist >3.0 config used in other tools.
npm WARN deprecated circular-json@0.3.3: CircularJSON is in maintenance only, flatted is its successor.

> uglifyjs-webpack-plugin@0.4.6 postinstall /usr/src/app/node_modules/uglifyjs-webpack-plugin
> node lib/post_install.js

npm notice created a lockfile as package-lock.json. You should commit this file.
npm WARN ajv-keywords@3.2.0 requires a peer of ajv@^6.0.0 but none is installed. You must install peer dependencies yourself.
npm WARN optional SKIPPING OPTIONAL DEPENDENCY: fsevents@1.2.4 (node_modules/fsevents):
npm WARN notsup SKIPPING OPTIONAL DEPENDENCY: Unsupported platform for fsevents@1.2.4: wanted {"os":"darwin","arch":"any"} (current: {"os":"linux","arch":"x64"})

added 1325 packages from 745 contributors and audited 13656 packages in 32.179s
found 0 vulnerabilities

 ---> ecd011d15937
Removing intermediate container f8f67a40c6ff
Step 6/6 : CMD npm start
 ---> Running in 7f78eefedf10
 ---> 74d13731a741
Removing intermediate container 7f78eefedf10
Successfully built 74d13731a741
```







``` 
sudo docker images
``` 
output
``` 
REPOSITORY            TAG                    IMAGE ID            CREATED             SIZE
sudo docker images
REPOSITORY                   TAG                    IMAGE ID            CREATED             SIZE
react                        latest                 74d13731a741        3 minutes ago       848 MB
vahidhedayati/beer-react     1.0                    74d13731a741        3 minutes ago       848 MB
beer-front                   latest                 5f58db6ed83c        2 hours ago         150 MB
vahidhedayati/beer-front     1.0                    5f58db6ed83c        2 hours ago         150 MB
beer-stock                   latest                 f24cb0bc00bb        2 hours ago         148 MB
vahidhedayati/beer-stock     1.0                    f24cb0bc00bb        2 hours ago         148 MB
beer-waiter                  latest                 e2b8644dbf6b        2 hours ago         148 MB
vahidhedayati/beer-waiter    1.0                    e2b8644dbf6b        2 hours ago         148 MB
beer-billing                 latest                 aa3636d0bc39        2 hours ago         148 MB
vahidhedayati/beer-billing   1.0                    aa3636d0bc39        2 hours ago         148 MB
openzipkin/zipkin            latest                 458ff0e55eef        2 weeks ago         147 MB

``` 

``` 
https://hub.docker.com/
``` 

sign up 
then on command line run 

``` 
sudo docker login

## Login with your details now run: 
``` 



``` 
micronaut-ms$ sudo docker tag beer-billing vahidhedayati/beer-billing:1.0  
sudo docker push vahidhedayati/beer-billing:1.0  
$ sudo docker tag beer-front vahidhedayati/beer-front:1.0  
$ sudo docker tag beer-waiter vahidhedayati/beer-waiter:1.0  
$ sudo docker tag beer-stock vahidhedayati/beer-stock:1.0  
sudo docker push vahidhedayati/beer-billing:1.0  
```
output

``` 
The push refers to a repository [docker.io/vahidhedayati/beer-billing]
1015a4d91a59: Pushed 
7d2a707dbd37: Pushed 
138726990cf7: Mounted from library/openjdk 
5b40c5fb5220: Mounted from library/openjdk 
717b092b8c86: Mounted from library/consul 
1.0: digest: sha256:60f7cb1e32b18b1cab06742c589b75ee132d4db2868003d2c15bb382f08b29a7 size: 1369
```


```
sudo docker tag react vahidhedayati/beer-react:1.0 
micronaut-ms/frontend/react$ sudo docker push vahidhedayati/beer-react:1.0
```


``` 
$ sudo docker push vahidhedayati/beer-front:1.0
``` 

output

```  
The push refers to a repository [docker.io/vahidhedayati/beer-front]
e5373776d41b: Pushed 
7d2a707dbd37: Mounted from vahidhedayati/beer-billing 
138726990cf7: Mounted from vahidhedayati/beer-billing 
5b40c5fb5220: Mounted from vahidhedayati/beer-billing 
717b092b8c86: Mounted from vahidhedayati/beer-billing 
1.0: digest: sha256:b357313a7d364aeeeb4b9f7f183c375c3732f9e7d20ef5eac9f79514d2e4fc27 size: 1369
  
```

``` 
$ sudo docker push vahidhedayati/beer-waiter:1.0

``` 


``` 
sudo docker push vahidhedayati/beer-stock:1.0  

``` 


``` 
kubectl delete deployment waiter-deployment

``` 


``` 
kubectl apply -f waiter.yaml 
kubectl apply -f stock.yaml 
kubectl apply -f front.yaml 
kubectl apply -f react.yaml 

``` 





``` 
kubectl run curl --image=radial/busyboxplus:curl -i --tty

``` 


``` 
kubectl run --generator=deployment/apps.v1beta1 is DEPRECATED and will be removed in a future version. Use kubectl create instead.
If you don't see a command prompt, try pressing enter.
[ root@curl-775f9567b5-dcx6l:/ ]$ nslookup consul-server
Server:    10.96.0.10
Address 1: 10.96.0.10 kube-dns.kube-system.svc.cluster.local




nslookup consul-server
^C
[ root@curl-775f9567b5-dcx6l:/ ]$ 
[ root@curl-775f9567b5-dcx6l:/ ]$ nslookup consul-server
Server:    10.96.0.10
Address 1: 10.96.0.10 kube-dns.kube-system.svc.cluster.local


Name:      consul-server
Address 1: 172.17.0.11 consul-server-0.consul-server.default.svc.cluster.local
[ root@curl-775f9567b5-dcx6l:/ ]$ 
[ root@curl-775f9567b5-dcx6l:/ ]$ nslookup zipkin-deployment
Server:    10.96.0.10
Address 1: 10.96.0.10 kube-dns.kube-system.svc.cluster.local


Name:      zipkin-deployment
Address 1: 10.100.160.246 zipkin-deployment.default.svc.cluster.local
[ root@curl-775f9567b5-dcx6l:/ ]$ 
[ root@curl-775f9567b5-dcx6l:/ ]$ 
[ root@curl-775f9567b5-dcx6l:/ ]$ exit



``` 

Now 
https://github.com/helm/charts/issues/1289

As the intention of this post is not setting a real cluster, I will just modify the helm settings to use only one node instead of 3, therefore a quorum of single node would be enough for our exercise

```
# Go to the directory where we cloned Helm chart
cd consul-helm
# Modify values.yaml so
# server:
#  enabled: "-"
#  image: null
#  replicas: 1
#  bootstrapExpect: 1 # Should <= replicas count
#  storage: 10Gi

# Delete consul 
$ helm del --purge consul
# Upgrade Helm so Consul is installed with only 1 server
$ helm install --name consul ./
```

```
kubectl delete deployment billing-deployment
$ kubectl delete deployment waiter-deployment
$ kubectl apply -f waiter.yaml
$ kubectl apply -f billing.yaml
```


```kubectl get pods ```

output
```
 kubectl get pods
NAME                                  READY   STATUS    RESTARTS   AGE
billing-deployment-6bf9dcdb5f-rl5tq   1/1     Running   3          58m
consul-server-0                       1/1     Running   2          59m
curl-775f9567b5-dcx6l                 1/1     Running   3          1h
front-deployment-544f98d948-lvq6j     1/1     Running   1          6m
linting-starfish-consul-kv7cs         0/1     Running   2          2h
linting-starfish-consul-server-0      0/1     Pending   0          2h
linting-starfish-consul-server-1      0/1     Running   2          2h
linting-starfish-consul-server-2      0/1     Pending   0          2h
react-deployment-5bfbbb7f56-qf6ch     1/1     Running   1          6m
stock-deployment-57979bf6d8-v9tgg     1/1     Running   2          27m
waiter-deployment-6955db4db4-xjfhl    1/1     Running   2          58m
waiter-deployment-6955db4db4-xt766    1/1     Running   2          25m
zipkin-deployment-5bf954f879-mx9gt    1/1     Running   3          2h
```


```
kubectl expose pods/$(kubectl get pods |grep "react-deployment"|grep Running|awk '{print $1}') --type="NodePort" --port 3000
```

```
kubectl expose pods/$(kubectl get pods |grep "front-deployment"|grep Running|awk '{print $1}') --type="NodePort" --port 8080
kubectl expose pods/$(kubectl get pods |grep "waiter-deployment"|grep Running|awk '{print $1}') --type="NodePort" --port 8084
kubectl expose pods/$(kubectl get pods |grep "stock-deployment"|grep Running|awk '{print $1}') --type="NodePort" --port 8083
kubectl expose pods/$(kubectl get pods |grep "billing-deployment"|grep Running|awk '{print $1}') --type="NodePort" --port 8085

```


Above exposes the port - also attempts to auto find the react-deployment from the pods - 


````
$ kubectl get svc
NAME                               TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)                                                                   AGE
consul-dns                         ClusterIP   10.103.182.27    <none>        53/TCP,53/UDP                                                             20h
consul-server                      ClusterIP   None             <none>        8500/TCP,8301/TCP,8301/UDP,8302/TCP,8302/UDP,8300/TCP,8600/TCP,8600/UDP   20h
consul-ui                          ClusterIP   10.101.52.130    <none>        80/TCP                                                                    20h
kubernetes                         ClusterIP   10.96.0.1        <none>        443/TCP                                                                   22h
linting-starfish-consul-dns        ClusterIP   10.102.33.171    <none>        53/TCP,53/UDP                                                             22h
linting-starfish-consul-server     ClusterIP   None             <none>        8500/TCP,8301/TCP,8301/UDP,8302/TCP,8302/UDP,8300/TCP,8600/TCP,8600/UDP   22h
linting-starfish-consul-ui         ClusterIP   10.99.58.150     <none>        80/TCP                                                                    22h
react-deployment-d9c74dc84-2jd5d   NodePort    10.108.212.211   <none>        3000:32178/TCP                                                            3m
zipkin-deployment                  NodePort    10.100.160.246   <none>        9411:31193/TCP           
```

As you can see above the port exposure for react -  (At the moment this is not working :) ) - but updating the notes 


```
minikube addons enable ingress
kubectl apply -f stock-ingres.yml 

kubectl apply -f front-ingres.yml 

kubectl apply -f billing-ingres.yml 
kubectl apply -f waiter-ingres.yml 

```


 VBoxManage setextradata "minikube" "VBoxInternal/Devices/pcnet/0/LUN#0/Config/guesthttp/Protocol" TCP
VBoxManage setextradata "minikube" "VBoxInternal/Devices/pcnet/0/LUN#0/Config/guesthttp/GuestPort" 3000
VBoxManage setextradata "minikube" "VBoxInternal/Devices/pcnet/0/LUN#0/Config/guesthttp/HostPort" 3000

image 

![minikube](https://raw.githubusercontent.com/vahidhedayati/micronaut-ms/master/screenshots/minikube-dashboard.jpg)


