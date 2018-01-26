Présentation

Ce document décrit la procédure d'installation de MySQL et de restauration de données dans un environnement Linux.

 
Installation de MySQL et des outils d'administration

MySQL est un système de gestion de base de données distribué sous licence GPL et téléchargeable à l'adresse suivante: http://www.mysql.com/

Il est nécessaire de récupérer le package d'installation sur le site web de MySQL.

> wget http://repo.mysql.com/mysql-community-release-el7-5.noarch.rpm

Lancez l'installation du package via la commande rpm

> rmp -ivh mysql-community-release-el7-5.noarch.rpm

Créez le lien de la repository

> ls -1 /etc/yum.repos.d/mysql-community*

Lancez enfin l'installation

> yum install mysql-server

Activez le service mysqld au démarrage

> sudo /usr/bin/systemctl enable mysqld

Démarrez le service mysqld

> sudo /usr/bin/systemctl start mysqld

 
Sécurisation de MySQL

Sécurisez MySQL

> sudo /usr/bin/mysql_secure_installation

Ce script permet la sécuritation de MySQL en:

- modifiant le mot de passe de l'utilisateur root

- supprimer la base de données de test

- empêcher l'accès anonyme à la base de données

 
Configuration du Pare-Feu

 Si le pare-feu est activé, il est nécessaire d'ajouter la règle d'ouverture du port de connexion de MySQL, par défaut 3306.

> sudo firewall-cmd --add-port=3306/tcp --permanent

> sudo firewall-cmd --reload

 
Paramétrage du fichier my.cnf

Le fichier my.cnf contient l'ensemble des paramétrages de MySQL et se trouve dans le dossier /etc/.

Le paramétrage est indiqué ici.