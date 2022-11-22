K8 cluster setup using KUBEADM tool

Requirements :
Hardware in VM :  RAM – 2048 MB, CPU – 2 CORE (1 CORE is enough for worker nodes), 20 GB HDD
Other requirements : Swap OFF, ports of k8 services are allowed on firewall (or firewall can be disabled completely), docker runtime (containerd.io), kubelet, kubectl, kubeadm.

The master node will not get initiated if the RAM and virtual CPU cores are less than mentioned above.

Download centos:7 image from here : http://isoredirect.centos.org/centos/7/isos/x86_64/CentOS-7-x86_64-DVD-2009.iso

VM setup  (Set network to bridged so that it can be SSHed through HOST machine)

 
<img width="391" alt="image" src="https://user-images.githubusercontent.com/96595431/200927824-03d646c0-8709-4d79-9839-d0af68978f4c.png">



Don’t forget to install “Server with GUI”

<img width="325" alt="image" src="https://user-images.githubusercontent.com/96595431/200927860-babd1005-7239-4366-88e6-f8b770d99894.png">
 

Wait for the installation to get completed (takes around 10 minutes)

<img width="360" alt="image" src="https://user-images.githubusercontent.com/96595431/200927971-31229866-b8cc-4511-b15d-a0a757467ebc.png">



Step 1: SETUP BASIC (E.G. NETWORK, HOSTNAME)
A.	NETWORK
 
<img width="413" alt="image" src="https://user-images.githubusercontent.com/96595431/200928004-d12daa1b-681f-4291-b878-aa1cfc5fdcb3.png">


Note the IP : #ifconfig 
IP : 192.168.29.159

B.	SSH SETTINGS

Make sure that you are “root”

 
<img width="340" alt="image" src="https://user-images.githubusercontent.com/96595431/200928026-9b829f76-417a-4852-a897-20a2477d7020.png">

SSh settings (Make changes to the SSH config file) : 

#vi /etc/ssh/sshd_config

Uncomment “PORT 22” and “PERMIT_ROOT_LOGIN=YES”

Restart SSH service : #systemctl restart sshd

Hostaname : 

#hostnamectl set-hostname master
#bash
Make it permanent : 
#vi /etc/hosts and make an entry there :

 
<img width="452" alt="image" src="https://user-images.githubusercontent.com/96595431/200928046-0f222f59-e796-4dd4-b0bf-542f74fdcdab.png">












Now SSH this machine from the HOST machine : 

#ssh [root@192.168.29.154](mailto:root@192.168.29.154)

 
C.	POWER OFF THE MACHINE AND MAKE 2 MORE CLONE OF IT : (Worker-1 and Worker-2) and set the hostname and SSH seetings and login from HOST for both of them as well. Also note that we can keep the processor (CPU=1)

 

 





<img width="452" alt="image" src="https://user-images.githubusercontent.com/96595431/200928076-799436b5-6c08-4852-b6a8-ad45a1daeba0.png">
<img width="452" alt="image" src="https://user-images.githubusercontent.com/96595431/200928097-0a94138b-c703-4b28-b9bf-12a0ea42588a.png">






















At this point I have 1 master and 2 worker centos:07 machines are ready to be configured.

Ips : 
192.168.29.159 master
192.168.29.133 worker-1
192.168.29.242 worker-2
  
<img width="518" alt="image" src="https://user-images.githubusercontent.com/96595431/200928116-8897e56b-0ece-41a3-b8d2-5823d0f665c3.png">



-------------------xxx-------------------xxx---------------xxx---------------xxx-----------------xxx----------------

KUBEADM SETUP FOR MASTER :

1.	Update the YUM (on all 3 nodes)

#yum update

#vi /etc/yum.conf (increase session timout for yum)
(add : timeout=120)

2.	Turn OFF swap (on all 3 nodes)

#swapon -s

#swapoff -a
Permanently turn the swap OFF :

#vi /etc/fstab and remove/commet the entry of swap
3.	Disable Firewall (on all 3 nodes)

#systemctl stop firewalld

