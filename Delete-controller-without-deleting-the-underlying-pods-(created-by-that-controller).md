Here's is the command for the same :  

```
#kubectl delete rc --cascade=false myrc123
```

p.s. the above command is deprecated. You should use the below command to achieve the same.

or 

```
#kubectl delete rc myrc123 --cascade=orphan
```