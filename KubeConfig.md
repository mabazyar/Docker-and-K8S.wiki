## Kubeconfig

The kubeconfig demonstrates what user has access to what cluster.

Let's suppose:
A user called Ali has access to a cluster called kube-prod.
A user called Joe has access to a cluster called kube-stg.
A user called Tom has access to a cluster called kube-dev.

So the associated kubeconfig file is like so:

```
apiVersion: v1
kind: Config
current-context: ali@kube-prod
users:
- name: ali
  user:
    client-certificate: /etc/certs/ali.crt
    client-key: /etc/certs/ali.key
- name: joe
  user:
    client-certificate: /etc/certs/joe.crt
    client-key: /etc/certs/joe.key
- name: jack
  user:
    client-certificate: /etc/certs/jack.crt
    client-key: /etc/certs/jack.key
clusters:
- name: kube-prod
  cluster:
    server: https://kubeprod-server:6443
    certificate-authority: prodca.crt
- name: kube-stg
  cluster:
    server: https://kubestg-server:6443
    certificate-authority: stgca.crt
- name: kube-dev
  cluster:
    server: https://kubedev-server:6443
    certificate-authority: devca.crt
contexts:
- name: ali@kube-prod
  context:
    user: ali
    cluster: kube-prod
- name: joe@kube-stg
  context:
    user: joe
    cluster: kube-stg
- name: jack@kube-dev 
  context:
    user: tom
    cluster: kube-dev
```

The aforementioned YAML file consists of 3 separated sections:
1. Users
   It lists out the users planned to be used to work with the target clusters
2. Clusters
   It lists out the target clusters
3. Contexts
   To connect the dots between the defined users and clusters. 

### Note 
1. current-context sets the default context used by kubectl command.
2. The users can be restricted to access a designated namespace already defined in a particular cluster. This is done by using the following under the **contexts** section:
   ```
   namespace: prod-tier
   ```
3. There is a possibility to put the certificate-authority within the YAML file. This is done replacing the certificate-authority key with **certificate-authority-data** and the value is the base64 encoded certificate content:
   ```
   cat ca.crt | base64
   ```
   the key:value entry is like so:
   ```
   certificate-authority-data:
   <put the base64 encoded CA content here>
   ```
  
# Commands:

1. The following shows the content of the current kubeconfig file on the screen.
   ```
   kubectl config view
   ```
2. It sets the pre-defined current-context to something else meant to be.
   ```
   kubectl config use-context tom@kube-dev
   ```
3. To list out the current clusters
   ```
   kubectl get-clusters
   ```
4. To list out the current contexts
   ```
   kubectl get-contexts
   ```
5. To run the command against a specified kubeconfig file the following option needs to be entered
   ```
   --kubeconfig=/home/ali/myconfig
   ```
   for example, the below command shows the clusters defined in a given kubeconfig file:
   ```
   kubectl --kubeconfig=/home/ali/myconfig get-clusters
   ```
   The same for the contexts:
   ```
   kubectl --kubeconfig=/home/ali/myconfig get-contexts
   ``` 
