#kubectl get pods

```
NAME          READY   STATUS    RESTARTS   AGE
app-1-g2bbz   1/1     Running   0          113s
db-1-f7tgn    1/1     Running   0          113s
app-1-sql7x   1/1     Running   0          113s
db-1-97ztv    1/1     Running   0          113s
db-1-t5sr2    1/1     Running   0          113s
app-1-2h2kl   1/1     Running   0          113s
app-1-zzxdf   1/1     Running   0          113s
auth          1/1     Running   0          113s
db-1-b99bs    1/1     Running   0          113s
app-2-z4cd9   1/1     Running   0          113s
db-2-w22pk    1/1     Running   0          113s
```

#kubectl get pods --show-labels

```
NAME          READY   STATUS    RESTARTS   AGE   LABELS
app-1-g2bbz   1/1     Running   0          62s   bu=finance,env=dev,tier=frontend
db-1-f7tgn    1/1     Running   0          62s   env=dev,tier=db
app-1-sql7x   1/1     Running   0          62s   bu=finance,env=dev,tier=frontend
db-1-97ztv    1/1     Running   0          62s   env=dev,tier=db
db-1-t5sr2    1/1     Running   0          62s   env=dev,tier=db
app-1-2h2kl   1/1     Running   0          62s   bu=finance,env=dev,tier=frontend
app-1-zzxdf   1/1     Running   0          62s   bu=finance,env=prod,tier=frontend
auth          1/1     Running   0          62s   bu=finance,env=prod
db-1-b99bs    1/1     Running   0          62s   env=dev,tier=db
app-2-z4cd9   1/1     Running   0          62s   env=prod,tier=frontend
db-2-w22pk    1/1     Running   0          62s   bu=finance,env=prod,tier=db
```

Q. How many pods are there with label `env=dev` ? 

#kubectl get pods --show-labels | grep env=dev

```
app-1-g2bbz   1/1     Running   0          2m48s   bu=finance,env=dev,tier=frontend
db-1-f7tgn    1/1     Running   0          2m48s   env=dev,tier=db
app-1-sql7x   1/1     Running   0          2m48s   bu=finance,env=dev,tier=frontend
db-1-97ztv    1/1     Running   0          2m48s   env=dev,tier=db
db-1-t5sr2    1/1     Running   0          2m48s   env=dev,tier=db
app-1-2h2kl   1/1     Running   0          2m48s   bu=finance,env=dev,tier=frontend
db-1-b99bs    1/1     Running   0          2m48s   env=dev,tier=db
```

Count the number of pods : 

#kubectl get pods --show-labels | grep env=dev | wc -l

```
#controlplane ~ ➜  kubectl get pods --show-labels | grep env=dev | wc -l

7
```