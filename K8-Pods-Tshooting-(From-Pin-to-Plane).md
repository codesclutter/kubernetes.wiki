Some basic commands for Tshoot : 
The errors ss here : 

![image](https://user-images.githubusercontent.com/96595431/201882133-d14cd2e1-016f-417d-b17a-cd5f8b339e6c.png)


1. #kubectl get pods

2. #kubectl describe pods -n kube-system (To see the "system-generated" kubernetes pods)

<img width="961" alt="Screenshot 2022-11-15 at 5 55 09 PM" src="https://user-images.githubusercontent.com/96595431/201919214-3a2c69aa-d51d-431c-bf7c-fa807c7e927f.png">


#kubectl describe pods -n kube-system kube-controller-manager-master

<img width="1571" alt="Screenshot 2022-11-15 at 5 55 52 PM" src="https://user-images.githubusercontent.com/96595431/201919335-877e0b95-fa5a-4f08-9467-36b5dfda6b56.png">

