Welcome to the Projet-Multisig-inchain wiki!

# Prérequis

Une machine avec Docker installé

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

- Ajout du conteneur Postgres (port 5432)

~~~
sudo docker run --name postgres \
-e POSTGRES_USER=postgres \
-e POSTGRES_PASSWORD=mysecretpassword \
-p 5432:5432 \
--network=reseau-iroha \
-d postgres:9.5
~~~


