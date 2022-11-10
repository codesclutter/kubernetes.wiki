In order to get a kubectl on some other computer (e.g. laptop) to talk to your cluster, you need to copy the administrator kubeconfig file from your control-plane node to your workstation like this:

#scp root@<master-node-ip>:/etc/kubernetes/admin.conf .
(dot represents the current path as the destination)

#kubectl --kubeconfig ./admin.conf get nodes