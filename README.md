# Devoir SOAP - Architecture Métier & Service
# Objectif du projet
Ce projet illustre l’implémentation d’un système SOAP en Java avec une architecture modulaire Maven multi-modules, comprenant :

Un module metier contenant toute la logique métier (entités, DAO, services, etc.)

Un module soap exposant des services web SOAP via JAX-WS

Le projet manipule deux entités principales : Sector (Secteur) et Classe, avec des opérations de création, lecture, mise à jour et suppression.

# Technologies utilisées
Java 11+

Maven

JAX-WS (Java API for XML Web Services)

MySQL

JDBC (pour la connexion)

Servlet API (via web.xml)

IDE : Eclipse / IntelliJ

# Structure du projet

devoir-soap-metier/

│

├── metier/                 → Module contenant la logique métier

│   ├── entity/             → Entités JPA (Sector, Classe)

│   ├── dto/                → Objets de transfert de données

│   ├── dao/                → Interfaces et implémentations DAO

│   ├── service/            → Interfaces et implémentations métier

│   ├── mapper/             → Conversion Entity <-> DTO

│   ├── config/             → Connexion MySQL

│   └── exception/          → Classe NotFoundException

│

├── soap/                   → Module exposant les services SOAP

│   ├── endpoint/           → Webservices (DevoirServiceImpl)

│   └── webapp/WEB-INF/     → Configuration web.xml & sun-jaxws.xml

│

├── pom.xml                 → POM parent

# Description des packages
# entity
Sector.java, Classe.java : contiennent les champs de base avec getters/setters

# dto
SectorDTO.java, ClasseDTO.java : classes utilisées pour échanger des données

# dao
Interfaces DAO (SectorDao, ClasseDao) avec leurs implémentations (SectorDaoImpl, ClasseDaoImpl) qui utilisent JDBC pour interagir avec la base

# service
SectorServiceImpl, ClasseServiceImpl : logique métier pour les entités

# mapper
SectorMapper, ClasseMapper : convertissent les entités en DTOs et inversement

# exception
NotFoundException : levée lorsqu'une entité n’est pas trouvée

# config
MySQLConnection.java : établit la connexion à la base MySQL

# endpoint
DevoirServiceImpl.java : implémente le service SOAP exposé (ex: getAllSectors, createClasse...)

ServiceFactory.java : centralise l’accès aux services métiers

web.xml et sun-jaxws.xml : fichiers de configuration pour déployer le webservice

# Configuration base de données
Le projet utilise une base MySQL. Voici le script SQL à exécuter :


CREATE DATABASE soap_db;


USE soap_db;


CREATE TABLE sectors (

    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);


CREATE TABLE classes (

    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    sector_id INT,
    FOREIGN KEY (sector_id) REFERENCES sectors(id)
);
Dans MySQLConnection.java, changez les valeurs si besoin :


String url = "jdbc:mysql://localhost:3306/soap_db";
String user = "root";
String password = "";
# Lancer le projet dans un IDE
Ouvrir le projet dans Eclipse ou IntelliJ (pom.xml racine)

Effectuer un Maven > Update Project

Assurez-vous que Tomcat est configuré dans votre IDE

Faites un clic droit sur le module soap > Run on Server (Tomcat)

Accédez à : http://localhost:8080/soap/DevoirService?wsdl

# Tester les Webservices SOAP
Utilisez SoapUI ou Postman (mode SOAP) avec le WSDL suivant :


http://localhost:8080/soap/DevoirService?wsdl
Exemples d’opérations disponibles pour la classe sectors et pareil pour classes:

getAllSectors()

getSectorById(int id)

createSector(SectorDTO)

deleteSector(int id)

getAllClasses()

createClasse(ClasseDTO)

# Auteur
Projet réalisé par Aminata Gueye dans le cadre du devoir de Java, Master 1 Génie Logiciel Groupe 1 - ISI.

