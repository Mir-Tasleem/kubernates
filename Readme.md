Get Nodes
 ```
  kubectl get nodes
 ```
 
Get Pods
```
kubectl get pods
```

Describe Pod
```
kubectl describe pod <pod-name> -n <namespace>
```

increased log levels
```
kubcetl get pod <pod-name> --v=9
```

store a key-value pair in an etcd cluster
```
etcdctl put <key> <value>
```

get a key-value pair from an etcd cluster
```
etcdctl get <key>
```

delete a key-value pair from an etcd cluster
```
etcdctl del <key>
````

get pod details using etcdctl
```
etcdctl get <pod-name> -n <namespace>
            or
etcdctl get pods -A | grep <keyword>
```

get current namespace
```
kubectl config view --minify --output 'jsonpath={..namespace}'
                or
kubectl config set-context --current --namespace=my-namespace
```

kubectl lower level manual binding 
```
kubectl create binding my-pod-binding --type=Binding --pod-name=my-pod --node-name=node-1 -o yaml --dry-run=client | kubectl apply -f -
```

check pod status and nodename
```
kubectl get pod <pod-name> -o wide
```

# Deleting a Pod

```
kubectl scale deployment <deployment-name> --replicas=0
```
```
kubectl delete pod <pod-name> -n <namespace>
```

evict the Pod Gracefully (Preferred in Production)
```
kubectl drain <node-name> --pod-selector=app=<your-app> --ignore-daemonsets --delete-emptydir-data
```
or we can manually delete the pod and cordon the pod.
```
kubectl delete pod <pod-name> -n <namespace>
kubectl cordon <node-name>
```


## Requests and Limits

Requests are the amount of resources that a container needs to run. Limits are the amount of resources that a container can use. 

```
apiVersion: v1
kind: Pod
metadata:
  name: resource-demo
spec:
  containers:
    - name: app
      image: nginx
      resources:
        requests:
          memory: "128Mi"
          cpu: "250m"
        limits:
          memory: "256Mi"
          cpu: "500m"
```

### Namespace level controls
```
apiVersion: v1
kind: ResourceQuota
metadata:
  name: mem-cpu-quota
  namespace: dev
spec:
  hard:
    requests.cpu: "2"
    requests.memory: 1Gi
    limits.cpu: "4"
    limits.memory: 2Gi
```

**Set default requests and limits for a namespace**
```
apiVersion: v1
kind: LimitRange
metadata:
  name: mem-limit-range
  namespace: dev
spec:
  limits:
  - default:
      memory: 512Mi
      cpu: 500m
    defaultRequest:
      memory: 256Mi
      cpu: 250m
    type: Container

```

## Autoscaling |  HPA vs VPA

Horizontal Pod Autoscaling (HPA) is a Kubernetes feature that automatically scales the number of pods in a deployment based on CPU or memory usage.
Vertical Pod Autoscaling (VPA) is a Kubernetes feature that automatically adjusts the resources (CPU and memory) allocated to a pod based on its usage.


***HPA***
``` 
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: webapp-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: webapp
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

***VPA***
``` 
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: webapp-vpa
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: webapp
  updatePolicy:
    updateMode: "Auto"   # Off | Initial | Auto | Recreate
```

## Health Probes

| Probe Type          | Purpose                                       | Typical Action on Failure          |
| ------------------- | --------------------------------------------- | ---------------------------------- |
| **Liveness Probe**  | Checks if the app is *alive*                  | Restarts the container             |
| **Readiness Probe** | Checks if the app is *ready* to serve traffic | Removes Pod from Service endpoints |
| **Startup Probe**   | Checks if the app has *successfully started*  | Waits before other probes start    |


***Liveness Probe***

If the probe fails → Kubernetes restarts the container (self-healing).
```
livenessProbe:
  httpGet:
    path: /healthz
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 5
  failureThreshold: 3
```

***Readiness Probe***

If it fails → Pod stays running but is removed from Service load balancer
```
readinessProbe:
  tcpSocket:
    port: 8080
  initialDelaySeconds: 5
  periodSeconds: 3
```

***Startup Probe***

This probe runs first, before liveness or readiness.
```
startupProbe:
  httpGet:
    path: /health
    port: 8080
  failureThreshold: 30
  periodSeconds: 10
`````

## Configmap and secret

```
apiVersion: v1
kind: Pod
metadata:
  name: myapp-pod
spec:
  containers:
    - name: myapp
      image: myapp:latest
      envFrom:
        - configMapRef:
            name: app-config
      env:
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: db-secret
              key: password
 
```

## RBAC

**Role**
```
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
namespace: default
name: pod-reader
rules:
- apiGroups: [""] # "" indicates the core API group
  resources: ["pods"]
  verbs: ["get", "watch", "list"]
```

**Role Bindings**

```
apiVersion: rbac.authorization.k8s.io/v1
# This role binding allows "jane" to read pods in the "default" namespace.
# You need to already have a Role named "pod-reader" in that namespace.
kind: RoleBinding
metadata:
  name: read-pods
  namespace: default
subjects:
# You can specify more than one "subject"
- kind: User
  name: krishna # "name" is case sensitive
  apiGroup: rbac.authorization.k8s.io
roleRef:
  # "roleRef" specifies the binding to a Role / ClusterRole
  kind: Role #this must be Role or ClusterRole
  name: pod-reader # this must match the name of the Role or ClusterRole you wish to bind to
  apiGroup: rbac.authorization.k8s.io
```
*create cluster role*
```
kubectl create clusterrole node-reader --verb=get,list,watch --resource=nodes
```

*create cluster role binding*
```
kubectl create clusterrolebinding node-reader-binding --clusterrole=node-reader --user=adam
```

## Persistent Volume, Persistent volume claim

**Persistent Volume**
```
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-local
spec:
  capacity:
    storage: 1Gi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: /mnt/data
```

**Persistent Volume Claim**
```
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pvc-local
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
```

**Storage Class**
```
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: local-storage
provisioner: kubernetes.io/no-provisioner
volumeBindingMode: WaitForFirstConsumer
```

