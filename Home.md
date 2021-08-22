# Criando um container docker com uma imagem do MySql

## Instale o Docker em seu sistema operacional
Para Linux : https://docs.docker.com/engine/install/ubuntu/ <br>
Para Windows: https://docs.docker.com/desktop/windows/install/

## Linux. Em um terminal, execute o seguinte comando:
docker run --name loja -d -p 3306:3306 --network nome_da_sua_rede -e MYSQL_ROOT_PASSWORD=senha -v /home/nome_do_usuario:/var/lib/mysql mysql:5.6

## Windows. Em um terminal, execute o seguinte comando:
docker run --name loja -d -p 3306:3306 --network nome_da_sua_rede -e MYSQL_ROOT_PASSWORD=senha -v seu_diretorio_aqui:/var/lib/mysql mysql:5.6

## Client para se conectar ao server do MySql
Em um novo terminal utilize o seguinte comando:<br>
docker run --name cli-mysql -it --network nome_da_sua_rede --rm mysql mysql -hloja -uroot -p