Welcome to the Projet-Multisig-inchain wiki!

# Prérequis

Une machine avec Git et Docker installé

Installation de docker
~~~
sudo apt-get install curl
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
sudo apt-get update
apt-cache policy docker-ce
sudo apt-get install -y docker-ce
~~~


# Mise en place du réseau Iroha

La premiere version de Iroha utilise une base de données PostGreSQL ou RocksDB.
D'abord on va créer un réseau Docker pour permettre aux conteneurs Postgres et Iroha de communiquer sur un réseau virtuel :

- Création du réseau : 

~~~
sudo docker network create reseau-iroha
~~~

- Ajout du conteneur Postgres (configuration sur le port 5432):

~~~
sudo docker run --name postgres \
-e POSTGRES_USER=postgres \
-e POSTGRES_PASSWORD=mysecretpassword \
-p 5432:5432 \
--network=reseau-iroha \
-d postgres:9.5
~~~

- Création d'un volume de stockage persistant nommé "blockstore" pour storer les blocks sur notre blockchain.

~~~
sudo docker volume create blockstore
~~~

- Configurer Iroha sur le réseau. telecharger le code à partir du repo Ihora (https://github.com/hyperledger/iroha) (installer Git si nécessaire)

~~~
sudo apt-get install git
git clone -b develop https://github.com/hyperledger/iroha --depth=1
~~~

- Démarrer le conteneur Iroha : 
(genesis block set up)

~~~
sudo docker run -it --name iroha \
-p 50051:50051 \
-v $(pwd)/iroha/example:/opt/iroha_data \
-v blockstore:/tmp/block_store \
--network==reseau-ihora== \
--entrypoint=/bin/bash \
hyperledger/iroha:latest
~~~



Lancer le conteneur Iroha

~~~
irohad --config config.docker --genesis_block genesis.block --keypair_name node0
~~~


