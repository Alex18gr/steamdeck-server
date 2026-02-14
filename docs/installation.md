# Installation

## Docker

Initially we need to install docker to the machine

``` bash
sudo apt install docker.io docker-compose
sudo systemctl enable docker
sudo systemctl start docker

# add your user to the docker group
sudo usermod -a -G docker $USER
newgrp docker
```

logout and then login again

Then check that docker works

``` bash
docker run hello-world
docker ps -a
```

### Configure ZFS with docker

It is very useful to have a ZFS partition for this setup, ubuntu with docker. Some of the benefits are the following:

- Copy-on-write: Instant container creation
- Snapshots: Backup containers very fast
- Compression: Less space
- Data integrity: Checksums
- Deduplication: If enabled

To enable this you have to create a ZFS partition from an unallocated part of the hard drive or a dedicated drive. In steamdeck you can reserve a partition of the main drive. Then you must do the following steps:


Stop docker
``` bash
sudo systemctl stop docker
```

Create a ZFS dataset for docker. You have to already have a ZFS partition named `local-storage` in this example.
``` bash
sudo zfs create local-storage/docker
```

Set docker to use ZFS 

Create or edit /etc/docker/daemon.json:
``` bash
sudo nano /etc/docker/daemon.json
```

add the following
``` json
{
  "storage-driver": "zfs",
  "storage-opts": [
    "zfs.fsname=local-storage/docker"
  ]
}
```

Start docker again
``` bash
sudo systemctl start docker
```

check that docker uses ZFS
``` bash
docker info | grep -i storage
```
you must see `Storage Driver: zfs`.

## Kubernetes (optional)

``` bash
# Install K3s
curl -sfL https://get.k3s.io | sh -

# Check that it runs
sudo k3s kubectl get nodes

# Copy kubeconfig to use without sudo
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown $USER:$USER ~/.kube/config
```

### Important
In order for the reverse proxy to work we need to disable Traefik on kubernetes.

``` bash
# Stop k3s
sudo systemctl stop k3s

# Edit the service file
sudo nano /etc/systemd/system/k3s.service
# add commands in lie ExecStart the following: --disable traefik --disable servicelb

# Restart
sudo systemctl daemon-reload
sudo systemctl start k3s

```



