# Setup guide
## Minion
1. Put the following .env file in the directory where you will start minion
```
HOST=10.0.15.11
TCP_PORT=10000
MASTER_HOST=10.0.15.10
MASTER_PORT=2131
```
2. Start it with command
```shell=
sudo docker run --rm --env-file .env -p 10000:10000 project2ds/minion
```

## Master
1. Create folder with dfs.conf
```shell=
[master]
block_size = 16384
replication_factor = 2
```
2. Run master with
```shell=
sudo docker run --rm -v /home/ubuntu/master/master_volume:/master -p 2131:2131 project2ds/master
```

## Client
1. Create .env file with the following:
```
MASTER_HOST=10.0.15.10
MASTER_PORT=2131
```

2. Start the client with the following command 
```shell=
sudo docker run --rm -it --env-file .env -v client_files:/client project2ds/client /bin/sh
# python /client.py
```
