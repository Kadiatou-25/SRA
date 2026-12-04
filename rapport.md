ECOLE SUPERIEURE POLYTECHNIQUE

RAPPORTS DE TRAVAUX PRATIQUES

SERVICES RESEAUX AVANCES

[Présenté par :]{.underline}

Ramatoulaye Diagne Sakho

Kadiatou Diallo

[TP 1: Mise en place du protocole SSH]{.underline}

# 

[Objectif :]{.underline} Comprendre comment utiliser le protocole SSH
pour sécuriser l'accès à une machine distante : installation du serveur,
connexion depuis un client, authentification par clés et tunnel SSH.

# Installation de SSH

> Dans cette première étape, nous avons procédé à l'installation et à la
> configuration du service SSH (Secure Shell) sur notre machine serveur
> Ubuntu. Ce protocole permet d'établir une connexion sécurisée entre
> deux machines à travers un réseau.

D'abord avant d'installer le serveur SSH, nous avons effectué une mise à
jour de la liste des paquets disponibles à l'aide de la commande
suivante : **sudo apt update**

![](./media/image1.PNG){width="6.5in" height="1.8708333333333333in"}

Cette commande permet de récupérer les dernières informations concernant
les paquets disponibles dans les dépôts Ubuntu.

Ensuite, nous avons installé le serveur OpenSSH avec la commande :
**sudo apt install openssh-server**.

![](./media/image2.PNG){width="6.5in" height="3.4375in"}

*Figure : Installation du paquet openssh-server*

Cette commande permet d'installer le service nécessaire pour autoriser
les connexions SSH à distance sur notre machine.

Après l'installation, nous avons activé le service SSH afin qu'il
démarre automatiquement au lancement de la machine : **sudo systemctl
enable ssh**

![](./media/image3.PNG){width="6.5in" height="0.9191918197725284in"}

Ensuite, nous avons démarré le service avec : **sudo systemctl start
ssh**.

![](./media/image4.PNG){width="6.5in" height="4.527777777777778in"}

*Figure : Activation et démarrage du service SSH (statut : active
(running))*

Pour vérifier que le serveur SSH fonctionne correctement, nous avons
exécuté : service ssh status ssh. Le résultat affiché indique que le
service est actif et en cours d'exécution (active (running)).

Enfin, nous avons vérifié que le port 22, utilisé par défaut par le
protocole SSH, est bien en écoute sur notre machine serveur.Pour cela,
nous avons utilisé la commande : **ss -tlnp \| grep :22**

![](./media/image5.PNG){width="6.5in" height="0.3923611111111111in"}

*Figure : Le processus sshd écoute sur le port 22 (IPv4 et IPv6)*

Cette commande permet d'afficher les ports TCP en écoute et de vérifier
que le service SSH utilise bien le port 22. On constate que ce dernier
est actif et le serveur SSH est prêt à recevoir des connexions à
distance.

2- **Connexion SSH depuis le client :**

On relève d'abord l'adresse IP du serveur : **ip a**

![](./media/image6.PNG){width="6.5in" height="3.6729166666666666in"}

Le serveur est sur l'adresse 192.168.56.101 et le client sous windows

Depuis l'invite de commandes Windows (CMD), nous avons exécuté la
commande suivante :ssh <kadiatou@10.0.2.4>

![](./media/image7.PNG){width="6.5in" height="3.761111111111111in"}

Cette commande nous a permi de se connecter au compte utilisateur «
kadiatou » sur le serveur Ubuntu. À la première connexion, le client
demande de valider l'empreinte (fingerprint) du serveur, puis le mot de
passe de l'utilisateur est demandé.

Après l'établissement de la connexion, nous avons exécuté la commande
:whoami.Le résultat obtenu est :kadiatou

Cela confirme que la connexion à distance a été établie avec succès et
que nous avons accédé au compte utilisateur attendu.

3- **Configuration des clés SSH**

Sur le serveur Ubuntu, nous avons exécuté la commande suivante :
ssh-keygen -t rsa

![](./media/image8.PNG){width="6.5in" height="4.405555555555556in"}

*Figure : Génération de la paire de clés sur le serveur*

Cette commande permet de générer deux clés :

-id_rsa : la clé privée, qui doit rester secrète.

-id_rsa.pub : la clé publique, qui sera partagée avec la machine
cliente.

Lors de la génération, nous avons accepté l'emplacement proposé par
défaut et laissé la phrase secrète vide afin de faciliter
l'authentification automatique dans le cadre du TP.

Vérifions la présence du fichier :

![](./media/image9.PNG){width="6.5in" height="0.6048611111111111in"}

*Figure : Présence du dossier .ssh et des clés générées*

Voir son contenu :

