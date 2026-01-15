# troubleshooting dns1

- Auteur(s) : Baptiste Grolaux
- Date : 24 novembre 2025
- Usage des IAGs : Aucun

## 1. Bug Report

Le directeur se plaint de problèmes de connexion Internet ou d’accès aux services de l’entreprise.

Le bug est reproductible en utilisant la simulation GNS3 fournie.
-Démarrer les deux postes clients et les deux serveurs.
  -Sur le serveur DHCP : lancer la commande « dhcpd -d » dans le répertoire /etc/dhcp/.
  -Sur le résolveur DNS : lancer la commande « named -g » dans le répertoire /etc/bind/.

Voici le schéma représentant l’infrastructure analysée, avec son adressage IP :
<img width="865" height="728" alt="Screenshot 2025-11-25 172250" src="https://github.com/user-attachments/assets/c1c036a3-1514-43df-971a-7a956788c30c" />

Pour mettre en évidence le bug, ouvrir une console sur le poste « direction » et simuler une navigation Web via un ping www.google.com : le ping échoue.

## 2. Collecte des symptômes

Vérifier la connectivité Internet avec un ping.
Le résultat attendu est un message ICMP Echo Reply.
Le résultat obtenu est bien une réponse aux sondes ping, cf. ci-dessous.

<img width="627" height="215" alt="image" src="https://github.com/user-attachments/assets/b1590883-d0af-42e3-98e4-9fb35aaaa8d5" />

**conclusion la direction possède donc bien d'une connectivité internet**

Vérifier le fonctionnement correct du DNS.

Le message d’erreur parle d’une panne dans la résolution de noms. Nous pouvons soupçonner qu’il y a un problème au niveau du DNS.

on peut donc faire un netstat sur le résolveur pour verifier qu'il fonctionne : 
<img width="1114" height="194" alt="image" src="https://github.com/user-attachments/assets/41193b68-ea41-42cd-9076-a23ceef524a4" />
le service fonction correctement.

nous pouvons  aussi le tester en effectuant une requête via dig directement vers lui, depuis le client.
<img width="688" height="445" alt="image" src="https://github.com/user-attachments/assets/943a41b6-d10b-40c8-a567-1d8945e25d38" />

**Conclusion : le DNS n’est pas configuré correctement et n’autorise pas la récursion**

## 3. Identification et description du problème 

La connectivité réseau et le fonctionnement au niveau de la couche transport sont corrects : le problème se situe à la couche applicative.
La sortie de la commande ping www.google.com indique un problème de résolution de noms.
En analysant la sortie de dig, nous pouvons constater un problème de demande de récursion non acceptée par le serveur DNS.

En consultant le fichier de configuration /etc/bind/named.conf, nous trouvons ceci :
<img width="483" height="293" alt="image" src="https://github.com/user-attachments/assets/600d7683-a55f-4318-b578-c2842e40316e" />

La ligne concernant la récursion indique effectivement un réseau erroné.

## 4. Proposition de solution 
Le problème peut être résolu rapidement en remplaçant l’adresse du réseau par celle du bon réseau et en redémarrant le serveur.

Pour vérifier que le bug est bien corrigé, il suffit de reproduire le ping qui mettait le problème en évidence :
<img width="801" height="258" alt="image" src="https://github.com/user-attachments/assets/1c34a847-ad11-413d-9200-0060f379d195" />
