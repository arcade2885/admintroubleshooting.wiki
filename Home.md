# troubleshooting dns1

- Auteur(s) : Baptiste Grolaux
- Date : 24 novembre 2025
- Usage des IAGs : Aucun

## 1. Bug Report

Un bug report permet à l'utilisateur de documenter un problème afin que ceux qui s'occuperont de le résoudre disposent de suffisamment d'informations pour pouvoir reproduire le bug dans leur propre environnement de test.  
- le directeur se plaint de problèmes de connexion Internet ou d'accès aux services de l'entreprise
- Le bug est reproductible en utilisant la simulation GNS3 fournie.
    - Démarrer les deux postes clients et les deux serveurs.  
    - Sur le serveur DHCP : lancer la commande "dhcpd -d" dans le répertoire /etc/dhcp/. 
    - Sur le résolveur DNS : lancer la commande "named -g" dans le répertoire /etc/bind/.  

Voici le schéma représentant l'infrastructure analysée, avec son adressage IP : 
<img width="865" height="728" alt="Screenshot 2025-11-25 172250" src="https://github.com/user-attachments/assets/c1c036a3-1514-43df-971a-7a956788c30c" />

-Pour mettre en évidence le bug, ouvrir une console sur le poste "direction" et simuler une navigation Web via un "ping [www.google.com](http://www.google.com/)" : Le ping échoue.

## 2. Collecte des symptômes
vérifier connectivite internet avec un ping :

résultat attendu est un message icmp Echo Reply.

résultat obtenu est bine une reponce aux sondes Ping, crf ci dessous.

<img width="627" height="215" alt="image" src="https://github.com/user-attachments/assets/b1590883-d0af-42e3-98e4-9fb35aaaa8d5" />

**conclusion la direction possède donc bien d'une connectivité internet**

vérifie le fonctionnement correct du DNS
Le message d'erreur parle de panne dans la résolution de noms. Nous pouvons soupçonner qu'il y a un problème au niveau du DNS.
Pour s'assurer qu'il fonctionne, nous pouvons le tester en faisant une requête via dig directement vers lui, depuis le client

<img width="688" height="445" alt="image" src="https://github.com/user-attachments/assets/943a41b6-d10b-40c8-a567-1d8945e25d38" />

**conclusion le DNS n'es pas configurer correctement et n'autorise pas la récursion **

## 3. Identification et description du problème 

- La connectivité réseau et le fonctionnement au niveau de la couche transport sont correct : le problème est à la couche applicative.
- L'output du ping www.google.com nous indique un problème de résolution de noms
- en analysant le dig nous pouvons voir qu'il y a un problème de demande de récursion non accepter par le Serveur DNS

En consultant le fichier de config etc/bind/named.conf nous trouvons ceci 

<img width="483" height="293" alt="image" src="https://github.com/user-attachments/assets/600d7683-a55f-4318-b578-c2842e40316e" />

la ligne concernant le récursion indique effectivement un réseau erronée.

## 4. Proposition de solution 

Le problème peut se solutionner rapidement en remplaçant l'adresse de réseaux par celle du bon réseaux et en redémarrant le serveur.

Pour vérifier que le bug est bien corrigé, il suffit de reproduire le ping qui mettait le problème en évidence :

<img width="801" height="258" alt="image" src="https://github.com/user-attachments/assets/1c34a847-ad11-413d-9200-0060f379d195" />
