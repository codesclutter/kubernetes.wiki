Here is the list of common error faced by me so far playing with the K8 cluster.

This page will have 2 sections, one for the Basic errors and the other for the Advanced errors.

# Section - I : Basic Errors

1. `The connection to the server localhost:8080 was refused - did you specify the right host or port?`

You need to run `export KUBECONFIG=/etc/kubernetes/admin.conf`

This is w.r.t the terminal you are working. If you are opening the same node but in a different terminal, you need to run the above again on the new terminal.

Error:


<img width="1030" alt="Screenshot 2022-11-21 at 12 15 53 PM" src="https://user-images.githubusercontent.com/96595431/202983118-a096f890-aa50-4c32-8410-ec7578d7835e.png">


Solution:


<img width="1029" alt="Screenshot 2022-11-21 at 12 17 39 PM" src="https://user-images.githubusercontent.com/96595431/202983377-33db6643-4799-413c-9364-1ce2e68c5edb.png">


2.  Error due to system time/date 

Error : certificate error or delay in pods deployment, etc
Solution : Re-sync the date and time of all nodes using NTP server 

Follow the below commands : 

```
#yum install chrony
#timedatectl set-ntp status
#timedatectl set-ntp yes
#timedatectl  status
#systemctl restart chronyd
#date
#hwclock --systohc (Set the system hardware clock)
#date
```

