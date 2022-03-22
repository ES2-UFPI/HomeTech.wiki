# Ferramentas

 <a href="https://nodejs.org/en/" target="_blank"> <img src="https://walde.co/wp-content/uploads/2016/09/nodejs_logo.png" alt="aws" width="80" height="80"/> </a>    <a href="https://docs.mongodb.com/" target="_blank"> <img src="https://propus.com.br/wp-content/uploads/2016/08/mongodb.png" alt="mongo" width="80" height="80"/> </a>  <a href="https://www.docker.com/" target="_blank"> <img src="https://www.mundodocker.com.br/wp-content/uploads/2015/06/docker_facebook_share.png" alt="mongo" width="80" height="80"/> </a>   <a href="https://reactnative.dev/" target="_blank"> <img src="https://www.pinpng.com/pngs/m/510-5100567_react-native-svg-transformer-allows-you-import-svg.png" alt="mongo" width="80" height="80"/> </a>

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
docker run --name mongo -d -p 27017:27017 -p 28017:28017 -e MONGO_INITDB_ROOT_USERNAME=admin mongo 

# com senha
docker run --name mongo -d -p 27017:27017 -p 28017:28017 -e MONGO_INITDB_ROOT_USERNAME=admin -e MONGODB_PASS="mypass" mongodb

#ver containers em execução
docker ps -a

#Iniciar container
docker start ID_DO_Container

#Parar container
docker stop ID_DO_Container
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


2. Expo 
```
npm install --global expo-cli #  para usar cli de comandos do expo

expo init my-project # começar projeto

expo start # iniciar projeto expo
```
Acesse o link para mais informações <a href="https://reactnative.dev/docs/components-and-apis"> link </a>

### Link para Tutorial em video
<a href="https://drive.google.com/file/d/1TnmJvnMich511-sb_wxGNQ-luYo4EXVi/view"> link </a>