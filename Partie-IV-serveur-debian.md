# IV. Le serveur Debian srv-deb01

[← III. Le serveur Windows srv-win01](Partie-III-serveur-windows.md) · [Sommaire](README.md) · [V. Le conteneur ct-intranet →](Partie-V-conteneur-intranet.md)

**Dans cette partie :**

- [1) Création de la VM 110](#1-création-de-la-vm-110)
- [2) Installation de Debian](#2-installation-de-debian)
- [3) Installation de l'agent invité et d'Apache2](#3-installation-de-lagent-invité-et-dapache2)
- [4) Remplacement de la page d'accueil](#4-remplacement-de-la-page-daccueil)

srv-deb01 est une machine virtuelle KVM : elle a son propre noyau et un matériel virtuel complet. Elle héberge l'application métier de gestion des devis, servie par Apache2.

---

## 1) Création de la VM 110

Le contrôleur VirtIO SCSI et la carte VirtIO offrent de meilleures performances. Debian intègre nativement les pilotes VirtIO : aucune ISO de pilotes n'est nécessaire, contrairement à Windows. L'ISO DVD de Debian est utilisée à la demande de l'enseignant : elle contient la plupart des paquets, ce qui limite la dépendance à Internet pendant l'installation.

On clique sur **Créer une VM** et on remplit les onglets : ID `110`, nom `srv-deb01`, ISO `debian-13.7.0-amd64-DVD-1.iso`, type **Linux**, **Qemu Agent** coché, contrôleur **VirtIO SCSI single**, disque SCSI de 10 Go sur `local-lvm`, 1 cœur, 1024 Mo de mémoire, carte **VirtIO** sur `vmbr1` avec **Pare-feu** décoché, et **Démarrer après création** décoché.

<p align="center"><img src="captures/054-config-vm-110.png" alt="config-vm-110" width="750"></p>

**Conclusion :** la VM 110 est créée.

---

## 2) Installation de Debian

Le réseau des serveurs n'a pas de serveur DHCP : la configuration automatique du réseau échoue, et on saisit l'adresse à la main selon le plan d'adressage. On installe Debian sans interface graphique, car un serveur n'en a pas besoin : cela économise des ressources et réduit la surface d'attaque (moins de logiciels, donc moins de failles possibles). Le serveur SSH permet de l'administrer à distance.

On démarre la VM 110, on ouvre la **Console** et on choisit **Install**. L'installateur s'est affiché en mode texte (questions numérotées), à cause de l'option choisie dans le menu de démarrage de l'ISO : les questions restent les mêmes. On choisit la langue **Français**, le pays **France** et le clavier **Français**.

Quand la configuration automatique du réseau échoue, on choisit **Configurer vous-même le réseau** et on saisit l'adresse `10.10.10.20/24`, la passerelle `10.10.10.1`, le serveur de noms `10.10.10.1` et le nom de machine `srv-deb01` (domaine vide). On définit le mot de passe root et on crée l'utilisateur demandé.

On choisit le partitionnement **Assisté – utiliser un disque entier**, le disque de 10 Go, **Tout dans une seule partition**, puis on applique les changements avec **Oui**.

<p align="center"><img src="captures/055-partitionnement.png" alt="partitionnement" width="750"></p>

On ne demande pas d'autre support d'installation, on utilise un miroir réseau (**France**, `deb.debian.org`, sans mandataire HTTP) et on refuse l'étude statistique des paquets. À la **Sélection des logiciels**, seuls **serveur SSH** et **utilitaires usuels du système** sont sélectionnés, sans environnement de bureau.

<p align="center"><img src="captures/056-selection-logiciels.png" alt="selection-logiciels" width="750"></p>

GRUB est installé sur le disque principal (`/dev/sda`), puis l'installation se termine.

<p align="center"><img src="captures/057-fin-installation.png" alt="fin-installation" width="750"></p>

Après le redémarrage, on retire l'ISO dans **Matériel > Lecteur CD/DVD > N'utiliser aucun média**. La commande `ip a` confirme que l'interface `ens18` a l'adresse `10.10.10.20/24`.

<p align="center"><img src="captures/058-ip-a.png" alt="ip-a" width="750"></p>

**Conclusion :** Debian est installé en mode serveur, avec l'adresse `10.10.10.20/24`.

---

## 3) Installation de l'agent invité et d'Apache2

`qemu-guest-agent` joue le même rôle que l'agent installé sous Windows : il permet à Proxmox d'afficher l'adresse IP de la VM, de l'arrêter proprement et de figer le disque pendant une sauvegarde. Apache2 est le serveur web qui affiche la page de l'application métier. `apt update` met d'abord à jour la liste des paquets du miroir Debian : la commande prouve aussi que srv-deb01 accède à Internet via l'OPNsense.

On se connecte avec l'utilisateur créé, puis on passe en root avec `su -`. L'installation depuis le DVD a ajouté le DVD comme source de paquets : l'ISO ayant été retirée, `apt update` renvoie une erreur. On désactive donc cette source en commentant la ligne `cdrom`. On lance ensuite :

```bash
sed -i '/cdrom/s/^/#/' /etc/apt/sources.list
apt update
apt install -y qemu-guest-agent apache2
systemctl start qemu-guest-agent
systemctl status apache2 --no-pager
```

<p align="center"><img src="captures/059-installation-apache2.png" alt="installation-apache2" width="750"></p>

Le service Apache2 est **active (running)**. Dans **110 > Résumé**, Proxmox affiche l'adresse `10.10.10.20`.

<p align="center"><img src="captures/060-resume-vm-110.png" alt="resume-vm-110" width="750"></p>

**Conclusion :** l'agent invité est reconnu par Proxmox, et Apache2 est installé et démarré.

---

## 4) Remplacement de la page d'accueil

Apache2 affiche par défaut une page de test Debian. On la remplace par une page personnalisée, pour identifier clairement le serveur pendant les tests depuis srv-win01. La page est placée dans `/var/www/html/`, le dossier publié par défaut par Apache. La balise `meta charset="utf-8"` indique au navigateur l'encodage du texte, pour que les accents (« Dupré ») s'affichent correctement.

Sur srv-deb01, en root :

```bash
echo '<meta charset="utf-8"><h1>Menuiseries Dupré - Application devis - srv-deb01</h1>' > /var/www/html/index.html
apt install -y curl
curl http://localhost
```

<p align="center"><img src="captures/061-curl-localhost.png" alt="curl-localhost" width="750"></p>

**Conclusion :** `curl` affiche le contenu de la nouvelle page : Apache sert bien « Menuiseries Dupré - Application devis - srv-deb01 ».

---

[← III. Le serveur Windows srv-win01](Partie-III-serveur-windows.md) · [Sommaire](README.md) · [V. Le conteneur ct-intranet →](Partie-V-conteneur-intranet.md)
