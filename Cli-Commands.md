### Start replica on host network
```
docker run -d -it --network="host" -P --expose 9502-9504 -v /mnt/stor1:/stor1 <openebs/longhorn:ImageTag> launch replica --frontendIP <frontendIP> --listen <ReplicaIp>:9502 --size <size> /stor1
```
/mnt/stor1 -- Storage for replica
### Start controller on public network with one replica
```
docker run -d --network="host" -P --expose 3260 --expose 9502-9504 --expose 9501 <openebs/longhorn:ImageTag> launch controller --frontend gotgt --frontendIP <frontendIP> --replica tcp://<Replica IP>:9502 <vol-name>
```
### Start controller on public network with multiple replicas
```
docker run -d --network="host" -P --expose 3260 --expose 9502-9504 --expose 9501 <openebs/longhorn:ImageTag> launch controller --frontend gotgt --frontendIP <frontendIP> --replica tcp://<Replica1 IP>:9502 --replica tcp://<Replica2 IP>:9502 <vol-name>
```
### Add a replica from the controller (Not needed any more, replicas automatically register themselves at controller)
```
docker exec -it <Controller's Container ID> longhorn add-replica tcp://<Replica IP>:9502
```
### List replicas
```
docker exec -it <Controller's Container ID> longhorn replica ls
```
### Remove a replica to the controller
```
docker exec -it <Controller's Container ID> longhorn rm-replica tcp://<Replica IP>:9502
```
### Create snapshot
```
docker exec -it <Controller's Container ID> longhorn snapshot create
```
### List snapshots
```
docker exec -it <Controller's Container ID> longhorn snapshot ls
```
### Revert to snapshot
```
docker exec -it <Controller's Container ID> longhorn snapshot revert <snapshot ID>
```