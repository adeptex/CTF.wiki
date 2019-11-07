# Install Docker in Kali
https://medium.com/@calypso_bronte/installing-docker-in-kali-linux-2018-1-ef3a8ce3648
```bash
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo apt-key add -
echo 'deb https://download.docker.com/linux/debian stretch stable' > /etc/apt/sources.list.d/docker.list
apt-get update
apt-get remove docker docker-engine docker.io
apt-get install docker-ce
```

# Delete all Docker images (cleaning)
```bash
#!/bin/bash
docker stop $(docker ps -a -q)
docker rm $(sudo docker ps -a -q)
```

# PWNing Docker
* https://speakerdeck.com/madhuakula/breaking-and-pwning-docker-containers-and-kubernetes-clusters-all-day-devops-2019