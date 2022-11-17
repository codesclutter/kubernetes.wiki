K8 does not officially support **_DOCKER_** now. Its is CRI (Container Runtime Interface) that works with `containerd`.

If you run the below command, it won't show you the containers even when it is being present on the same worker node : 

`#ctr containers list`

<img width="840" alt="Screenshot 2022-11-16 at 6 11 32 PM" src="https://user-images.githubusercontent.com/96595431/202183329-0b6b22b3-4645-44ad-a29b-bcd2660b3b9e.png">



This is because the container is not present in the default namespace of that worker node (explicitly created by that worker node). hence we have to specify the K8 namespace in order to get the list of containers created by the master on the worker node.

Here is the command (found after a lot of effort) : 

`#ctr --namespace k8s.io containers ls`

<img width="841" alt="Screenshot 2022-11-16 at 6 11 14 PM" src="https://user-images.githubusercontent.com/96595431/202183279-ae9cb6e4-9b7d-4bbb-a6bb-68acc8ba543c.png">


We can also use the below command to see all the running containers :

`#crictl ps`

In case you want in-depth analysis for the same, refer this official GitHub issue for K8 : 

https://github.com/containerd/containerd/issues/1815


Kudos!! Happy Learning.
