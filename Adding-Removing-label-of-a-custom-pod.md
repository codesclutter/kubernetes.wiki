# Adding a label

1. Create the pod

```
#kubectl run web-server-1 --image=nginx
```



2. Remove `default` label (`**run**` being the default tag of the pod)

```
#kubectl label pod web-server-1 run-
```

<img width="1311" alt="Screenshot 2022-11-28 at 6 07 15 PM" src="https://user-images.githubusercontent.com/96595431/204279483-632f78d1-c1da-4416-8284-e516252e5c26.png">



3. Add a custom label to the pod

```
#kubectl label pod web-server-1 team=dev
```


<img width="1500" alt="Screenshot 2022-11-28 at 6 07 55 PM" src="https://user-images.githubusercontent.com/96595431/204279657-e881aded-434a-4d08-9bc4-c00be17c14b5.png">


# Removing a custom label from the pod : 

```
#kubectl label pod web-server-1 team-
```

# Create a pod with the label at the time of the creation of the pod (**very useful command**)

```
#kubectl run web-server --image=nginx --labels team=dev
```