![](./media/image10.PNG){width="6.5in" height="0.8243055555555555in"}

*Figure : La clé privée (id_ed25519) et la clé publique
(id_ed25519.pub)*

La génération de la paire de clés RSA a été effectuée avec succès. Nous
disposons maintenant d'une clé privée et d'une clé publique qui
serviront à mettre en place l'authentification SSH sans mot de passe.

**Copions la clé publique du client sur le serveur**

Le serveur est sur l'adresse 192.168.56.101. Nous avons crée un
utilisateur client. Ce dernier sera le client et kadiatou le serveur. et
le client ssh cette fois-ci est sur une machine linux à l'adresse
10.0.2.4.

![](./media/image11.PNG){width="6.5in" height="3.595833333333333in"}

Ensuite, depuis le serveur Ubuntu, nous avons exécuté la commande : scp
id_rsa.pub client@192.168.56.101:/home/client

![](./media/image12.PNG){width="6.5in" height="0.9208333333333333in"}

Après le transfert, nous avons vérifié la présence de la clé publique
sur la machine cliente.

![](./media/image13.PNG){width="5.302823709536308in"
height="0.8542858705161854in"}

La vérification a confirmé que la clé avait bien été copiée dans le
fichier /home/client.

La clé publique RSA a été générée sur le serveur Ubuntu, puis copiée
avec succès sur le client Ubuntu. Cette configuration prépare
l'authentification SSH par clé, sans saisie du mot de passe du compte à
chaque connexion.

**Testons la connectivité sans mot de passe.**

![](./media/image14.PNG){width="6.5in" height="0.6756944444444445in"}

![](./media/image15.PNG){width="6.5in" height="3.2368055555555557in"}

# 4. Tunnel SSH en ligne de commande

Établissons un tunnel SSH entre le client Windows et le serveur Ubuntu
afin d'accéder au serveur Web Apache de manière sécurisée.

Sur le serveur Ubuntu, nous avons installé Apache avec la commande :
sudo apt install apache2

![](./media/image16.PNG){width="6.5in" height="3.7895833333333333in"}

Nous avons ensuite vérifié son fonctionnement avec : sudo systemctl
status apache2

![](./media/image17.PNG){width="6.5in" height="2.8118055555555554in"}

Le service était actif (active running).

Depuis le client Windows, nous avons exécuté la commande :

ssh -L 1024:localhost:80 -p 2222 <kadiatou@127.0.0.1>

![](./media/image18.PNG){width="6.5in" height="3.845833333333333in"}

*Figure : Création du tunnel SSH (port local 1024 vers le port 8888 du
serveur)*

Cette commande permet de rediriger le port local 1024 de Windows vers le
port 80 du serveur Apache à travers une connexion SSH.

Depuis le navigateur Windows, nous avons saisi :http://127.0.0.1:1024

![](./media/image19.PNG){width="6.5in" height="5.159722222222222in"}

*Figure : Page Apache du serveur affichée sur le client via
localhost:1024*

La page d'accueil par défaut d'Apache s'est affichée, confirmant le bon
fonctionnement du tunnel SSH.

Le tunnel SSH a été créé avec succès et a permis d'accéder au serveur
Web Apache depuis le client Windows de manière sécurisée.

# Conclusion

Ce TP a permis de mettre en place un serveur SSH, de s'y connecter
depuis un client Windows, de générer une paire de clés
d'authentification et d'utiliser des tunnels SSH pour accéder à un
service web de façon sécurisée, le trafic transitant uniquement par le
port 22.

[TP2 :Configuration et Utilisation de Remote Desktop Protocol
(RDP)]{.underline}

# 1. Objectif et contexte

Ce TP a pour objectif de configurer et d'utiliser le protocole RDP
(Remote Desktop Protocol) afin d'accéder à un ordinateur à distance de
manière sécurisée. RDP fonctionne sur le port TCP 3389 (et UDP 3389) :
le client établit la connexion, le serveur authentifie l'utilisateur,
puis la session distante est ouverte avec un chiffrement du trafic.

# 2. Partie 1 : Activer le Bureau à distance sur le serveur Windows

## 2.1 Vérification de la version de Windows

Le serveur RDP nécessite une édition Pro, Enterprise ou Education de
Windows : l'édition Famille ne supporte pas RDP en tant que serveur. La
vérification se fait dans Paramètres \> Système \> Informations système.
La machine utilisée est sous Windows 11 Pro, ce qui convient.

## 2.2 Activation du Bureau à distance

Dans Paramètres \> Système \> Bureau à distance, l'option « Bureau à
distance » est activée. Cette page affiche aussi le nom du PC (RDSakho),
qui peut servir à la connexion à la place de l'adresse IP.

