Auto-completion is always a good idea. Here are the steps to do the same in the VMs to enable auto-completion for your K8 cluster :

1. Install auto-completion bash

#yum install bash-completion

2. Move the commands of K8 in the auto completion directory (the below command is for `kubectl`, for other tools, follow the same approach and replace `kubectl` with the desired tool name e.g. `kubeadm`)

#kubectl completion bash | sudo tee /etc/bash_completion.d/kubectl > /dev/null

3. Apply the changes to the `bash`

#exec bash


