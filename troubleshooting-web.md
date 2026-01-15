# Troubleshooting web 1

- Auteur(s) :  Baptiste Grolaux
- Date : 14/01/2026
- Usage des IAGs : oui (correction orthographe)

## 1. Bug Report

- L’entreprise WoodyToys se plaint de problèmes liés à son site web, où le site blog.woodytoys.lab affiche le site principal au lieu du blog.
- Le bug est reproductible en utilisant la simulation GNS3 fournie.
    - Démarrer les deux postes clients ainsi que les serveurs. 
    - Sur le serveur DHCP : lancer la commande dhcpd -d dans le répertoire /etc/dhcp/.
    - Sur le résolveur DNS : lancer la commande named -g dans le répertoire /etc/bind/.
    - Sur le serveur SOA : lancer la commande named -g dans le répertoire /etc/bind/.

Voici le schéma représentant l’infrastructure analysée, avec son adressage IP : 
<img width="865" height="728" alt="Screenshot 2025-11-25 172250" src="https://github.com/user-attachments/assets/c1c036a3-1514-43df-971a-7a956788c30c" />

-Pour mettre en évidence le bug, ouvrir une console sur le poste Direction et taper les commandes suivantes :
    - links http://www.woodytoys.lab/index.html
    - links http://blog.woodytoys.lab/index.html
On constate que les deux commandes renvoient vers la même page.

## 2. Collecte des symptômes

Je réalise une capture Wireshark entre le switch et le serveur web.
Les deux premiers paquets correspondent à http://blog.woodytoys.lab/index.html et les deux suivants à http://www.woodytoys.lab/index.html.

<img width="872" height="88" alt="image" src="https://github.com/user-attachments/assets/349fab6a-c2b8-477e-a184-999d692a2e95" />

Le champ Host est correct pour les deux requêtes.

<img width="304" height="59" alt="image" src="https://github.com/user-attachments/assets/32f47528-caf1-415e-8855-eae8bad2f679" />
<img width="304" height="54" alt="image" src="https://github.com/user-attachments/assets/e52bd022-f244-428a-b300-8e42125cc014" />

Les logs sur le serveur web montrent que, dans les deux cas, Apache renvoie la même page.

<img width="1450" height="96" alt="image" src="https://github.com/user-attachments/assets/884f5400-9b30-4800-a5b1-96c4d85f316a" />

Sur le serveur web, je lance ensuite la commande suivante : netstat -ntlp

<img width="974" height="114" alt="image" src="https://github.com/user-attachments/assets/53b29c07-be2d-4508-a764-30b3a27cc66e" />

Puis, j’exécute la commande suivante afin de vérifier les paramètres des VirtualHosts : apache2ctl -S

<img width="972" height="330" alt="image" src="https://github.com/user-attachments/assets/25076808-3737-429c-b25f-53a091455e6e" />


## 3. Identification et description du problème 

En résumé, les postes clients obtiennent la même page web alors qu’ils accèdent à deux sites différents. Les sites www et blog existent bien tous les deux, et aucune erreur n’est affichée lors de l’accès au site blog. Le serveur Apache écoute correctement sur le port 80 ; cependant, seul le site www y est effectivement disponible.

Mon hypothèse est que le site blog.woodytoys.lab, étant configuré sur le port 8000, n’est jamais pris en charge par le protocole HTTP standard, qui utilise le port 80. Cela expliquerait l’absence totale de logs pour le site blog, aussi bien dans les fichiers access.log que error.log.

Afin de confirmer cette hypothèse, examinons la configuration du site blog.woodytoys.lab dans le répertoire /etc/apache2/sites-enabled.

<img width="847" height="428" alt="image" src="https://github.com/user-attachments/assets/458593a8-ad34-4706-b806-581d560586f4" />

## 4. Proposition de solution 

Modifier le VirtualHost de :8000 à :80 devrait corriger ce bug.

Il suffit ensuite de recharger Apache avec la commande apache2ctl restart, puis d’exécuter la commande links sur une des machines clientes : la page blog s’affiche alors correctement.

<img width="634" height="42" alt="image" src="https://github.com/user-attachments/assets/7cc5d400-3bc2-4ee5-b983-2c7ad6e1ec6e" />
<img width="817" height="182" alt="image" src="https://github.com/user-attachments/assets/0ca65bf0-c919-4211-a040-5c264b776822" />

