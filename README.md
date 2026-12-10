---
title: "Atelier : Création d'un portail captif avec pfSense"
description: "Mets en place un portail captif avec pfSense, avec des utilisateurs et des groupes dédiés à sa gestion et à la connexion."
show_toc: true
---

## Introduction

Un portail captif force les clients d'un réseau à afficher une page web d'authentification avant de pouvoir se connecter à Internet.  
Il est généralement utilisé pour fournir un accès Internet dans des lieux publics tels que les aéroports, les hôtels et les cafés. Les utilisateurs doivent souvent saisir des informations d'identification ou regarder une publicité avant d'accéder à Internet.  
**pfSense** permet d'implémenter un portail captif. Cet atelier va te guider pour en mettre un en place.

![](images/logo-pfsense.png)

## 🤓 Objectifs

- ✅ Mettre en place un portail captif
- ✅ Configurer les utilisateurs et les groupes

## Pré-requis

Avoir validé la ressource suivante :

[Voir la ressource "Installation du firewall pfSense"](https://simplonco.github.io/infra-installation-du-firewall-pfsense/)

---

## 🔧 Prérequis techniques

Pour cet atelier, tu vas avoir besoin des ordinateurs suivants :

* Un ordinateur avec **pfSense** installé avec les règles de pare-feu par défaut et avec 2 interfaces réseaux :
  * La première nommée `WAN` sera dirigée vers l'extérieur du réseau, soit ici Internet.
  * La seconde nommée `LAN` sera dirigée vers le réseau interne, là où seront les autres ordinateurs.
* Un ordinateur client sous Windows ou Linux sur le réseau `LAN`.
* Un ordinateur d'administration sous Windows ou Linux sur le réseau `LAN`.

Au niveau du réseau :

* Le réseau interne `LAN` sera configuré en `10.10.0.0/16`.
* Les 3 ordinateurs (qui peuvent être des VM) doivent pouvoir communiquer à travers ce réseau.
* Les 2 ordinateurs client et administration doivent pouvoir aller sur Internet.

Prépare les machines comme demandé et une fois le tout correctement configuré, passe à la suite.

## 🔬 Création d'un utilisateur et d'un groupe de gestion

Pour ne pas utiliser le compte d'administration, tu vas créer un utilisateur `PortalManager` qui fera partie du groupe `PortalManagers` et qui pourra gérer le portail captif.  
Sur l'ordinateur d'administration, ouvre un navigateur web et connecte-toi à la console pfSense.

Il faut prendre l'habitude d'utiliser des bonnes pratiques à chaque fois que tu en as l'occasion.  
Ici, la création d'utilisateurs de gestion qui ne sont pas l'administrateur du pare-feu.
{:.alert-info}

**Création du groupe** :

* Va dans **System --> User manager**, tu dois voir le compte d'administration `admin`.
* Va dans l'onglet **Groups**, tu dois voir 2 groupes, `All` et `admins`, dans lesquels il y a le compte `admin`.
* Clique sur **+Add**.
* Crée le groupe suivant :
  * **Nom du groupe** : `PortalManagers`
  * **Scope** : `Local`
  * **Description** : `Utilisateurs gestionnaires du portail`
  * **Group membership** : `admin`
* Une fois le groupe sauvegardé, tu reviens à la fenêtre précédente.

**Ajout des privilèges au groupe** :

* Clique sur l'icône du stylo sur la ligne du groupe que tu viens de créer.
* Dans la partie **Assigned Privileges**, clique sur **+Add** et ajoute les privilèges suivants :
  * `WebCfg – Status: Captive Portal` (voir le statut des utilisateurs connectés)
  * `WebCfg – System: User Manager` (accès à la page de gestion des utilisateurs « User Manager »)
* Sauvegarde la configuration.

**La gestion des utilisateurs et des groupes**

Plus d'informations sur cette gestion.

[https://www.provya.net/?d=2020/06/09/09/48/31-pfsense-la-gestion-des-utilisateurs](https://www.provya.net/?d=2020/06/09/09/48/31-pfsense-la-gestion-des-utilisateurs)

**Création et ajout d'un utilisateur au groupe de gestion** :

Attention, la casse est importante.
{:.alert-warning}

* Dans la fenêtre, va sur l'onglet **Users** et clique sur **+Add**.
* Crée le compte suivant :
  * **Username** : `PortalManager`
  * **Password** : donne un mot de passe
  * **Full name** : `Utilisateur autorisé à créer des utilisateurs du Portail Captif`
  * **Group membership** : sélectionne le groupe créé précédemment (`PortalManagers`), clique sur **Move to "Member of" list** et sauvegarde la configuration.

Tu viens de créer un utilisateur `PortalManager` qui est autorisé à créer des utilisateurs pour la connexion et l'utilisation du portail captif.

## 🔬 Création d'un utilisateur autorisé à se connecter

**Création du groupe** :

* Va dans l'onglet **Groups** et clique sur **+Add**.
* Crée le groupe suivant :
  * **Nom du groupe** : `PortalUsers`
  * **Scope** : `Local`
  * **Description** : `Utilisateurs du portail`
  * **Group membership** : ne rien sélectionner
* Une fois le groupe sauvegardé, tu reviens à la fenêtre précédente.

**Ajout des privilèges au groupe** :

* Clique sur l'icône du stylo sur la ligne du groupe que tu viens de créer.
* Dans la partie **Assigned Privileges**, clique sur **+Add** et ajoute le privilège suivant :
  * `User – Services: Captive Portal login` (autorisé seulement à se connecter au portail captif)
* Sauvegarde la configuration.

**Création et ajout d'un utilisateur au groupe des utilisateurs autorisés à se connecter au portail captif** :

Attention, la casse est importante.

* Dans la fenêtre, va sur l'onglet **Users** et clique sur **+Add**.
* Crée le compte suivant :
  * **Username** : `UserTest`
  * **Password** : donne un mot de passe
  * **Full name** : `Utilisateur test du portail captif`
  * **Group membership** : sélectionne le groupe créé précédemment (`PortalUsers`), clique sur **Move to "Member of" list** et sauvegarde la configuration.

Quitte la console d'administration.

Tu viens de créer un utilisateur `UserTest` qui est autorisé à se connecter au portail captif.

## Utilisation du compte de gestion

Connecte-toi à la web console avec le compte de gestion `PortalManager`.

Tu peux constater que le tableau de bord auquel tu as accès est restreint.  
Par rapport aux privilèges que tu as donnés au compte, tu n'as que les fonctions de **création d'utilisateur** et le **statut du portail captif**.

**Création d'un autre utilisateur autorisé à se connecter au portail captif** :

Attention, la casse est importante.

* Va dans **System --> User manager** et clique sur **+Add**.
* Crée le compte suivant :
  * **Username** : `UserTest2`
  * **Password** : donne un mot de passe
  * **Full name** : `Utilisateur test numéro 2 du portail captif`
  * **Group membership** : sélectionne le groupe `PortalUsers`, clique sur **Move to "Member of" list** et sauvegarde la configuration.

Quitte la console d'administration.

Avec le compte de gestion `PortalManager` (et non le compte `admin`), tu viens de créer un utilisateur `UserTest2` qui est autorisé à se connecter au portail captif.

## 🔬 Création et configuration du portail captif

Connecte-toi à la web console avec le compte `admin`.

* Va dans **Services --> Captive portal** et, dans la fenêtre qui s'ouvre, clique sur **+Add**.
* Configure le portail captif de la manière suivante :
  * **Zone name** : `LabPortal`
  * **Zone description** : `Portail captif`
  * **Enable Captive Portal** : à activer
  * **Interfaces** : sélectionne `LAN`
  * **Maximum concurrent connections** : `1` (limite le nombre de connexions simultanées d'un même utilisateur)
  * **Idle timeout (Minutes)** : `1` ou `2` (les clients seront déconnectés après cette période d'inactivité)
  * **Logout popup window** : active la case (une fenêtre popup permet aux clients de se déconnecter)
  * **Pre-authentication Redirect URL** : par exemple `http://www.google.fr/` (URL HTTP de redirection par défaut. Les visiteurs ne seront redirigés vers cette URL après authentification que si le portail captif ne sait pas où les rediriger)
  * **After authentication Redirection URL** : par exemple `http://www.google.fr/` (URL HTTP de redirection forcée. Les clients seront redirigés vers cette URL au lieu de celle à laquelle ils ont initialement tenté d'accéder après s'être authentifiés)
  * **Disable Concurrent user logins** : sélectionne `Disabled` (seule la connexion la plus récente par nom d'utilisateur sera active)
  * **Disable MAC filtering** : à activer (nécessaire lorsque l'adresse MAC du client ne peut pas être déterminée)
  * **Authentication Method** : sélectionne `Use an Authentication backend`
  * **Authentication Server** : sélectionne `Local Database`
  * **Secondary Authentication Server** : ne rien sélectionner !
  * **Local Authentication Privileges** : coche la case (autoriser uniquement les utilisateurs avec les droits de « Connexion au portail captif »)
* Sauvegarde la configuration.
* Dans la fenêtre, tu peux voir le portail captif.

Quitte la console d'administration.

On peut personnaliser la page d'accueil du portail pour l'adapter à une charte graphique par exemple.  
De même, la sécurité peut être renforcée avec le protocole **RADIUS**.

**Personnalisation de la page de login du portail captif**

Un projet GitHub que tu peux tester.

[https://github.com/felixhaeberle/pfsense-captive-portal](https://github.com/felixhaeberle/pfsense-captive-portal)
{:.alert-info}

## 🔍 Vérification de l'interception du portail captif sur le réseau LAN

**Sur l'ordinateur client** :

* Ouvre un navigateur internet.
* La page de login du portail captif doit s'ouvrir. Sinon, tape une URL valide en HTTP (et non en HTTPS) comme [http://neverssl.com](http://neverssl.com).

La redirection HTTPS vers HTTP ne peut pas fonctionner.  
Il faut un certificat valide pour que la redirection se fasse sans problème.
{:.alert-warning}

Tu peux remarquer que le nom du portail configuré apparaît dans l'URL : `zone=LabPortal`.

* Utilise l'un des comptes de test pour te connecter au portail captif et vérifie que tu arrives bien sur Internet.

**Sur l'ordinateur d'administration** :

* Connecte-toi avec un compte de gestion sur la web console de pfSense.
* Va sur le statut du portail captif.
* Constate que tu as une visibilité sur l'utilisateur que tu as utilisé sur l'ordinateur client pour te connecter au portail captif.

---

## ☝️ Résumé

pfSense te permet de créer et configurer un portail captif. Ce portail permet de filtrer les accès des utilisateurs vers un réseau externe.  
On peut personnaliser la page d'accueil.  
De même, on peut sécuriser la connexion avec RADIUS.

---

## 💪 Conclusion

L'atelier est réussi si les comptes que tu as créés te permettent de te connecter au portail captif et de sortir du réseau `LAN`.
