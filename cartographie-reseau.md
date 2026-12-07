# 2. CARTOGRAPHIE DU RÉSEAU

## 2.1. Identification de la machine cible

L'identification de la configuration réseau de la machine Ubuntu Server a été réalisée à l'aide de la commande :

```bash
ip -br a
```

Cette commande permet d'afficher les interfaces réseau ainsi que leurs adresses IP.

Les résultats obtenus sont les suivants :

| Paramètre | Valeur |
|---|---|
| Interface réseau | ens33 |
| État de l'interface | UP |
| Adresse IPv4 | 172.21.7.10 |
| Préfixe réseau | /24 |
| Adresse de boucle locale | 127.0.0.1 |

La machine Ubuntu Server dispose donc d'une interface réseau active et d'une adresse IPv4 permettant son identification sur le réseau du laboratoire.

## 2.2. Découverte des services avec Nmap

La reconnaissance des services a été réalisée depuis Kali Linux avec la commande suivante :

```bash
nmap -sV -oN jalon2_nmap_services.txt 172.21.7.10
```

L'option `-sV` permet d'identifier les services et leurs versions, tandis que `-oN` permet d'enregistrer les résultats dans un fichier texte.

## 2.3. Résultats de la reconnaissance

Le scan a permis d'obtenir les résultats suivants :

| Port | Protocole | État | Service | Version |
|---|---|---|---|---|
| 22 | TCP | Ouvert | SSH | OpenSSH 8.2p1 Ubuntu 4ubuntu0.13 |

Les 999 autres ports TCP examinés apparaissent comme fermés.

La machine cible a été détectée comme active avec une latence de 0,0058 seconde.

## 2.4. Représentation de la cartographie

La première cartographie technique peut être représentée ainsi :

```text
       ENVIRONNEMENT DE LABORATOIRE
                    |
             Réseau local
             172.21.7.0/24
                    |
          +---------+---------+
          |                   |
       Kali Linux         Ubuntu Server
       Audit               Cible
                              |
                       172.21.7.10
                              |
                         TCP / 22
                              |
                         Service SSH
                       OpenSSH 8.2p1
```

## 2.5. Conclusion

La première reconnaissance a permis d'identifier la machine Ubuntu Server et de mettre en évidence un service SSH accessible sur le port TCP 22.

Cette découverte constitue une première base pour l'analyse des expositions réseau et l'évaluation des risques associés à la configuration du serveur.
