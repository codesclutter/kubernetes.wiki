Here are the tips you can frequently use : 

1. Networking in K8
--> * All containers/PODs can communicate to one another without NAT
    * All nodes can communicate with all containers and vice-versa without NAT

2. Alias
--> * #alias kdp='kubectl delete pod --force --grace-period=0'

3. Count the number of lines from output :

--> https://github.com/codesclutter/kubernetes/wiki/Calculate-the-line-count-of-output-from-kubectl-command 

4. See all the running processes :

#ps -ef|grep node