![Bureau à distance activé et nom du PC
(RDSakho)](./media/image20.png "Figure 2"){width="6.25in"
height="2.03125in"}

*Figure 1 : Bureau à distance activé et nom du PC (RDSakho)*

## 2.3 Configuration des utilisateurs autorisés

Par défaut, seuls les administrateurs peuvent se connecter en RDP. Le
compte Windows d'origine ayant été refusé à l'authentification (voir la
section 4.4), un compte local dédié nommé rdpuser a été créé, puis
ajouté au groupe des utilisateurs du Bureau à distance. Les commandes
suivantes sont exécutées dans une invite de commandes lancée en tant
qu'administrateur :

> net user rdpuser \<mot_de_passe\> /add
>
> net localgroup \"Utilisateurs du Bureau à distance\" rdpuser /add

Le compte apparaît ensuite dans Paramètres \> Système \> Bureau à
distance \> Utilisateurs du Bureau à distance.

![](./media/image21.png){width="6.268055555555556in"
height="3.165277777777778in"}*Figure 2 : Utilisateur rdpuser autorisé à
se connecter en RDP*

## 2.4 Vérification du pare-feu

Dans le Pare-feu Windows Defender avec fonctions avancées de sécurité,
les règles entrantes « Bureau à distance - Mode utilisateur (TCP-In) »
et « Bureau à distance - Mode utilisateur (UDP-In) » sont activées
(colonne « Activé » à Oui), ce qui autorise le trafic RDP vers le
serveur.

![Règles de pare-feu Bureau à distance
activées](./media/image22.png "Figure 4"){width="6.25in"
height="1.125in"}

*Figure 3 : Règles de pare-feu Bureau à distance activées*

## 2.5 Adresse IP du serveur

L'adresse IP du serveur est relevée avec la commande ipconfig. La carte
VMnet8 a l'adresse 192.168.71.1 : c'est l'adresse utilisée par le client
Linux dans la Partie 3.

> ipconfig

# 3. Partie 2 : Connexion depuis un client Windows

Cette partie décrit la connexion depuis un client Windows avec l'outil «
Connexion Bureau à distance » (commande mstsc) : saisie de l'adresse IP
ou du nom de l'ordinateur serveur, puis du nom d'utilisateur et du mot
de passe d'un compte autorisé. Ce client est utilisé en pratique dans la
Partie 4 (section 5.5), où il sert à se connecter à la machine virtuelle
Ubuntu.

# 4. Partie 3 : Connexion depuis un client Linux avec Remmina

## 4.1 Installation du client Remmina

Le client RDP est installé sur la machine virtuelle Ubuntu. On met
d'abord à jour la liste des paquets, puis on installe Remmina et son
module RDP :

> sudo apt update
>
> sudo apt install remmina remmina-plugin-rdp

![Mise à jour de la liste des paquets avec apt
update](./media/image23.png "Figure 6"){width="6.25in"
height="1.4583333333333333in"}

*Figure 4 : Mise à jour de la liste des paquets avec apt update*

Lors de l'installation, apt est resté en attente d'un verrou (« Waiting
for cache lock ») détenu par le processus unattended-upgr, c'est-à-dire
les mises à jour automatiques d'Ubuntu. L'installation a repris une fois
ce processus terminé ou arrêté (voir la section 4.4).

![Installation de Remmina en attente du verrou
dpkg](./media/image24.png "Figure 7"){width="6.25in"
height="1.6458333333333333in"}

*Figure 5 : Installation de Remmina en attente du verrou dpkg*

## 4.2 Lancement de Remmina et configuration de la connexion

Remmina est lancé depuis le terminal avec la commande remmina. La
fenêtre du visionneur de bureaux distants s'ouvre avec la liste des
connexions (vide au départ), puis on crée une nouvelle connexion.

![Visionneur de bureaux distants Remmina (aucune connexion
enregistrée)](./media/image25.png "Figure 8"){width="5.854166666666667in"
height="3.9583333333333335in"}

*Figure 6 : Visionneur de bureaux distants Remmina (aucune connexion
enregistrée)*

![Fenêtre « Profil de connexion à distance » avant
configuration](./media/image26.png "Figure 9"){width="6.25in"
height="3.0104166666666665in"}

*Figure 7 : Fenêtre « Profil de connexion à distance » avant
configuration*

La connexion est configurée avec le protocole RDP, l'adresse IP du
serveur Windows, le compte rdpuser et le nom de la machine Windows
(rdsakho) dans le champ Domaine :

- **Protocole :** RDP - Remote Desktop Protocol

- **Serveur :** 192.168.71.1

- **Nom d'utilisateur :** rdpuser

- **Domaine :** rdsakho

