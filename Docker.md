# Instalação do Docker

### Site do Docker - [https://www.docker.com/](https://www.docker.com/)
### Página de instalação do docker engine - [https://docs.docker.com/engine/install/](https://docs.docker.com/engine/install/)
### Linux Pós Install - [Página de comandos para o pós install](https://docs.docker.com/engine/install/linux-postinstall/)
<br>

### Table Plus - [Baixxar Table Plus](https://tableplus.com/download)
<br>


## Windows

* [Baixar Docker Desktop para Windows Intel ou AMD](https://desktop.docker.com/win/main/amd64/Docker%20Desktop%20Installer.exe?utm_source=docker&utm_medium=webreferral&utm_campaign=dd-smartbutton&utm_location=module&_gl=1*1q7ekk*_gcl_au*MTA2NTY1MzU1My4xNzQyNTA4OTc4*_ga*MTM2ODAxNzMzMy4xNzQyNTA4OTgy*_ga_XJWPQMJYHQ*MTc0MjUwODk4MS4xLjEuMTc0MjUwOTM0MS42MC4wLjA.)

* [Baixar Docker Desktop para Windows ARM](https://desktop.docker.com/win/main/arm64/Docker%20Desktop%20Installer.exe?utm_source=docker&utm_medium=webreferral&utm_campaign=dd-smartbutton&utm_location=module&_gl=1*1p60079*_gcl_au*MTA2NTY1MzU1My4xNzQyNTA4OTc4*_ga*MTM2ODAxNzMzMy4xNzQyNTA4OTgy*_ga_XJWPQMJYHQ*MTc0MjUwODk4MS4xLjEuMTc0MjUwOTM0MS42MC4wLjA.)



[video explicativo](https://www.youtube.com/live/VUdXocjaAS4)

## MacOs

* [Baixar Docker Desktop para MacOs Linha M](https://desktop.docker.com/mac/main/arm64/Docker.dmg?utm_source=docker&utm_medium=webreferral&utm_campaign=dd-smartbutton&utm_location=module&_gl=1*8523z*_gcl_au*MTA2NTY1MzU1My4xNzQyNTA4OTc4*_ga*MTM2ODAxNzMzMy4xNzQyNTA4OTgy*_ga_XJWPQMJYHQ*MTc0MjUwODk4MS4xLjEuMTc0MjUwOTM0MS42MC4wLjA.)

* [Baixar Docker Desktop para MacOs Linha Intel](https://desktop.docker.com/mac/main/amd64/Docker.dmg?utm_source=docker&utm_medium=webreferral&utm_campaign=dd-smartbutton&utm_location=module&_gl=1*r8x940*_gcl_au*MTA2NTY1MzU1My4xNzQyNTA4OTc4*_ga*MTM2ODAxNzMzMy4xNzQyNTA4OTgy*_ga_XJWPQMJYHQ*MTc0MjUwODk4MS4xLjEuMTc0MjUwOTM0MS42MC4wLjA.)



[video explicativo](https://www.youtube.com/live/VUdXocjaAS4)

## Linux

* [Baixar Docker Desktop para Linux](https://docs.docker.com/desktop/linux/install/?_gl=1*1gvq83u*_gcl_au*MTA2NTY1MzU1My4xNzQyNTA4OTc4*_ga*MTM2ODAxNzMzMy4xNzQyNTA4OTgy*_ga_XJWPQMJYHQ*MTc0MjUwODk4MS4xLjEuMTc0MjUwOTM0MS42MC4wLjA.)


#### Comandos para instalar docker engine

```shell
for pkg in docker.io docker-doc docker-compose docker-compose-v2 podman-docker containerd runc; do sudo apt-get remove $pkg; done
```

```shell
# Add Docker's official GPG key:
sudo apt-get update
sudo apt-get install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
```

```shell
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

```shell
sudo docker run hello-world
```



#### Comandos Pos Install

```shell
sudo groupadd docker
```

```shell
sudo usermod -aG docker $USER
```

```shell
newgrp docker
```

```shell
docker run hello-world
```


[video explicativo](https://www.youtube.com/live/VUdXocjaAS4)



