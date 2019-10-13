# Sample commands

* Deploy Mosquitto

`kubectl apply -f mosquitto-pod.yaml -f mosquitto-service.yaml -f mosquitto-storage-persistentvolumeclaim.yaml`

* Get pods

`kubectl get pods`

* Get shell into the container

`kubectl exec -it mosquitto -- /bin/sh`