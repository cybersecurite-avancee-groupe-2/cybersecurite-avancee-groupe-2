
# 3.3. CHOIX DES OUTILS ET JUSTIFICATION DES CHOIX

## 1. Présentation des outils retenus

Dans le cadre de l'audit et de la sécurisation du serveur Ubuntu de CAMEROUN BUSINESS SERVICES (CBS), 
plusieurs outils ont été retenus en fonction de leur utilité et de leur compatibilité avec l'environnement étudié.

### 1.1. Nmap

Nmap est un outil de reconnaissance réseau permettant d'identifier les machines actives, 

les ports ouverts et les services accessibles sur une machine.

Dans notre projet, il a été utilisé depuis la machine Kali Linux pour effectuer 
la reconnaissance du réseau de laboratoire et examiner les services accessibles sur le serveur Ubuntu cible.

Lors du deuxième jalon, le scan de services a notamment permis d'identifier le port 22/TCP ouvert et le service SSH.

### 1.2. OpenSSH

OpenSSH est un ensemble d'outils permettant d'établir des connexions sécurisées à distance entre des machines.

Dans notre environnement, le service SSH a été identifié sur le serveur Ubuntu. Il permet l'administration distante de la machine.

Sa configuration devra être examinée afin de vérifier les paramètres d'authentification et les restrictions d'accès.

### 1.3. UFW

UFW signifie Uncomplicated Firewall. Il s'agit d'un outil de gestion du pare-feu disponible sur Ubuntu.

Il permet de définir des règles afin d'autoriser ou de bloquer certaines connexions réseau.

Dans notre projet, UFW sera utilisé pour contrôler les communications entrantes vers le serveur et limiter l'accès aux services nécessaires.

### 1.4. APT

APT est le gestionnaire de paquets utilisé sur les distributions Ubuntu et Debian.

Il permet d'installer, de mettre à jour et de gérer les logiciels présents sur le système.

Dans le cadre de notre projet, il sera utilisé pour vérifier les mises à jour disponibles
et appliquer les correctifs nécessaires au maintien de la sécurité du serveur.

### 1.5. Journalctl

Journalctl est un outil permettant de consulter les journaux collectés par le système de journalisation de Linux, notamment systemd-journald.

Il permet d'examiner les événements système, les erreurs et certaines activités liées aux connexions.

Dans notre projet, il sera utilisé pour surveiller les événements importants et faciliter l'identification d'éventuelles activités inhabituelles.

### 1.6. GitHub

GitHub est une plateforme de gestion et d'hébergement de dépôts de code et de documents.

Dans notre projet, il permettra de centraliser les fichiers du rapport, 
les résultats des vérifications et les captures d'écran. Il facilitera également le travail collaboratif entre les membres de l'équipe.

## 2. Justification du choix des outils

Le choix de ces outils repose sur leur capacité à répondre aux besoins identifiés lors des précédentes étapes de l'audit.

| Outil | Rôle dans le projet | Justification du choix |
|---|---|---|
| Nmap | Reconnaissance réseau | Permet d'identifier les ports ouverts et les services accessibles sur le serveur. |
| OpenSSH | Administration distante | Permet d'examiner et de renforcer la sécurité des connexions à distance. |
| UFW | Gestion du pare-feu | Permet de contrôler les connexions entrantes grâce à des règles de filtrage. |
| APT | Gestion des paquets | Permet de maintenir le système et les logiciels à jour. |
| Journalctl | Consultation des journaux | Permet de surveiller les événements système et les activités de connexion. |
| GitHub | Gestion documentaire | Facilite la conservation des résultats et la collaboration entre les membres de l'équipe. |

Ces outils ont été retenus parce qu'ils sont adaptés à l'environnement Ubuntu Server et 
permettent de couvrir plusieurs aspects complémentaires de la sécurisation.

Nmap sera principalement utilisé pour la reconnaissance et les vérifications.
OpenSSH, UFW, APT et Journalctl contribueront aux opérations de sécurisation et de contrôle du système. 
GitHub assurera le suivi documentaire et la collaboration.

## 3. Conclusion

Les outils sélectionnés permettront d'accompagner les différentes étapes de sécurisation du serveur Ubuntu.
Leur utilisation contribuera à examiner les services accessibles, renforcer les accès,
contrôler les communications réseau, maintenir le système à jour et surveiller les événements importants.
