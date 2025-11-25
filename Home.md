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

Après la description du bug vient la phase d'enquête.  Vous devez récolter un maximum d'indices pour faire la lumière sur le problème rencontré.  Pour cela, à vous d'utiliser les bons outils ! 

Dans ce rapport, pour chaque outil utilisé : 

- Nommez-le
- Indiquez sur quelle machine (ou lien) vous l'utilisez, et avec quels paramètres 
- Indiquez quel serait le résultat que vous obtiendriez en situation normale (= _output attendu_)
- Donnez l'_output obtenu_ (screenshot ou output textuel selon les circonstances)
- Indiquez ce que vous déduisez de cet output (comparaison output attendu/output obtenu + analyse) 

### Liste des outils :

Dans le cadre de ce cours, vous devez autant que possible utiliser systématiquement :
- Wireshark,
- netstat,
- les logs du/des services concernés 

Selon les cas, vous pourriez aussi utiliser : 
- ping, 
- traceroute, 
- ip a, 
- dig/nslookup, 
- affichage de fichiers systèmes, 
- nmap, ... 

Note : Au stade actuel, vous **ne devez toujours pas** aller **examiner les fichiers de configuration**. Ce sont vos déductions qui vous indiqueront où regarder dans les configs.  

## 3. Identification et description du problème 

Sur base de vos indices, vous devriez à présent arriver à comprendre le problème.  

1. Décrivez et expliquez, sur base d'une synthèse des indices récoltés et des conclusions que vous en avez tiré, une hypothèse expliquant le bug observé. Il doit y avoir un lien clair entre les indices et l'hypothèse.  


Exemple fictif et non technique :  
   * Mon "bug" est la disparition du chocolat de l'armoire à friandise alors qu'il y avait une tablette complète une heure plus tôt.   
   * J'investigue et récolte un indice : mon fils a du chocolat sur le visage
   * Hypothèse : mon fils a mangé le chocolat.  
Ici, le lien entre l'indice observé et l'hypothèse est assez évident. 


2. Votre hypothèse devrait vous indiquer une erreur probable dans les configurations.  Allez à présent vérifier dans les fichiers de configuration si elle est correcte.  

## 4. Proposition de solution 
Une fois le problème identifié, il faut le corriger.  

- Expliquez les changements effectués pour rétablir l'état attendu du système. 
- Validez votre résolution :
  * donnez les commandes à utiliser pour prouver que le bug est résolu. 
  * montrer une preuve (screenshot) que c'est bien le cas
