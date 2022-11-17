Setup the GITHUB to your master node so that you can move all your contents to your GH repository. 

Here are the steps : 

### 1. Go to the "master" node and generate the SSH key

`#ssh-keygen`

2. Add the public key to your github account 

(i) Copy the RSA pub key 

`#cat id_rsa.pub`

(ii) Paste this pub key to your github account 

Go to : Settings > SSH and GPG keys > New SSH Key and add your key

3. Accessing the repo 

(i) Do the git clone (**Make sure the link is SSH one**)

`#git clone git@github.com:codesclutter/kubernetes.git`

(ii) navigate to the repo directory 

`#cd kubernetes/`

(iii) check the contents 

`#ls`

4. Verify if everything is working correctly or not  

(i) Check your branch

`#git branch`

(ii) make some minute change to a file or create a test file to the current directory 

(iii) Do a git push

`#git add *`
`#git commit -m "added all local files to GH"`
`#git push`

5. Done!! You will see message something like 

```Counting objects: 8, done.
Delta compression using up to 2 threads.
Compressing objects: 100% (6/6), done.
Writing objects: 100% (7/7), 32.96 KiB | 0 bytes/s, done.
Total 7 (delta 0), reused 0 (delta 0)
To git@github.com:codesclutter/kubernetes.git
   568ed8d..9e5ec3a  main -> main
```
