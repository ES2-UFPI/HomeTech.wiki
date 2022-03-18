# Ferramentas
* Nodejs
* MongoDb
* Docker
* React Native

## Instalação das ferramentas

1. Docker (Ubuntu e Distros linux)

```
sudo apt update
sudo apt upgrade

#Pacotes de Pré-requisitos
sudo apt-get install  curl apt-transport-https ca-certificates software-properties-common 

#Adicione os Repositórios do Docker
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
sudo apt update

#Instalar Docker
sudo apt install docker-ce

#Verificar Status do Docker
sudo systemctl status docker
```
Caso seu sistema operacional seja outro use esse <a href="https://www.docker.com/products/docker-desktop/"> link </a>

2. Nodejs
Para instalar o nodejs use esse <a href="https://nodejs.org/en/download/"> link </a>
 
3. MongoDb
* Para instalar o mongo pode-se se fazer de duas formas ou instalar direto na máquina, ou rodar em um contêiner via docker, no caso usaremos docker.

```
# pull da imagem docker
docker pull tutum/mongodb

#Criar servidor sem senha(ambiente de desenvolvimento)
docker run -d -p 27017:27017 -p 28017:28017 -e AUTH=no tutum/mongodb

# com senha
docker run -d -p 27017:27017 -p 28017:28017 -e MONGODB_PASS="mypass" tutum/mongodb

#ver containers
docker ps -a

#Iniciar container
docker start ID_DO_Container
```

## Rodar ambiente

1. Nodejs 
```
# Inicializar node
npm init -y

# Instalar typescript como dependência global 
npm install -g typescript

# Typecasting e configuração
tsc --init

# Instalar express para subir servidor
npm i express
npm i @types/express

# para persistência de dados instale os modulos do mongo
npm i mongo mongoose
npm i -D @types/mongoose
```

