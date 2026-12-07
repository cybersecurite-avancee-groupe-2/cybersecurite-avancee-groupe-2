ANALYSE DES VULNÉRABILITÉS
3.1. Présentation
À la suite de la reconnaissance effectuée avec Nmap, une première analyse des services accessibles sur la machine Ubuntu Server a été réalisée.
Cette analyse vise à identifier les éventuelles faiblesses pouvant affecter la sécurité du serveur.
3.2. Analyse du service SSH
Le scan a révélé la présence du service suivant :
•	Service : SSH
•	Port : 22/TCP
•	Version détectée : OpenSSH 8.2p1 Ubuntu 4ubuntu0.13
Le protocole SSH permet l'administration distante d'un système Linux à travers une connexion sécurisée.
Cependant, une mauvaise configuration de ce service peut entraîner plusieurs risques :
•	Tentatives répétées de connexion par force brute.
•	Utilisation de mots de passe faibles.
•	Connexion directe du compte administrateur.
•	Utilisation de configurations d'authentification insuffisamment sécurisées.
La présence du port 22 ouvert ne constitue pas à elle seule une vulnérabilité.
Une investigation complémentaire est nécessaire pour vérifier la configuration du service.
3.3. Première identification des risques
Élément observé	Risque potentiel	Vérification nécessaire
Port 22 ouvert	Tentatives de connexion non autorisées	Vérifier la configuration SSH
Service OpenSSH	Exploitation éventuelle d'une faiblesse logicielle	Vérifier les correctifs de sécurité
Administration distante	Compromission possible de comptes	Vérifier les méthodes d'authentification
3.4. Évaluation initiale
Le service SSH constitue le principal élément nécessitant une investigation complémentaire à ce stade.
La priorité est de vérifier :
•	La désactivation éventuelle de la connexion directe de root.
•	L'autorisation ou non de l'authentification par mot de passe.
•	La présence de mises à jour de sécurité.
•	La politique de gestion des comptes utilisateurs.
3.5. Conclusion
L'analyse initiale a permis de mettre en évidence une surface d'exposition réseau limitée aux informations actuellement recueillies.
Le service SSH représente un élément important à examiner, car il permet l'accès distant à la machine Ubuntu Server. 