![Profil de connexion Remmina
configuré](./media/image27.png "Figure 10"){width="5.433333333333334in"
height="3.9018547681539806in"}

*Figure 8 : Profil de connexion Remmina configuré*

## 4.3 Test de la connexion

Après un clic sur « Enregistrer et se connecter », Remmina atteint
l'écran de connexion Windows du compte rdpuser. Windows indique qu'un
autre utilisateur est actuellement connecté, car la session locale de la
machine est ouverte : Windows 11 Pro n'autorise qu'une seule session
interactive à la fois. En répondant « Oui », la session locale est
verrouillée et la session distante s'ouvre.

![Connexion à Windows : avertissement d\'une session déjà
ouverte](./media/image28.png "Figure 11"){width="6.25in"
height="3.46875in"}

*Figure 9 : Connexion à Windows : avertissement d'une session déjà
ouverte*

# 5. Partie 4 : Accès RDP à une machine virtuelle

## 5.1 Adaptation du TP à VMware

Le TP utilise l'option « Écran distant » de VirtualBox pour exposer une
machine virtuelle en RDP. Les machines virtuelles de ce TP tournent sous
VMware, qui ne propose pas cette option. L'objectif reste le même
(accéder à une machine virtuelle en RDP depuis Windows). On installe
donc xrdp, un serveur RDP libre, directement dans la machine virtuelle
Ubuntu.

## 5.2 Adresse IP de la machine virtuelle

La commande ip a donne l'adresse de l'interface ens33 :
192.168.71.128/24. Cette adresse est utilisée pour la connexion depuis
Windows.

> ip a

## 5.3 Installation de xrdp

> sudo apt update
>
> sudo apt install xrdp -y

![Installation du paquet
xrdp](./media/image29.png "Figure 15"){width="6.25in"
height="3.5520833333333335in"}

*Figure 10 : Installation du paquet xrdp*

## 5.4 Démarrage du service et pare-feu

Le service est activé au démarrage et lancé immédiatement. Son état est
ensuite vérifié : il est « active (running) » et écoute sur le port 3389
de toutes les interfaces (0.0.0.0).

> sudo systemctl enable \--now xrdp
>
> sudo systemctl status xrdp

![Service xrdp actif et en écoute sur le port
3389](./media/image30.png "Figure 16"){width="6.25in"
height="2.90625in"}

*Figure 11 : Service xrdp actif et en écoute sur le port 3389*

Le pare-feu ufw étant actif, le port 3389 est autorisé. Le système
confirme la mise à jour des règles IPv4 et IPv6.

> sudo ufw allow 3389/tcp

## 5.5 Connexion depuis le client Windows

Avant la connexion, la session graphique de l'utilisateur sur la machine
virtuelle est fermée, car xrdp ne peut pas ouvrir une session pour un
utilisateur déjà connecté à l'écran. Sous Windows, l'outil Connexion
Bureau à distance est lancé avec Win + R puis mstsc. On saisit l'adresse
de la machine virtuelle dans le champ Ordinateur :

![Connexion Bureau à distance vers
192.168.71.128](./media/image31.png "Figure 18"){width="5.416666666666667in"
height="2.9791666666666665in"}

*Figure 12 : Connexion Bureau à distance vers 192.168.71.128*

L'écran de connexion xrdp s'affiche. La session Xorg est conservée et
l'on saisit le nom d'utilisateur Ubuntu et son mot de passe.

![Écran de connexion xrdp (« Login to rdsakho
»)](./media/image32.png "Figure 19"){width="5.275in"
height="4.027259405074366in"}

*Figure 13 : Écran de connexion xrdp (« Login to rdsakho »)*

