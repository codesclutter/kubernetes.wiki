1. To see all system images in K8 cluster : 

#kubectl get pods --namespace kube-system -o jsonpath="{.items[*].spec.containers[*].image}"

2. To see all images that are there for pods : 

#kubectl get pods -o jsonpath="{.items[*].spec.containers[*].image}"

Hope that helps debug something!!!!