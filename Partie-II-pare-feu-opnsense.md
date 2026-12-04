# II. Le pare-feu fw-opnsense

[← I. Réseau de l'hôte Proxmox](Partie-I-reseau-hote-proxmox.md) · [Sommaire](README.md) · [III. Le serveur Windows srv-win01 →](Partie-III-serveur-windows.md)

**Dans cette partie :**

- [1) Téléversement des ISO](#1-téléversement-des-iso)
- [2) Création de la VM 108](#2-création-de-la-vm-108)
- [3) Installation d'OPNsense](#3-installation-dopnsense)
- [4) Vérification du modèle des cartes réseau](#4-vérification-du-modèle-des-cartes-réseau)
- [5) Affectation et adressage des interfaces](#5-affectation-et-adressage-des-interfaces)
- [6) Test du WAN](#6-test-du-wan)

OPNsense est une distribution pare-feu et routeur open source basée sur FreeBSD. Ici, il joue trois rôles : passerelle des serveurs vers Internet, filtrage du trafic entre les deux réseaux et serveur DNS pour les serveurs. On l'installe en premier, car les autres serveurs en ont besoin pour accéder à Internet.

---

## 1) Téléversement des ISO

Les ISO sont les images d'installation des systèmes. On les stocke dans le stockage `local` de Proxmox pour pouvoir les monter dans le lecteur virtuel des VM.

Dans **local (pve100) > Images ISO**, on clique sur **Téléverser** et on sélectionne l'ISO OPNsense (`OPNsense-26.7-dvd-amd64.iso`). On recommence pour les ISO Windows Server 2022, virtio-win et Debian 13 (DVD).

<p align="center"><img src="captures/006-televersement-iso-opnsense.png" alt="televersement-iso-opnsense" width="378"></p>

**Conclusion :** les quatre ISO sont disponibles dans le stockage `local`.

---

## 2) Création de la VM 108

Les ID 100 à 107 étant déjà utilisés sur l'hôte, les VM du TP reçoivent les ID 108 (fw-opnsense), 109 (srv-win01) et 110 (srv-deb01).

La VM reçoit deux cartes réseau : une sur `vmbr0` (WAN, vers la salle et Internet) et une sur `vmbr1` (LAN, vers les serveurs). Le modèle VirtIO est une carte paravirtualisée : plus performante qu'une carte émulée, car le système invité communique directement avec l'hyperviseur.

On clique sur **Créer une VM** et on remplit les onglets : ID `108`, nom `fw-opnsense`, ISO OPNsense, type **Other**, système par défaut, disque de 16 Go sur `local-lvm`, 2 cœurs, 2048 Mo de mémoire, carte réseau sur `vmbr0`. On valide sans démarrer la VM.

<p align="center"><img src="captures/007-config-vm-108.png" alt="config-vm-108" width="493"></p>

On ajoute la seconde carte dans **Matériel > Ajouter > Carte réseau**, sur le pont `vmbr1`.

<p align="center"><img src="captures/008-ajouter-carte-reseau.png" alt="ajouter-carte-reseau" width="300"></p>

<p align="center"><img src="captures/009-carte-reseau-vmbr1.png" alt="carte-reseau-vmbr1" width="617"></p>

Le modèle des cartes est resté sur **Intel E1000** (`e1000`) au lieu de VirtIO : l'erreur est corrigée après l'installation (point 4).

**Conclusion :** la VM 108 est créée avec `net0` sur `vmbr0` (WAN) et `net1` sur `vmbr1` (LAN).

---

## 3) Installation d'OPNsense

L'ISO OPNsense démarre un système « live » : il tourne en mémoire et rien n'est conservé après un arrêt. L'installation copie ce système sur le disque virtuel de 16 Go (système de fichiers UFS), pour que le pare-feu et sa configuration soient persistants. Le mot de passe root défini pendant l'installation remplace le mot de passe par défaut de l'installateur, qui est public. Une fois l'installation terminée, on retire l'ISO du lecteur virtuel : sinon, la VM redémarre sur l'installateur.

On démarre la VM 108, on ouvre la **Console** et on se connecte avec l'utilisateur `installer` et le mot de passe par défaut de l'installateur.

<p align="center"><img src="captures/010-login-installer.png" alt="login-installer" width="591"></p>

On choisit le clavier **French**, puis **Install (UFS)** et le disque de la VM (16 Go).

<p align="center"><img src="captures/011-choix-disque.png" alt="choix-disque" width="465"></p>

L'installateur copie le système sur le disque (*Cloning current system*), vérifie les fichiers, puis prépare le système cible.

<p align="center"><img src="captures/012-progression-installation.png" alt="progression-installation" width="572"></p>

On définit le mot de passe root, puis on choisit **Complete Install** et **Reboot**.

<p align="center"><img src="captures/013-installation-terminee.png" alt="installation-terminee" width="451"></p>

Pendant le redémarrage, dans **Matériel > Lecteur CD/DVD > Éditer**, on choisit **N'utiliser aucun média**.

<p align="center"><img src="captures/014-retrait-iso.png" alt="retrait-iso" width="329"></p>

Au premier redémarrage, la VM est repartie sur l'installateur. On retire l'ISO, on place le disque en premier dans **Options > Ordre de démarrage**, puis on redémarre : le chargeur d'OPNsense installé s'affiche.

<p align="center"><img src="captures/015-demarrage-disque.png" alt="demarrage-disque" width="445"></p>

**Conclusion :** OPNsense est installé sur le disque, et la VM démarre dessus.

---

## 4) Vérification du modèle des cartes réseau

Au démarrage du système installé, la console affiche des interfaces `em0` et `em1`, qui correspondent à des cartes Intel E1000 émulées. Le plan demande des cartes VirtIO (`vtnet0` et `vtnet1`).

<p align="center"><img src="captures/016-interfaces-em0-em1.png" alt="interfaces-em0-em1" width="622"></p>

Dans **Matériel**, on édite **Carte réseau (net0)** : modèle **VirtIO (paravirtualisé)**, pont `vmbr0` conservé, et **Pare-feu** décoché, pour que le filtrage soit assuré uniquement par OPNsense et non aussi par le pare-feu intégré de Proxmox. On fait de même pour `net1` (pont `vmbr1`), puis on redémarre la VM, car le changement de modèle ne s'applique qu'au redémarrage.

<p align="center"><img src="captures/017-carte-virtio.png" alt="carte-virtio" width="750"></p>

**Conclusion :** les deux cartes sont en VirtIO. Les interfaces sont affectées à l'étape suivante.

---

## 5) Affectation et adressage des interfaces

OPNsense nomme les cartes VirtIO `vtnet0` et `vtnet1`. Comme `net0` est sur `vmbr0` et `net1` sur `vmbr1`, `vtnet0` correspond au WAN et `vtnet1` au LAN. On leur donne ensuite une adresse IP fixe selon le plan d'adressage. On n'active pas de serveur DHCP sur le WAN, car ce réseau est partagé avec toute la salle : un DHCP distribuerait des adresses aux autres postes et perturberait le réseau.

On se connecte en `root` dans la console et on choisit l'option **1) Assign interfaces**.

<p align="center"><img src="captures/018-option-assign-interfaces.png" alt="option-assign-interfaces" width="300"></p>

On répond `n` aux LAGG et aux VLAN, on choisit `vtnet0` pour le WAN et `vtnet1` pour le LAN, aucune interface optionnelle, puis on confirme avec `y`.

<p align="center"><img src="captures/019-affectation-wan-lan.png" alt="affectation-wan-lan" width="526"></p>

Avec l'option **2) Set interface IP address**, on configure le LAN : pas de DHCP, adresse `10.10.10.1`, masque `24`, pas de passerelle amont, pas d'IPv6, pas de serveur DHCP sur le LAN (les serveurs sont en IP fixe), interface web conservée en HTTPS.

<p align="center"><img src="captures/020-option-set-ip.png" alt="option-set-ip" width="382"></p>

On recommence avec le WAN : pas de DHCP, adresse `192.168.0.103`, masque `24`, passerelle amont `192.168.0.254`, passerelle utilisée comme DNS (`y`), pas d'IPv6, pas de serveur DHCP sur le WAN.

La première vérification montre le LAN en `10.10.10.1/24`, mais le WAN encore en DHCP (`192.168.0.243`), hors de la plage attribuée.

<p align="center"><img src="captures/021-wan-dhcp.png" alt="wan-dhcp" width="574"></p>

On refait la configuration du WAN avec l'option 2, en adresse fixe `192.168.0.103/24`.

<p align="center"><img src="captures/022-wan-adresse-fixe.png" alt="wan-adresse-fixe" width="750"></p>

**Conclusion :** le WAN est en `192.168.0.103/24` et le LAN en `10.10.10.1/24`.

---

## 6) Test du WAN

Avant de déployer les serveurs, on vérifie que le pare-feu communique avec l'extérieur. Le ping vers la passerelle de la salle (`192.168.0.254`) vérifie la connexion au réseau local : l'adresse WAN et le masque sont corrects, et la carte est bien branchée sur `vmbr0`. Le ping vers `1.1.1.1` (un serveur DNS public de Cloudflare) vérifie l'accès à Internet. Si ce second ping échoue alors que le premier réussit, le problème vient de la passerelle et non du pare-feu.

Dans la console, on choisit l'option **7) Ping host**.

<p align="center"><img src="captures/023-option-ping-host.png" alt="option-ping-host" width="317"></p>

On saisit `192.168.0.254` : les réponses s'affichent (0 % de perte).

<p align="center"><img src="captures/024-ping-passerelle.png" alt="ping-passerelle" width="461"></p>

On recommence avec `1.1.1.1` : le ping répond.

<p align="center"><img src="captures/025-ping-internet.png" alt="ping-internet" width="750"></p>

**Piège à anticiper :** en temps normal, le WAN d'un pare-feu est relié directement à Internet, où une adresse privée en source est anormale (elle signale souvent une usurpation d'adresse). OPNsense bloque donc par défaut, sur le WAN, les réseaux privés (*Block private networks*) et les adresses non attribuées (*Block bogon networks*). Ici, le WAN est lui-même dans un réseau privé (192.168.0.0/24) : ce blocage empêcherait le trafic légitime venant de la salle. Les pings de ce point ne sont pas concernés, car c'est le pare-feu qui les envoie et les réponses sont autorisées. On désactive ces deux options dans la partie III, depuis l'interface web.

**Conclusion :** le WAN du pare-feu joint la salle et Internet : le pare-feu est opérationnel.

---

[← I. Réseau de l'hôte Proxmox](Partie-I-reseau-hote-proxmox.md) · [Sommaire](README.md) · [III. Le serveur Windows srv-win01 →](Partie-III-serveur-windows.md)
