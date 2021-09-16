Welcome to the MediaLibManager wiki!
## Docker KB articles in russian:
### HABR
[Docker Compose: от разработки до продакшена](https://habr.com/ru/company/otus/blog/512404/)

[Вы неправильно используете docker-compose](https://habr.com/ru/post/550634/)

[Хранение данных в контейнерах](https://habr.com/ru/company/southbridge/blog/534334/)
## Installation (Debian)

[Debian](https://docs.docker.com/engine/install/debian/)
sudo apt update

sudo apt-get update

sudo apt-get install docker-ce docker-ce-cli containerd.io

### Особенности установки Pillow на Raspberry Pi
apt install libjpeg8-dev zlib1g-dev

### [Enable forwarding from Docker containers to the outside world](https://docs.docker.com/network/bridge/)🔗
By default, traffic from containers connected to the default bridge network is not forwarded to the outside world. To enable forwarding, you need to change two settings. These are not Docker commands and they affect the Docker host’s kernel.

1. Configure the Linux kernel to allow IP forwarding.

$ sysctl net.ipv4.conf.all.forwarding=1

2. Change the policy for the iptables FORWARD policy from DROP to ACCEPT.

$ sudo iptables -P FORWARD ACCEPT