#systemctl disable firewalld (Permanently disable the FW)

4.	Install basic packages : (on all 3 nodes)

#yum install git vim wget -y

[ Ref doc for 5 to 7: https://docs.docker.com/engine/install/centos/ ]

5.	Install Docker runtime (on all 3 nodes)

#yum install -y yum-utils

	#sudo yum-config-manager \
    --add-repo \
    https://download.docker.com/linux/centos/docker-ce.repo


 
<img width="452" alt="image" src="https://user-images.githubusercontent.com/96595431/200928142-80016c8e-05ed-4f78-bcf3-424bf7b46f20.png">
<img width="452" alt="image" src="https://user-images.githubusercontent.com/96595431/200928187-54fbdb03-4654-48ed-a018-350f5b138495.png">


 

6.	Install containerd.io only (on all 3 nodes)

#yum install containerd.io -y

7.	Check the service is installed properly and is up and running : (on all 3 nodes)

#systemctl status containerd.service
(Its not running )

#systemctl start containerd.service

#systemctl enable containerd.service

#systemctl status containerd.service

  
<img width="452" alt="image" src="https://user-images.githubusercontent.com/96595431/200928244-7dad9036-4fc5-49c6-94d6-011ca79ed407.png">


[ Ref doc for 8 to 10: https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/ ]

 
<img width="452" alt="image" src="https://user-images.githubusercontent.com/96595431/200928266-30467364-504b-49ec-8890-0c10ec3a3a1c.png">

8.	Install the main packages (on all 3 nodes) : (kubeadm, kubelet, kubectl)

(i)	Setup the repo : (only for repo, this is the source : https://phoenixnap.com/kb/how-to-install-kubernetes-on-centos as the one mentioned in the Kubernetes.io is not working)

```
cat <<EOF > /etc/yum.repos.d/kubernetes.repo

[kubernetes]
name=Kubernetes
baseurl=https://packages.cloud.google.com/yum/repos/kubernetes-el7-x86_64
enabled=1
gpgcheck=1
repo_gpgcheck=1
gpgkey=https://packages.cloud.google.com/yum/doc/yum-key.gpg https://packages.cloud.google.com/yum/doc/rpm-package-key.gpg
EOF
```

or use below (mentioned in the kubernetes.io)

```
cat <<EOF | sudo tee /etc/yum.repos.d/kubernetes.repo

[kubernetes]
name=Kubernetes
baseurl=https://packages.cloud.google.com/yum/repos/kubernetes-el7-\$basearch
enabled=1
gpgcheck=1
gpgkey=https://packages.cloud.google.com/yum/doc/rpm-package-key.gpg
exclude=kubelet kubeadm kubectl
EOF
```

(ii)	Turn off the SE linux : 

#setenforce 0

#sed -i 's/^SELINUX=enforcing$/SELINUX=permissive/' /etc/selinux/config

(iii)	Install kubeadm, kubectl and kubelet 

#yum install -y kubelet kubeadm kubectl --disableexcludes=Kubernetes

(iv)	Enable “kubelet” : 

#systemctl enable --now kubelet

9.	Magic command to setup the cluster : (only on master node)

#kubeadm init

Note : Most probably we will encounter the following errors : 

 
<img width="452" alt="image" src="https://user-images.githubusercontent.com/96595431/200928292-8ee77ce9-ddd6-4b7b-b753-5c06c3a718eb.png">


Note : Give commands for both the errors and then run “#kubeadm init”

Error 1 : Container runtime is not running  (BUG) (on all the 3 nodes) 

#systemctl status containerd (its running but still it shows error)

Solution : 

#rm /etc/containerd/config.toml

#mkdir -p /etc/containerd

#containerd config default > /etc/containerd/config.toml

#systemctl restart containerd

#systemctl enable containerd


Error 2 : FileContent--proc-sys-net-bridge-bridge-nf-call-iptables (only on master node)
Solution :  

		#echo '1' > /proc/sys/net/ipv4/ip_forward

#modprobe bridge (need to run on all 3 nodes)

#modprobe br_netfilter (need to run on all 3 nodes)

#kubeadm init

See that the cluster building is now started…
 


<img width="452" alt="image" src="https://user-images.githubusercontent.com/96595431/200928321-d23fc09b-43ce-49be-8ffc-c13b1db869ac.png">






At this point our cluster is ready : 


 
<img width="452" alt="image" src="https://user-images.githubusercontent.com/96595431/200928357-7c2c6717-85ec-47b2-a50e-03c0b8f18151.png">


Note : Need to run on the worker nodes again at the time of joining to the cluster :
(i)	The error commands : 

#rm /etc/containerd/config.toml

#mkdir -p /etc/containerd

#containerd config default > /etc/containerd/config.toml

#systemctl restart containerd

#systemctl enable containerd

(ii)	Also need to enable the kubelet service again. 

#systemctl enable --now kubelet

(iii)	Also need to run the bridge nf-call-iptables commands again : 

#modprobe bridge
 
#modprobe br_netfilter


10.	Run export command : (only on master node)

#export KUBECONFIG=/etc/kubernetes/admin.conf 

11.	Verify : (only on master node)

#kubectl get nodes

#kubectl get pods -n kube-system

#kubectl cluster-info

<img width="365" alt="image" src="https://user-images.githubusercontent.com/96595431/200928550-1ef5a322-b0bf-4b5d-945a-c4e5059a72d6.png">

 
[ Ref doc for 12 : https://www.golinuxcloud.com/calico-kubernetes/]

12.	A. Install Networking (CNI - Calico) (only on master node) :

#curl https://docs.projectcalico.org/manifests/calico.yaml -O

 
<img width="452" alt="image" src="https://user-images.githubusercontent.com/96595431/200928577-f76d8dd5-35f0-4f41-8197-d542182a45b1.png">


#ls

 
<img width="452" alt="image" src="https://user-images.githubusercontent.com/96595431/200928596-eb07bb0b-1812-4e23-aa89-9301cb2ae1f3.png">


B.	Apply the calico file : 

#kubectl apply -f calico.yaml

 
<img width="314" alt="image" src="https://user-images.githubusercontent.com/96595431/200928609-2f3f475f-70b1-43af-bd18-b54537476ba6.png">


C.	Verify that calico pods are started getting installed correctly 

 
<img width="452" alt="image" src="https://user-images.githubusercontent.com/96595431/200928632-383b58dc-1a2f-4309-a726-fe79958acf26.png">


Keep refreshing to see the “READY 1/1” 

 
<img width="452" alt="image" src="https://user-images.githubusercontent.com/96595431/200928658-5e2a6f6d-70e5-44a1-aa8c-33c3e5512f6d.png">


13.	Join the worker nodes to this cluster : (only on worker nodes)

#kubeadm token create --print-join-command (run this on master to get the “join command” again)

kubeadm join 192.168.29.159:6443 --token 3u254t.sobdh69fb2ipj4kw --discovery-token-ca-cert-hash sha256:8835490fcd5f73e02038bef33c832ff0ee9e0cf5831936cbf3b056e87103a1f6

 

<img width="452" alt="image" src="https://user-images.githubusercontent.com/96595431/200928688-830967e1-cde4-4ab8-87ec-b6cba564c16e.png">




14.	Check that all the worker nodes are now joined to the cluster and are in “READY” state

#kubectl get nodes

<img width="452" alt="image" src="https://user-images.githubusercontent.com/96595431/200928721-97ace0ac-ea80-4c6a-bea2-34d6c6e9665a.png">

Here is the pdf/docx of the same : 

[K8 cluster setup by kshitij.pdf](https://github.com/codesclutter/kubernetes/files/9974749/K8.cluster.setup.by.kshitij.pdf)

[K8 cluster setup using KUBEADM tool.docx](https://github.com/codesclutter/kubernetes/files/9974750/K8.cluster.setup.using.KUBEADM.tool.docx)

Interesting link : https://phoenixnap.com/kb/how-to-install-kubernetes-on-centos
