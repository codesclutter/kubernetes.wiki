Is it taking too long to delete a pod ? Try this :

```
#kubectl delete pods < pod-name> --force
```

or 

```
#kubectl delete pod --force --grace-period=0 <pod-name>
```

To save time, you can use alias for the complete command :

```
#alias kdp='kubectl delete pod --force --grace-period=0'
```