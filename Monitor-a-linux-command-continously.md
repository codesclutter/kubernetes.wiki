Place `watch` in front of a command to see its output (every 2 seconds).

Here is an example : 

_**#watch kubectl get pods -o wide**_

To watch the output every 1 second continously (-n <timeout>): 

_**#watch -n 1 kubectl get pods -o wide**_

The `watch` command is very useful in K8 troubleshooting.