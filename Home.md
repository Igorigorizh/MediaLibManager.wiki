Welcome to the MediaLibManager wiki!
![MediaLibManager](https://disk.yandex.ru/i/bxjuCr-qjGeLog)
## Docker KB articles in russian:
### HABR
[Docker Compose: от разработки до продакшена](https://habr.com/ru/company/otus/blog/512404/)

[Практические рекомендации по работе с Docker для Python-разработчиков](https://habr.com/ru/company/wunderfund/blog/586778/)

[Вы неправильно используете docker-compose](https://habr.com/ru/post/550634/)

[Хранение данных в контейнерах](https://habr.com/ru/company/southbridge/blog/534334/)
## Installation (Debian)

[Debian](https://docs.docker.com/engine/install/debian/)

sudo apt update

sudo apt-get update

sudo apt-get install docker-ce docker-ce-cli containerd.io
#### Docker-compose
sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose

sudo chmod +x /usr/local/bin/docker-compose

sudo ln -s /usr/local/bin/docker-compose /usr/bin/docker-compose
### Особенности установки Pillow на Raspberry Pi
apt install libjpeg8-dev zlib1g-dev

### [Enable forwarding from Docker containers to the outside world](https://docs.docker.com/network/bridge/)🔗
By default, traffic from containers connected to the default bridge network is not forwarded to the outside world. To enable forwarding, you need to change two settings. These are not Docker commands and they affect the Docker host’s kernel.

1. Configure the Linux kernel to allow IP forwarding.

$ sysctl net.ipv4.conf.all.forwarding=1

2. Change the policy for the iptables FORWARD policy from DROP to ACCEPT.

$ sudo iptables -P FORWARD ACCEPT

### [Подробно о docker и iptables](https://codepoetry.ru/post/docker-iptables/)
### [how-to-install-phpliteadmin-database-in-a-raspberry-pi](https://randomnerdtutorials.com/how-to-install-phpliteadmin-database-in-a-raspberry-pi/)
#### Changes to 2021 installation 
1. php7.3
2. apache2 port 90 since 80 reserved for apache2 in docker environment
3. phpLiteAdmin_v1-9-8-2
$sudo apt-get install --fix-missing php7.3 libapache2-mod-php7.3 php7.3-sqlite -y
$sudo wget https://bitbucket.org/phpliteadmin/public/downloads/phpLiteAdmin_v1-9-8-2.zip

if data base file not visible check apache2 logs and when error found--> "PHP Fatal error:  Uncaught Error: Call to undefined function mb_strlen() in"
then it is necessary install php7.3-mbstring and !restart apache2:

$sudo apt install php7.3-mbstring

$sudo service apache2 restart

