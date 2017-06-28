### 1. Install kubernetes
+ **Step 1: Clone repo**
```
$ git clone https://github.com/kubernetes/kubernetes.git
$ git checkout 5c8dd576e28f605be270b3590092ea859d4f6a25
```
Note: Modify 67 line in **kubernetes/cluster/ubuntu/download-release.sh**, so that we can specify Kubernetes version through the environment variable
```
#KUBE_VERSION=$(get_latest_version_number | sed 's/^v//')
if [ -z "$KUBE_VERSION" ]; then
  KUBE_VERSION=$(get_latest_version_number | sed 's/^v//')
fi
```

+ **Step 2: Find correspond binaries version**
```
$ export KUBE_VERSION=1.2.4
$ export FLANNEL_VERSION=0.5.4
$ export ETCD_VERSION=2.3.4
```

+ **Step 3: Configure the cluster information**
```
$ nano KUBERBETES_ROOT/ubuntu/config-default.sh
export nodes="ubuntu@10.2.0.33 ubuntu@10.2.0.34 ubuntu@10.2.0.35"
export role="a i i"
export NUM_NODES=${NUM_NODES:-3}
export SERVICE_CLUSTER_IP_RANGE=192.168.3.0/24
export FLANNEL_NET=172.16.0.0/16
```

+ **Step 4: Generate rsa key . This is needed for kubernete deployment**
```
# cd
# ssh-keygen -t rsa
# cat /root/.ssh/id_rsa.pub >> /root/.ssh/authorized_keys
```

+ **Step 5: Install kubernets**
```
$ cd kubernetes/cluster
# KUBERNETES_PROVIDER=ubuntu ./kube-up.sh
```
Note: Some of you may encounter following ssh related issues
```
$ KUBERNETES_PROVIDER=ubuntu ./kube-up.sh
... Starting cluster using provider: ubuntu
... calling verify-prereqs
Could not find or add an SSH identity.
Please start ssh-agent, add your identity, and retry.
```
We can solve it by typing
```
# eval $(ssh-agent)
# KUBERNETES_PROVIDER=ubuntu ./kube-up.sh
```
Install add-ons
```
$ cd kubernetes/cluster/ubuntu
# KUBERNETES_PROVIDER=ubuntu ./deployAddons.sh
```

+ **Step 6: Copy binaries**
Kubectl is the management tool for Kubernetes, we copy it to **/usr/local/bin** for later usage
```
# cp kubernetes/cluster/ubuntu/binaries/kubectl /usr/local/bin
```

+ **Step 7: Check install kubernetes**
```
http://IP_K8_MASTER:8080/ui
```
Now typing the following command, Kubernetes will list all nodes in the Kubernetes cluster
```
$ kubectl get nodes
NAME           STATUS    AGE
10.211.55.10   Ready     3h
10.211.55.12   Ready     3h
10.211.55.13   Ready     3h
```
You can find Kubernetes Dashboard url through the following command
```
$ kubectl cluster-info
Kubernetes master is running at http://10.211.55.10:8080
KubeDNS is running at http://10.211.55.10:8080/api/v1/proxy/namespaces/kube-system/services/kube-dns
kubernetes-dashboard is running at http://10.211.55.10:8080/api/v1/proxy/namespaces/kube-system/services/kubernetes-dashboard
```

## 2. References
+ https://tachingchen.com/blog/Kubernetes-Installation/
+ https://gettech1.wordpress.com/2016/05/26/setting-up-kubernetes-cluster-on-ubuntu-14-04-lts/
+ https://amitkumardas.github.io/2016/10/19/kubernetes-travels-the-installation-story.html
+ https://railskey.wordpress.com/2016/05/28/installing-kubernetes-cluster-with-2-minions-on-ubuntu-to-manage-pods-and-services/
+ https://luanbn.wordpress.com/2016/05/10/kubernetes-cai-dat-kubernetes/
+ https://blog.eood.cn/kubernetes
+ http://containertutorials.com/get_started_kubernetes/index.html

