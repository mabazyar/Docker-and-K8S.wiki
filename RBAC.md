# RBAC

RBAC is used to define an authorization-set for a specified user

The following shows the way how an RBAC-ROLE YAML file is defined to permit a user to work with the pods:
```
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: devops
rules:
  - apiGroups: [""]
    resources: ["pod"]
    verbs: ["get", "list", "add", "update", "create"]
  - apiGroups: [""]
    resources: ["configMap"]
    verbs: ["create"]
```

So, now the defined RBAC-ROLE needs to be linked to a particular user. This is called role-binding

```
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: ali-devops-role-binding
subjects:
- kind: User
  name: ali
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: developer
  apiGroup: rbac.authorization.k8s.io
```

## Note
1. There is a possibility to have a user limited working within a specified namespace, by putting the namespace key:value 
   under the metadata. Take, for example:

   ```
   namespace: developers 
   ```
   If the namespace is not defined into the YAML file, the default namespace is picked up implicitly.
2. The granular rules also can be defined to permit a user working with a limited defined amount of pods. This is done by adding resourceNames under the rules, like so:
   ```
   rules:
   - apiGroups: [""]
     resources: ["pods"]
     resourceNames: ["pod1", "pod2"]
     verbs: ["create", "delete", "get"]
   ``` 
3. Within the RBAC-ROLE YAML file under the rules section, apiGroups has to be detailed based on the target resources. As such, by performing the following command:
   ```
   kubectl explain <the resource name> | grep VERSION
   ```
   It depicts which apiGroup it belongs to as per below:
   If it returns **v1**, so apiGroups needs to be set like the following:
       
       apiGroups: [""]
   
   Otherwise, put whatever the command outputs, but take away every single character from slash (/) onward, for example:
   
       
       apiGroups: ["extentions"]
       
       apiGroups: ["apps"]
       
       apiGroups: ["certificates.k8s.io"]
4. There is a possibility to easily get #3 done. This is done by performing the following command:
   ```
   kubectl api-resources | grep -iw <api-resource-name> | aws '{ print $3 }'
   ``` 
   whatever the command returns, needs to be written for the apiGroups value, for example, the following is the result for deployments:
   ```
   apiGroups: ["apps", "extensions"]
   ```
# Commands

1. To list out the defined roles
   ```
   kubectl get roles
   ```
2. To list out the defined role-bindings
   ```
   kubectl get rolebindings
   ```
3. To check out if you have access to a particular resource, you can easily communicate with k8s, like so:
   ```
   kubectl auth can-i delete nodes
   ```
   ```
   kubectl auth can-i create deployments
   ```
   ```
   kubectl auth can-i delete pods
   ```

   To impersonate a user to see if it has specific access, the following command is used:
   ```
   kubectl auth can-i create pods --as tom
   ```
   It is even possible to dive dipper to see if a particular user has access to a designated namespace:
   ```
   kubectl auth can-i create pods --as joe --namespace staging
   ```