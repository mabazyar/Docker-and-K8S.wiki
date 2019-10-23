# RBAC

RBAC is used to define an authorization-set for a specified user

The following shows the way how an RBAC YAML file is defined:
```
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: operator
rules:
  - apiGroups: [""]
    resources: ["pod"]
    verbs: ["get", "list", "add", "update", "create"]
  - apiGroups: [""]
    resources: ["configMap"]
    verbs: ["create"]
```

So, now the defined RBAC-set needs to be linked to a particular user. This is called role-binding

```
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
subjects:
- kind: User
  name: ali
  apiGroup: rbac.authorization.k8s.io
roleRef:
- kind: Role
  name: developer
  apiGroup: rbac.authorization.k8s.io
```

