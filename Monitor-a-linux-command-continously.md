Place `watch` in front of a command to see its output (every 2 seconds).

Here is an example : 

#watch kubectl get pods -o wide

To watch the output every 1 second continously (-n <timeout>): 

#watch -n 1 kubectl get pods -o wide

The `watch` command is very useful in K8 troubleshooting.