Le bureau Ubuntu s'ouvre ensuite dans la fenêtre Bureau à distance de
Windows. Une fenêtre d'authentification peut apparaître à l'ouverture de
la session (création d'un périphérique avec gestion de couleurs) : elle
est propre à Ubuntu sous xrdp et peut être fermée avec « Annuler » sans
conséquence sur la session.

![Session Ubuntu ouverte à distance via
xrdp](./media/image33.png "Figure 20"){width="5.015910979877515in"
height="4.041666666666667in"}

*Figure 14 : Session Ubuntu ouverte à distance via xrdp*

![](./media/image34.png){width="6.268055555555556in"
height="3.80625in"}*Figure 15 : Preuve de la connexion distante :
terminal Ubuntu dans la fenêtre RDP*

# 7. Conclusion

Ce TP a permis de configurer un serveur RDP sous Windows 11 Pro, de s'y
connecter depuis un client Linux avec Remmina, puis d'accéder en RDP à
une machine virtuelle Ubuntu depuis Windows grâce à xrdp, en
remplacement de l'option « Écran distant » de VirtualBox. Les
difficultés rencontrées (verrou apt, authentification refusée, droits
administrateur, session déjà ouverte) ont toutes été résolues, et elles
montrent l'importance de bien choisir le compte utilisé, de configurer
le pare-feu et de sécuriser l'accès distant.

[TP 3:Configuration et utilisation de VNC]{.underline}

# 1. Objectif

Configurer un serveur VNC sur une machine Linux afin de permettre une
prise de contrôle à distance, puis sécuriser cette connexion à l\'aide
d\'un tunnel SSH.

# 2. Environnement de travail

**- Serveur VNC** : machine virtuelle Ubuntu 22.04.5 LTS sous VMware
(nom d\'hôte rdsakho, utilisateur adama), adresse IP **192.168.71.128**
(carte ens33, réseau VMnet8).

**-Client** : PC Windows (adresse 192.168.71.1 sur l\'interface VMware
VMnet8) avec **RealVNC Connect / Viewer** et PowerShell.

**-Logiciels** : TigerVNC 1.12.0 (serveur), XFCE (bureau), OpenSSH
(tunnel).

**-Remarque sur le port** : l\'affichage :1 étant déjà occupé par la
session graphique GNOME de la VM, le serveur VNC a été lancé sur
l\'affichage **\`:2\`**, soit le port **5902** à la place de 5901
indiqué dans le sujet. Cette valeur est utilisée dans tout le rapport.

# 3. Partie 1 : Installation et configuration du serveur VNC

## 3.1 Mise à jour de la machine

> sudo apt update && sudo apt upgrade -y

Le système est mis à jour sans erreur.

![fin de la mise à jour du
système.](./media/image35.png "Figure 1"){width="6.145833333333333in"
height="0.9791666666666666in"}

*Figure 1 : fin de la mise à jour du système.*

## 3.2 Installation du serveur VNC (TigerVNC)

> sudo apt install tigervnc-standalone-server -y

TigerVNC (tigervnc-standalone-server 1.12.0) est installé, ainsi que ses
composants communs (vncserver, vncpasswd, Xvnc).

![installation de TigerVNC
terminée.](./media/image36.png "Figure 2"){width="6.145833333333333in"
height="1.4791666666666667in"}

*Figure 2 : installation de TigerVNC terminée.*

## 3.3 Environnement de bureau

L\'environnement XFCE était déjà présent sur la machine (paquet
xfce4-session vérifié avec dpkg -l \| grep xfce4-session).
L\'installation de xfce4 et xfce4-goodies n\'a donc pas été nécessaire.

## 3.4 Initialisation du serveur VNC

> vncserver :2

La commande demande de définir un mot de passe VNC. Le serveur annonce :
« New Xtigervnc server \'rdsakho.localdomain:2 (adama)\' on port 5902
for display :2 ».

![première initialisation du serveur VNC sur l'affichage :2 (port
5902).](./media/image37.png "Figure 3"){width="6.145833333333333in"
height="0.6041666666666666in"}

*Figure 3 : première initialisation du serveur VNC sur l'affichage :2
(port 5902).*

## 3.5 Arrêt du serveur pour la configuration avancée

> vncserver -kill :2

Résultat : « Killing Xtigervnc process ID \... success! ».

![arrêt du serveur
VNC.](./media/image38.png "Figure 4"){width="6.145833333333333in"
height="0.4270833333333333in"}

*Figure 4 : arrêt du serveur VNC.*

## 3.6 Personnalisation du fichier \~/.vnc/xstartup

> nano \~/.vnc/xstartup

Contenu final du fichier :

> #!/bin/bash
>
> unset SESSION_MANAGER
>
> unset DBUS_SESSION_BUS_ADDRESS
>
> unset WAYLAND_DISPLAY
>
> export XDG_SESSION_TYPE=x11
>
> export GDK_BACKEND=x11
>
> export XDG_CURRENT_DESKTOP=XFCE
>
> xrdb \$HOME/.Xresources
>
> exec dbus-launch \--exit-with-session startxfce4

Ce script diffère de celui du sujet (xrdb + startxfce4 &), pour les
raisons détaillées en section 6.

![contenu du fichier xstartup dans
nano.](./media/image39.png "Figure 5"){width="6.145833333333333in"
height="3.5729166666666665in"}

*Figure 5 : contenu du fichier xstartup dans nano.*

Le script est ensuite rendu exécutable :

> chmod +x \~/.vnc/xstartup
>
> ls -l \~/.vnc/xstartup

Les droits -rwxrwxr-x confirment que le fichier est exécutable.

![commandes nano, chmod +x et ls
-l.](./media/image40.png "Figure 6"){width="6.145833333333333in"
height="0.6145833333333334in"}

