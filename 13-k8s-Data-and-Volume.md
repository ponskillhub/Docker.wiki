# state

```
state is data created and used by your application which must not be lost
```

# volumes

```
k8s can mount volumes
volumes lifetime depends on the pods lifetime
```

## emptyDir

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: story
spec:
  replicas: 1
  selector:
    matchLabels:
      app: story
  template:
    metadata:
      labels:
        app: story
    spec:
      containers:
        - name: story
          image: ponjagannath/kub-data-demo
          volumeMounts:
            - mountPath: /app/story # This is the path inside the container
              name: story-volume
      volumes:
        - name: story-volume
          emptyDir: {}

```

## hostpath

create bind mounts on the host machine.

## CSI - Container Storage Interface

# persistent volume

persistent volume is independent of nodes and pods.

```
apiVersion: v1
kind: PersistentVolume
metadata:
  name: host-pv
spec:
  capacity: 1Gi
  volumeMode: Filesystem
  accessModes:
    - ReadWriteOnce
  hostpath:
    path: /data
    type: DirectoryOrCreate
```

```
PS C:\Users\Ponjagannath.T\Documents\ponskillhub\Docker\13 k8s data and volumes\kub-data-05-pv-and-pvc> kubectl get pv  
NAME      CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS   CLAIM              STORAGECLASS   REASON   AGE
host-pv   1Gi        RWO            Retain           Bound    default/host-pvc   standard                92s
```

```
PS C:\Users\Ponjagannath.T\Documents\ponskillhub\Docker\13 k8s data and volumes\kub-data-05-pv-and-pvc> kubectl get pvc
NAME       STATUS   VOLUME    CAPACITY   ACCESS MODES   STORAGECLASS   AGE
host-pvc   Bound    host-pv   1Gi        RWO            standard       2m
```

# Environmental variables

```
const filePath = path.join(__dirname, process.env.STORY_FOLDER, 'text.txt');
```

# Environmental variables and configMaps

```
apiVersion: v1
kind: ConfigMap
metadata:
  name: data-store-env
data:
  folder: 'story'
```


