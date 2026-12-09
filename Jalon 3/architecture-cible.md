# 3.1. CONCEPTION DE L'ARCHITECTURE CIBLE

## 1. Présentation de l'environnement étudié

À la suite des opérations de reconnaissance réalisées lors du deuxième jalon, notre équipe dispose d'une meilleure connaissance de l'environnement informatique étudié.

L'audit concerne uniquement le serveur Ubuntu de CAMEROUN BUSINESS SERVICES (CBS). La machine Kali Linux est utilisée comme poste d'investigation pour effectuer les opérations de reconnaissance et les vérifications techniques.

Les caractéristiques de la machine cible sont les suivantes :

- Système d'exploitation : Ubuntu Server.
- Nom d'hôte : donald.
- Adresse IP : 172.21.7.10.
- Interface réseau : ens33.
- État de l'interface : UP.
- Port ouvert identifié : 22/TCP.
- Service associé : SSH.
- Version détectée : OpenSSH 8.2p1 Ubuntu 4ubuntu0.13.

## 2. Description de l'architecture cible

L'architecture cible proposée a pour objectif de renforcer la sécurité du serveur Ubuntu tout en maintenant les fonctionnalités nécessaires à son administration.

Elle repose sur plusieurs mécanismes complémentaires :

- La gestion des utilisateurs et des droits d'accès.
- La sécurisation du service SSH.
- Le filtrage des connexions réseau avec un pare-feu.
- La mise à jour régulière du système.
- La protection des fichiers et répertoires.
- La surveillance des journaux système.
- La sauvegarde des données importantes.

La machine Kali Linux permettra de réaliser les vérifications techniques depuis le réseau de laboratoire.
Le serveur Ubuntu constituera la seule machine concernée par les mesures de sécurisation de cet audit.

## 3. Schéma de l'architecture cible

[INSÉRER ICI LE SCHÉMA DE L'ARCHITECTURE CIBLE]

Figure 1 : Architecture cible proposée pour la sécurisation du serveur Ubuntu de CBS.

## 4. Justification de l'architecture proposée

Cette architecture a été retenue afin de répondre aux risques identifiés lors du deuxième jalon.

La sécurisation du service SSH permettra de mieux contrôler les connexions à distance. 
Le pare-feu contribuera à limiter les communications entrantes aux services nécessaires. 
La gestion des comptes et des permissions permettra de réduire les accès non autorisés.

Les mises à jour, la surveillance des journaux et les sauvegardes contribueront respectivement à maintenir le système à jour, 
à détecter les activités inhabituelles et à préserver les données importantes.

Il convient de préciser que cette architecture représente une solution cible proposée.
Les mécanismes présentés devront être vérifiés et mis en œuvre lors de la phase pratique.