*Figure 6 : commandes nano, chmod +x et ls -l.*

## 3.7 Relance du serveur VNC

> vncserver :2

Le serveur démarre et reste actif, avec la session XFCE (processus
Xtigervnc :2, xfce4-session, xfce4-panel).

# 4. Partie 2 : Connexion depuis une machine cliente

## 4.1 Client VNC et test réseau

Le client utilisé est RealVNC (Connect/Viewer) sur Windows. Le serveur
étant d\'abord lancé avec vncserver -localhost no :2 pour accepter les
connexions du réseau, un test depuis PowerShell confirme que le port est
joignable :

> Test-NetConnection 192.168.71.128 -Port 5902

Résultat : TcpTestSucceeded : True.

![test de connectivité réussi depuis
Windows.](./media/image41.png "Figure 8"){width="6.145833333333333in"
height="2.7708333333333335in"}

*Figure 8 : test de connectivité réussi depuis Windows.*

## 4.2 Connexion au serveur VNC

Dans RealVNC, l\'adresse 192.168.71.128:2 est saisie (adresse IP du
serveur suivie du numéro d\'affichage), puis le mot de passe VNC défini
à la partie 1.

![saisie de l'adresse 192.168.71.128:2 dans
RealVNC.](./media/image42.png "Figure 9"){width="6.145833333333333in"
height="3.4583333333333335in"}

*Figure 9 : saisie de l'adresse 192.168.71.128:2 dans RealVNC.*

Un écran de verrouillage de XFCE (xfce4-screensaver) s\'est affiché à la
première connexion : il a été déverrouillé avec le mot de passe de
l\'utilisateur adama.

![session ouverte avec l'écran de verrouillage
XFCE.](./media/image43.png "Figure 10"){width="6.145833333333333in"
height="4.09375in"}

*Figure 10 : session ouverte avec l'écran de verrouillage XFCE.*

## 4.3 Test de la connexion

Le bureau XFCE du serveur s\'affiche dans la fenêtre RealVNC (titre :
192.168.71.128:2 (rdsakho.localdomain:2 (adama))). Les interactions
testées :

- ouverture d\'un terminal et exécution de la commande ls (affichage du
  répertoire personnel) ;

- ouverture du gestionnaire de fichiers et navigation dans
  l\'arborescence du système.

![bureau XFCE avec un terminal ouvert
(ls).](./media/image44.png "Figure 11"){width="6.145833333333333in"
height="4.09375in"}

*Figure 11 : bureau XFCE avec un terminal ouvert (ls).*

![gestionnaire de fichiers ouvert dans la session
distante.](./media/image45.png "Figure 12"){width="6.145833333333333in"
height="4.166666666666667in"}

*Figure 12 : gestionnaire de fichiers ouvert dans la session distante.*

La prise de contrôle à distance fonctionne correctement. Cette connexion
directe n\'est cependant pas chiffrée, d\'où la partie suivante.

# 5. Partie 3 : Sécurisation de la connexion VNC avec un tunnel SSH

## 5.1 Préparation

Le service SSH est actif sur le serveur :

> systemctl status ssh

Résultat : active (running), le serveur écoute sur le port 22.

![état du service
SSH.](./media/image46.png "Figure 13"){width="6.145833333333333in"
height="2.9375in"}

*Figure 13 : état du service SSH.*

Le serveur VNC est ensuite relancé en n\'acceptant que les connexions
locales :

> vncserver -kill :2
>
> vncserver -localhost yes :2

![relance du serveur VNC en mode
local.](./media/image47.png "Figure 14"){width="6.145833333333333in"
height="1.1875in"}

*Figure 14 : relance du serveur VNC en mode local.*

Pour prouver que l\'accès direct est maintenant bloqué, le même test
réseau est refait depuis Windows :

> Test-NetConnection 192.168.71.128 -Port 5902

