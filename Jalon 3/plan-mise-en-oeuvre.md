
# 3.5. PLAN DE MISE EN ŒUVRE DES MESURES DE SÉCURISATION

## 1. Présentation du plan de mise en œuvre

Après avoir défini l'architecture cible et identifié les mesures de sécurisation adaptées à l'environnement étudié,
notre équipe prévoit une mise en œuvre progressive de ces mesures sur le serveur Ubuntu de CAMEROUN BUSINESS SERVICES (CBS).

Cette mise en œuvre aura pour objectif de renforcer la sécurité du serveur tout en préservant son fonctionnement normal.

Les opérations seront réalisées sur la machine cible identifiée lors du deuxième jalon :

- Système d'exploitation : Ubuntu Server.
- Nom d'hôte : donald.
- Adresse IP : 172.21.7.10.
- Interface réseau : ens33.
- Service distant identifié : SSH.
- Port correspondant : 22/TCP.

## 2. Étape 1 : Vérification de l'état initial du serveur

Avant toute modification, il sera nécessaire d'examiner la configuration actuelle du serveur.

Cette étape consistera à :

- Identifier les utilisateurs présents sur le système.
- Examiner la configuration du service SSH.
- Vérifier l'état du pare-feu UFW.
- Contrôler les mises à jour disponibles.
- Examiner les permissions des fichiers et répertoires importants.

Cette vérification permettra de connaître l'état réel du serveur avant l'application des mesures de sécurisation.

**Capture à insérer :** résultats des commandes de vérification de l'état initial du serveur.

## 3. Étape 2 : Renforcement des accès et de la configuration SSH

Cette étape consistera à examiner et à renforcer les paramètres d'accès au serveur.

Les actions envisagées seront :

- Vérifier les comptes utilisateurs existants.
- Contrôler les droits accordés aux utilisateurs.
- Vérifier l'autorisation de connexion directe du compte root.
- Examiner les méthodes d'authentification SSH.
- Appliquer les restrictions nécessaires aux connexions distantes.

L'objectif sera de limiter les possibilités d'accès non autorisés au serveur.

**Capture à insérer :** vérification de la configuration SSH et des comptes utilisateurs.

## 4. Étape 3 : Configuration du pare-feu

Cette étape portera sur la mise en place d'une politique de filtrage des communications réseau.

Les actions prévues seront :

- Vérifier si UFW est installé et activé.
- Définir les règles nécessaires au fonctionnement du serveur.
- Autoriser le port SSH avant l'activation du pare-feu si l'administration distante doit être conservée.
- Limiter les autres connexions entrantes non nécessaires.
- Vérifier les règles appliquées.

L'objectif sera de réduire les possibilités de connexion aux services non autorisés.

**Capture à insérer :** état du pare-feu UFW et règles de filtrage configurées.

## 5. Étape 4 : Mise à jour du système

Cette étape consistera à vérifier les mises à jour disponibles pour le serveur Ubuntu et à appliquer les correctifs nécessaires.

Les actions prévues seront :

- Actualiser la liste des paquets disponibles.
- Vérifier les mises à jour proposées.
- Installer les mises à jour appropriées.
- Vérifier le bon déroulement de l'opération.

Cette mesure contribuera à réduire les risques liés à l'utilisation de logiciels présentant des vulnérabilités connues.

**Capture à insérer :** vérification et installation des mises à jour du système.

## 6. Étape 5 : Protection des fichiers et surveillance du système

Cette étape portera sur la protection des ressources importantes et le suivi des événements du serveur.

Les actions envisagées seront :

- Vérifier les permissions des fichiers et répertoires sensibles.
- Corriger les permissions trop permissives lorsque cela est nécessaire.
- Consulter les journaux système.
- Examiner les événements liés aux connexions SSH.
- Définir une stratégie de sauvegarde des données importantes.

Ces opérations permettront de renforcer la protection des ressources et de faciliter la détection d'activités inhabituelles.

**Capture à insérer :** vérification des permissions, consultation des journaux et opérations de sauvegarde.

## 7. Étape 6 : Vérification de l'efficacité des mesures

Après la mise en œuvre des mesures, des vérifications seront effectuées afin d'évaluer leur efficacité.

Nmap pourra notamment être utilisé depuis la machine Kali Linux pour examiner à nouveau les ports et les services accessibles sur le serveur Ubuntu.

Les résultats obtenus seront comparés à ceux du deuxième jalon afin d'identifier les changements observés.

Cette vérification permettra notamment de s'assurer que seuls les services nécessaires restent accessibles.

**Capture à insérer :** nouveau scan Nmap réalisé depuis Kali Linux et résultats obtenus.

## 8. Conclusion

Le plan de mise en œuvre définit les différentes opérations qui permettront de renforcer progressivement la sécurité du serveur Ubuntu.

Chaque étape devra être réalisée avec prudence et accompagnée de vérifications afin 
de s'assurer que les modifications effectuées n'affectent pas le fonctionnement normal du serveur.

Les résultats des opérations seront documentés à l'aide de captures d'écran et conservés dans le dépôt GitHub du projet.

Ce plan constituera la base de la phase pratique de sécurisation et permettra d'évaluer les améliorations apportées à l'environnement étudié.
