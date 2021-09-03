# Criando um container docker com uma imagem do MySql e Redis

## Instale o Docker em seu sistema operacional
Para Linux : https://docs.docker.com/engine/install/ubuntu/ <br>
Para Windows: https://docs.docker.com/desktop/windows/install/

------------------------MYSQL------------------------
## Server MySql:
docker run --name loja -d -p 3306:3306 -e MYSQL_ROOT_PASSWORD=1234 -v seu_diretorio_aqui:/var/lib/mysql mysql:5.6

## Client MySql
Em um novo terminal utilize o seguinte comando:<br>
docker run --name cli-mysql -it --rm mysql mysql -hloja -uroot -p

------------------------REDIS------------------------
## Server Redis
docker run --name loja-redis -d redis:6.2.5

## Client Redis
docker run -it --rm redis redis-cli -h loja-redis