Résultat : TcpTestSucceeded : False (le ping fonctionne, mais le port
5902 n\'est plus joignable depuis l\'extérieur).

![accès direct au port 5902
refusé.](./media/image48.png "Figure 15"){width="6.145833333333333in"
height="3.1354166666666665in"}

*Figure 15 : accès direct au port 5902 refusé.*

## 5.2 Configuration du tunnel SSH

Sur la machine cliente (PowerShell) :

> ssh -L 5902:localhost:5902 adama@192.168.71.128

La connexion SSH est établie (invite adama@rdsakho:\~\$). Cette commande
crée un tunnel entre le port 5902 du client et le port 5902 du serveur :
tout le trafic VNC passe dans la connexion SSH chiffrée. La fenêtre doit
rester ouverte pendant toute la session.

![création du tunnel
SSH.](./media/image49.png "Figure 16"){width="6.145833333333333in"
height="3.1458333333333335in"}

*Figure 16 : création du tunnel SSH.*

## 5.3 Connexion VNC via le tunnel

Dans RealVNC, la connexion se fait sur localhost:5902 au lieu de
l\'adresse IP du serveur. RealVNC affiche un avertissement « La
connexion à cet appareil ne sera pas chiffrée » : il concerne le
protocole VNC lui-même, qui n\'est pas chiffré, alors que le tunnel SSH
chiffre bien le transport. On clique sur « Continuer », puis on saisit
le mot de passe VNC.

![connexion sur localhost:5902 et avertissement de
RealVNC.](./media/image50.png "Figure 17"){width="6.145833333333333in"
height="3.4479166666666665in"}

*Figure 17 : connexion sur localhost:5902 et avertissement de RealVNC.*

Le bureau s\'affiche : la fenêtre porte le titre localhost:5902
(rdsakho.localdomain:2 (adama)).

## 5.4 Vérification du chiffrement

Dans un terminal de la session distante, les journaux
d\'authentification sont consultés :

> sudo tail -n 20 /var/log/auth.log

On y trouve notamment la ligne suivante :

> sshd\[5818\]: Accepted password for adama from 192.168.71.1 port 60815
> ssh2

ainsi que l\'ouverture de la session (session opened for user adama).
Cela prouve que la connexion provient bien du poste Windows
(192.168.71.1) et qu\'elle est passée par SSH.

![session VNC via localhost:5902 avec les journaux auth.log (ligne «
Accepted password »
visible).](./media/image51.png "Figure 18"){width="6.145833333333333in"
height="3.75in"}

*Figure 18 : session VNC via localhost:5902 avec les journaux auth.log
(ligne « Accepted password » visible).*

# 6. Conclusion

Ce TP a permis d\'installer et de configurer un serveur VNC (TigerVNC
avec XFCE) sur une machine Ubuntu, de s\'y connecter depuis un poste
Windows avec RealVNC, puis de sécuriser l\'accès par un tunnel SSH. La
comparaison entre la connexion directe (port 5902 accessible depuis le
réseau) et la connexion par tunnel (port accessible uniquement en local,
trafic chiffré par SSH, vérifié dans auth.log) montre l\'intérêt de ne
jamais exposer VNC directement : le protocole VNC seul ne chiffre pas
les échanges.

Les difficultés rencontrées, essentiellement liées à la présence d\'une
session graphique GNOME déjà ouverte sur la VM, ont été résolues en
adaptant le fichier xstartup et le numéro d\'affichage par rapport au
sujet.

**[TP3 : Mise en place d'un Accés noVNC pour le contrôle à Distance via
un Navigateur Web]{.underline}**

**[Objectif :]{.underline}** Configurer un accès à un serveur VNC via
noVNC pour permettre une prise de contrôle à distance sécurisée et
accessible depuis un navigateur.

[Etape1 :]{.underline} Installation du Serveur VNC et de noVNC

1-

Dans un premier temps, le système a été mis à jour afin de s\'assurer de
la disponibilité des derniers paquets.

![](./media/image52.PNG){width="6.5in" height="1.6423611111111112in"}

2-

Ensuite, l\'installation du serveur VNC (TigerVNC) et de
l\'environnement de bureau léger XFCE a été effectuée

![](./media/image53.PNG){width="6.5in" height="2.2576388888888888in"}

**3- Installation de noVNC**

D'abord nous avons installé git à l aide de la commande : sudo apt
install git -y

![](./media/image54.PNG){width="6.5in" height="1.9104166666666667in"}

Ensuite nous avons clonez le dépôt noVNC depuis GitHub dans notre
répertoire /opt/

![](./media/image55.PNG){width="6.5in" height="1.636111111111111in"}

Puis nous nous sommes rendus dans le repertoire noVnc pour lister son
contenu.

![](./media/image56.PNG){width="6.5in" height="1.145138888888889in"}

**4- Installation de Websockify**

![](./media/image57.PNG){width="6.5in" height="3.359027777777778in"}

**Etape2 : Configuration du serveur VNC**

1.  **Initialisons une session VNC sur le serveur**

![](./media/image58.PNG){width="6.5in" height="0.9583333333333334in"}

2.  **Modifions le fichier xstartup pour définir l'environnement de
    bureau**

![](./media/image59.PNG){width="5.37575021872266in"
height="0.8855402449693788in"}

Ensuite rendons le fichier exécutable à l'aide de la commande : chmod +x
\~/.vnc/xstartup

![](./media/image60.PNG){width="6.5in" height="0.5325590551181102in"}

3.  **Redémarrons la session VNC**

![](./media/image61.PNG){width="6.5in" height="0.4152777777777778in"}

