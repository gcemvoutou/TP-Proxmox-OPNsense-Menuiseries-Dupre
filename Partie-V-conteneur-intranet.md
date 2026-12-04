# V. Le conteneur ct-intranet

[← IV. Le serveur Debian srv-deb01](Partie-IV-serveur-debian.md) · [Sommaire](README.md) · [VI. Politique de sécurité sur OPNsense →](Partie-VI-politique-securite.md)

**Dans cette partie :**

- [1) Téléchargement du modèle](#1-téléchargement-du-modèle)
- [2) Création du conteneur 200](#2-création-du-conteneur-200)
- [3) Mise à jour et installation de nginx](#3-mise-à-jour-et-installation-de-nginx)
- [4) Remplacement de la page d'accueil](#4-remplacement-de-la-page-daccueil)

Un conteneur LXC partage le noyau de l'hôte Proxmox, contrairement à une VM qui a son propre noyau et un matériel virtuel complet. Il est donc beaucoup plus léger (démarrage en quelques secondes, peu de RAM et de disque), ce qui suffit pour un site intranet simple. En contrepartie, il ne peut faire tourner que Linux.

---

## 1) Téléchargement du modèle

Un conteneur ne s'installe pas à partir d'une ISO, mais à partir d'un **modèle** (*template*) : une archive du système de fichiers Debian déjà installé et prêt à l'emploi. Proxmox propose une liste de modèles officiels à télécharger.

Dans **local (pve100) > Modèles de conteneurs > Modèles**, on sélectionne **debian-13-standard** et on clique sur **Télécharger**. La tâche indique que le fichier est déjà présent (« got correct file already, no need to download »).

<p align="center"><img src="captures/062-telechargement-modele.png" alt="telechargement-modele" width="750"></p>

Le modèle `debian-13-standard_13.6-1_amd64.tar.zst` est dans le stockage local. La version `amd64` correspond à l'architecture du serveur (x86 64 bits) ; la version `arm64` est réservée aux processeurs ARM.

<p align="center"><img src="captures/063-modele-present.png" alt="modele-present" width="413"></p>

**Conclusion :** le modèle Debian 13 est disponible pour créer le conteneur.

---

## 2) Création du conteneur 200

Le conteneur est **non privilégié** : l'utilisateur root du conteneur est associé à un utilisateur sans droits sur l'hôte. Si le conteneur est compromis, l'attaquant n'obtient donc pas les droits root sur Proxmox. Comme les VM, le conteneur est relié à `vmbr1` avec une adresse fixe, et utilise l'OPNsense comme passerelle et DNS. Le démarrage automatique le relance avec l'hôte après une coupure.

On clique sur **Créer un CT** et on remplit les onglets :

- Général : CT ID `200`, nom d'hôte `ct-intranet`, **Conteneur non privilégié** coché, mot de passe root ;
- Modèle : `debian-13-standard_13.6-1_amd64.tar.zst` ;
- Disques : `local-lvm`, 4 Go ;
- Processeur : 1 cœur ; Mémoire : 512 Mo (swap par défaut) ;
- Réseau : `eth0` sur `vmbr1`, **Pare-feu** décoché, IPv4 statique `10.10.10.30/24`, passerelle `10.10.10.1` ;
- DNS : serveur `10.10.10.1`.

<p align="center"><img src="captures/064-config-ct-200.png" alt="config-ct-200" width="750"></p>

<p align="center"><img src="captures/065-creation-ct-200.png" alt="creation-ct-200" width="624"></p>

Dans **200 > Options > Démarrer à l'amorçage**, on coche la case, puis on démarre le conteneur.

<p align="center"><img src="captures/066-demarrer-amorcage.png" alt="demarrer-amorcage" width="390"></p>

**Conclusion :** le conteneur ct-intranet est créé, non privilégié, avec l'adresse `10.10.10.30/24` et le démarrage automatique activé.

---

## 3) Mise à jour et installation de nginx

Le modèle Debian a été préparé à une date donnée : ses paquets peuvent contenir des failles corrigées depuis. La mise à jour applique ces correctifs avant la mise en service. nginx est le serveur web de l'intranet : il est léger et adapté à un conteneur. Cette étape vérifie aussi que le conteneur accède à Internet via l'OPNsense.

On ouvre la **Console** du conteneur 200 et on se connecte en root.

<p align="center"><img src="captures/067-console-ct-intranet.png" alt="console-ct-intranet" width="713"></p>

```bash
apt update && apt upgrade -y
apt install -y nginx
systemctl status nginx --no-pager
```

<p align="center"><img src="captures/068-installation-nginx.png" alt="installation-nginx" width="425"></p>

Le service nginx est **active (running)** et **enabled** : il redémarre avec le conteneur.

<p align="center"><img src="captures/069-statut-nginx.png" alt="statut-nginx" width="750"></p>

**Conclusion :** le système est à jour, et nginx est installé et démarré.

---

## 4) Remplacement de la page d'accueil

Comme pour srv-deb01, on remplace la page par défaut par une page personnalisée. nginx publie aussi le dossier `/var/www/html/` et affiche en priorité le fichier `index.html` quand il existe.

```bash
echo '<meta charset="utf-8"><h1>Menuiseries Dupré - Intranet - ct-intranet</h1>' > /var/www/html/index.html
curl http://localhost
```

<p align="center"><img src="captures/070-curl-localhost.png" alt="curl-localhost" width="750"></p>

Depuis le navigateur de srv-win01, `http://10.10.10.20` affiche « Menuiseries Dupré - Application devis - srv-deb01 ».

<p align="center"><img src="captures/071-page-srv-deb01.png" alt="page-srv-deb01" width="750"></p>

`http://10.10.10.30` affiche « Menuiseries Dupré - Intranet - ct-intranet ».

<p align="center"><img src="captures/072-page-ct-intranet.png" alt="page-ct-intranet" width="750"></p>

**Conclusion :** nginx sert la page de l'intranet, et les trois serveurs communiquent entre eux sur le réseau `10.10.10.0/24`.

---

[← IV. Le serveur Debian srv-deb01](Partie-IV-serveur-debian.md) · [Sommaire](README.md) · [VI. Politique de sécurité sur OPNsense →](Partie-VI-politique-securite.md)
