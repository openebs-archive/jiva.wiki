### Command to get replicas from controller
```
curl http://<controlIp>:9501/v1/replicas
```
### Command to get status from a replica
```
curl http://<ReplicaIp>:9502/v1/replicas
```
### Command to get the volume information
```
curl http://<controlIp>:9501/v1/volumes
```
### Command to list snapshots
```
curl http://<ReplicaIp>:9502/v1/replicas
```
The chain key has the snapshot list
### Create snapshot
```
curl -H "Content-Type: application/json" -X POST -d '{"name":"<Snapshot name>"}' http://192.168.43.174:9501/v1/volumes/<Volume ID>?action=snapshot
```
### Revert to snapshot
```
curl -H "Content-Type: application/json" -X POST -d '{"name":"<Snapshot name>"}' http://192.168.43.174:9501/v1/volumes/<Volume ID>?action=revert
```