![](./media/image58.PNG){width="6.5in" height="0.9583333333333334in"}

**Etape3 : Lancer noVNC et configurer le service web**

1-

Le serveur VNC ayant été lancé avec succès sur le display :2 lors de
l\'étape précédente (correspondant au port réseau 5902), nous nous
sommes positionnés dans le répertoire d\'installation de noVNC , puis
nous avons lancés websockify pour le tunneling

Le script fourni par noVNC (novnc_proxy) ayant rencontré une erreur
d\'exécution (fichier introuvable ou permissions), nous avons opté pour
l\'appel direct au paquet Websockify installé précédemment.

La commande suivante a été exécutée pour lier le serveur web au serveur
VNC :websockify \--web /opt/noVNC 6080 localhost:5902

Le terminal a affiché le message de confirmation :

WebSocket server settings:

\- Listen on :6080

\- Web server. Web root: /opt/noVNC

\- proxying from :6080 to localhost:5902

![](./media/image62.PNG){width="6.5in" height="1.2861111111111112in"}

2-

nous avons accédé à l\'interface noVNC à l\'adresse suivante:
http://localhost:6080/vnc.html

![](./media/image63.PNG){width="6.5in" height="3.076388888888889in"}

![](./media/image64.PNG){width="6.5in" height="2.325in"}

**Étape 5 : Sécuriser la Connexion avec un Tunnel SSH (Optionnel)**

1-![](./media/image65.PNG){width="6.5in" height="3.390277777777778in"}

2-

Accédons à noVNC via un navigateur en utilisant l'adresse suivante :
[http://localhost:6080/vnc.html![](./media/image63.PNG){width="6.5in"
height="3.076388888888889in"}](http://localhost:6080/vnc.html)

**Étape 6 : Tests et Vérification**

1.  Connectez-vous au serveur noVNC à partir d\'un navigateur et testez
    les fonctionnalités.

![](./media/image66.PNG){width="6.5in" height="2.9972222222222222in"}

2-

Nous avons Redémarrer la machine pour vérifier si les services VNC et
noVNC démarrent automatiquement.

3-

-Quelle est l'utilité de Websockify dans l'architecture de noVNC ?

Websockify est un proxy qui fait le pont entre le protocole WebSocket
(utilisé par les navigateurs web) et le protocole TCP brut (utilisé par
le serveur VNC). Un navigateur web ne peut pas communiquer directement
avec un serveur VNC classique car les ports VNC ne parlent pas le
langage du web. Websockify reçoit les données du navigateur (via le port
6080), les décode, et les transmet au serveur VNC (sur le port
5901/5902). Il fait l\'inverse dans l\'autre sens.

-Quelles sont les différences entre noVNC et les autres clients VNC
standards ?

La différence principale réside dans le fait que noVNC est un client qui
s\'exécute dans un navigateur web. Les clients standards (comme RealVNC,
TigerVNC Viewer ou Remmina) sont des applications logicielles natives
qui doivent être installées sur la machine cliente. noVNC est écrit en
JavaScript/HTML5, ce qui signifie qu\'il fonctionne sur n\'importe quel
appareil disposant d\'un navigateur moderne (PC, tablette, smartphone),
sans aucune installation logicielle préalable.

-Quels sont les avantages et inconvénients de l'utilisation de noVNC par
rapport à une application VNC native ?

-Avantages :

\- Aucune installation : Il suffit d\'avoir un navigateur web.

\- Multiplateforme : Fonctionne sur Windows, Linux, macOS, Android, iOS,
etc.

\- Accès facile : Pratique pour accéder à une machine distante depuis un
ordinateur qui n\'a pas les droits d\'administrateur (impossible
d\'installer un logiciel).

\- Inconvénients :

-Performances : Le rendu via navigateur est généralement moins fluide et
réactif qu\'une application native, particulièrement pour les vidéos ou
les animations.

-Fonctionnalités limitées : Les clients natifs offrent plus d\'options
avancées (transfert de fichiers simplifié, gestion fine de plusieurs
écrans, raccourcis clavier spécifiques).

-Dépendance au web : Nécessite un serveur web (Websockify) actif, ce qui
ajoute une couche de complexité à configurer.

**CONCLUSION :**

Nous avons mis en place une solution noVNC fonctionnelle permettant
l\'accès à distance à un bureau via un simple navigateur, sans
installation côté client. Le projet a couvert la configuration du
serveur VNC, la mise en place du proxy websockify et les tests de
connexion.

Cette solution est légère, pratique et adaptée à un usage
d\'administration ou de support à distance. Pour un déploiement en
production, il conviendra de renforcer la sécurité (WSS,
authentification, filtrage IP) et de documenter la gestion des services.
