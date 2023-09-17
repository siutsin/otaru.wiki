# How to setup RPI with Waveshare PoE HAT (B) and Install K3s from scratch

## Update Packages

```
sudo apt update && sudo apt upgrade -y
```

## Enable I2C Interface

Enable I2C Interface following the official [guide](https://www.waveshare.com/wiki/PoE_HAT_(B)).

```
sudo raspi-config
Interfacing Options -> I2C -> Yes

sudo reboot
```

## Install WiringPi

Check the latest version at [https://github.com/WiringPi/WiringPi/releases](https://github.com/WiringPi/WiringPi/releases).

```
cd /tmp
wget https://github.com/WiringPi/WiringPi/releases/download/2.61-1/wiringpi-2.61-1-arm64.deb && sudo dpkg -i wiringpi-2.61-1-arm64.deb && gpio -v
```

## Install bcm2835

```
cd /tmp
wget -qO- http://www.airspayce.com/mikem/bcm2835/bcm2835-1.73.tar.gz | tar xvz
cd bcm2835-1.73 && sudo ./configure && sudo make && sudo make check && sudo make install && cd /tmp
```

## Install Python Library

```
sudo apt update && sudo apt install python3-pip && sudo pip install RPi.GPIO && sudo apt install python3-smbus && sudo apt autoremove -y
```

## Display Info on OLED Display

```
cd /tmp
git clone https://github.com/siutsin/Waveshare_PoE_HAT-B.git && bash Waveshare_PoE_HAT-B/setup.sh
```

## Set static IP for the wireless interface

Get router's IP address. Take the address after "default via".

```
ip r
```

Add the following lines to `/etc/dhcpcd.conf`.

```
interface wlan0
static ip_address=192.168.1.150/24
static routers=192.168.1.254
static domain_name_servers=192.168.1.254
```

## Master Node

> This is not HA setup - 1 master and 2 worker nodes

Install master node

* Bind master node IP Address
* Disable Traefik
* Enable secrets encryption
* chomod of the kubeconfig

```
curl -sfL https://get.k3s.io | INSTALL_K3S_EXEC="--bind-address 192.168.1.150" sh -s - --disable traefik --secrets-encryption --write-kubeconfig-mode=644
```

## Worker Node


Get `node-token`.

```
sudo cat /var/lib/rancher/k3s/server/node-token
```

Install `k3s-agent`.

```
curl -sfL https://get.k3s.io | K3S_TOKEN=<node-token> K3S_URL="https://192.168.1.150:6443" sh -
```
