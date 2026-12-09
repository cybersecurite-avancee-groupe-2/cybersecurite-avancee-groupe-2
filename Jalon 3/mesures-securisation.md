# 3.2. PRÉSENTATION DES MESURES DE SÉCURISATION ET JUSTIFICATION DES CHOIX

À partir des observations effectuées lors du deuxième jalon, plusieurs mesures de sécurisation ont
été retenues afin de renforcer la protection du serveur Ubuntu de CAMEROUN BUSINESS SERVICES (CBS).

Ces mesures visent principalement à limiter les accès non autorisés, protéger les ressources du système, 
contrôler les communications réseau et garantir la disponibilité des données.

## 1. Sécurisation des accès utilisateurs

La première mesure consiste à renforcer la gestion des comptes utilisateurs présents sur le serveur Ubuntu.

Chaque utilisateur devra disposer uniquement des droits nécessaires à l'exécution de ses tâches.
Les comptes inutilisés ou non autorisés devront être identifiés et désactivés lorsque cela est justifié.

Cette mesure permettra de limiter les possibilités d'accès abusif au système et de réduire les conséquences d'une éventuelle compromission de compte.

## 2. Sécurisation du service SSH

Le deuxième jalon a permis d'identifier le service SSH accessible sur le port 22/TCP. 
Ce service permet l'administration distante du serveur et nécessite donc une attention particulière.

Les mesures envisagées sont les suivantes :

- Désactiver la connexion directe du compte administrateur root à distance.
- Privilégier l'authentification par clés SSH lorsque cela est possible.
- Utiliser des mots de passe robustes si l'authentification par mot de passe est conservée.
- Limiter les connexions SSH aux utilisateurs autorisés.
- Surveiller les tentatives de connexion échouées.

Ces mesures permettront de réduire les risques d'accès non autorisés et les tentatives de compromission des comptes.

La présence du port 22 ouvert ne constitue toutefois pas, à elle seule, une vulnérabilité. 
Une vérification complémentaire de la configuration SSH sera nécessaire.

## 3. Mise en place d'un pare-feu

Un pare-feu sera proposé afin de contrôler les communications entrantes vers le serveur.

L'objectif sera de limiter les connexions aux seuls services nécessaires au fonctionnement et à l'administration du serveur.

L'outil UFW (Uncomplicated Firewall), disponible sur Ubuntu, pourra être utilisé pour mettre en œuvre cette mesure.

Une attention particulière devra être accordée à l'autorisation du port SSH avant 
toute activation du pare-feu, afin d'éviter de perdre l'accès distant au serveur.

## 4. Mise à jour du système

Le maintien du système à jour constitue une mesure essentielle de sécurité.

Les mises à jour permettent notamment de corriger des failles de sécurité découvertes dans le système d'exploitation et dans les logiciels installés.

Il sera donc nécessaire de vérifier les mises à jour disponibles et d'appliquer les correctifs appropriés.

Cette mesure contribuera à réduire les risques liés à l'utilisation de logiciels présentant des vulnérabilités connues.

## 5. Protection des fichiers et répertoires

Les permissions des fichiers et répertoires devront être vérifiées afin de s'assurer que seuls
les utilisateurs autorisés peuvent consulter ou modifier les ressources sensibles.

Les droits d'accès seront définis selon le principe du moindre privilège.

Cette mesure permettra de limiter les modifications non autorisées et de protéger les données du serveur.

## 6. Surveillance des journaux système

La surveillance des journaux permettra de suivre les événements importants qui se produisent sur le serveur.

Une attention particulière sera accordée aux événements liés aux connexions SSH, aux échecs d'authentification et aux activités inhabituelles.

L'utilisation de l'outil Journalctl permettra de consulter les journaux du système et de faciliter l'identification d'éventuels comportements suspects.

## 7. Mise en place des sauvegardes

Une stratégie de sauvegarde devra être envisagée afin de protéger les données importantes du serveur.

Les sauvegardes permettront de restaurer les informations en cas de suppression accidentelle, de panne ou d'incident de sécurité.

Elles devront être réalisées régulièrement et conservées dans un emplacement adapté, distinct du serveur lorsque cela est possible.

## Conclusion

Les mesures proposées visent à améliorer progressivement le niveau de sécurité du serveur Ubuntu. Leur mise en œuvre devra être précédée d'une vérification de
l'état actuel du système afin d'éviter toute modification inadaptée.
