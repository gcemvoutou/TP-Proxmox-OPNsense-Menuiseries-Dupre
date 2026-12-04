# III. Le serveur Windows srv-win01

[← II. Le pare-feu fw-opnsense](Partie-II-pare-feu-opnsense.md) · [Sommaire](README.md) · [IV. Le serveur Debian srv-deb01 →](Partie-IV-serveur-debian.md)

**Dans cette partie :**

- [1) Création de la VM 109](#1-création-de-la-vm-109)
- [2) Installation de Windows Server 2022](#2-installation-de-windows-server-2022)
- [3) Installation des pilotes et outils invités](#3-installation-des-pilotes-et-outils-invités)
- [4) Configuration du nom et de l'adresse IP](#4-configuration-du-nom-et-de-ladresse-ip)
- [5) Autorisation du ping](#5-autorisation-du-ping)
- [6) Administration de l'OPNsense depuis srv-win01](#6-administration-de-lopnsense-depuis-srv-win01)

srv-win01 est le futur serveur de fichiers et d'annuaire de l'entreprise. Il sert aussi de poste d'administration du pare-feu : l'interface web d'OPNsense n'est accessible que depuis le LAN, donc depuis le réseau des serveurs.

---

## 1) Création de la VM 109

Le type *Microsoft Windows* applique automatiquement des réglages adaptés à Windows (horloge, firmware UEFI, puce TPM virtuelle). Le disque et la carte réseau sont en VirtIO pour les performances. VirtIO est une technologie de paravirtualisation : au lieu d'émuler un matériel réel, la VM utilise des pilotes qui communiquent directement avec l'hyperviseur. Windows n'intègre pas ces pilotes nativement : on monte donc l'ISO virtio-win dans un second lecteur. L'agent QEMU permet à Proxmox de communiquer avec le système invité : afficher son adresse IP, l'arrêter proprement et figer le disque pendant une sauvegarde.

On clique sur **Créer une VM** et on remplit les onglets :

- Général : ID `109`, nom `srv-win01` ;
- Système d'exploitation : ISO Windows Server 2022, type **Microsoft Windows**, version **11/2022/2025**, avec **Ajouter un lecteur supplémentaire pour les pilotes VirtIO** coché et l'ISO virtio-win ;
- Système : **Qemu Agent** coché, contrôleur SCSI **VirtIO SCSI single**, disque EFI et TPM sur `local-lvm` ;
- Disques : bus **SCSI**, `local-lvm`, 40 Go ;
- Processeur : 2 cœurs ; Mémoire : 4096 Mo ;
- Réseau : pont `vmbr1`, modèle **VirtIO (paravirtualisé)** ;
- Confirmation : **Démarrer après création** décoché.

<p align="center"><img src="captures/026-config-vm-109.png" alt="config-vm-109" width="750"></p>

Dans **Matériel**, les deux lecteurs CD/DVD (ISO Windows et ISO virtio-win), le disque de 40 Go et la carte réseau `virtio` sur `vmbr1` sont présents.

<p align="center"><img src="captures/027-materiel-vm-109.png" alt="materiel-vm-109" width="750"></p>

**Conclusion :** la VM 109 est créée avec l'ISO Windows et l'ISO virtio-win montées.

---

## 2) Installation de Windows Server 2022

Le disque de la VM est relié à un contrôleur VirtIO SCSI, que l'installateur Windows ne connaît pas : sans pilote, il n'affiche aucun disque. On charge donc le pilote `vioscsi` depuis l'ISO virtio-win pendant l'installation. On choisit la version **avec expérience de bureau** (interface graphique), qui facilite l'administration et permet d'utiliser un navigateur pour gérer le pare-feu.

On démarre la VM et on appuie sur une touche au message « Press any key to boot from CD or DVD ». Si le menu de démarrage UEFI s'affiche à la place, on choisit le lecteur DVD contenant l'ISO Windows (`QM00003`, lecteur `ide2`). On choisit la langue **Français**, puis **Installer maintenant**, et l'édition **Windows Server 2022 Standard Evaluation (expérience de bureau)**.

<p align="center"><img src="captures/028-choix-edition.png" alt="choix-edition" width="750"></p>

On accepte les termes du contrat de licence.

<p align="center"><img src="captures/029-licence.png" alt="licence" width="750"></p>

On choisit **Personnalisé : installer uniquement Windows (avancé)**.

<p align="center"><img src="captures/030-installation-personnalisee.png" alt="installation-personnalisee" width="750"></p>

Aucun disque n'apparaît : on clique sur **Charger un pilote > Parcourir**, puis on sélectionne le dossier `vioscsi > 2k22 > amd64` du lecteur virtio-win.

<p align="center"><img src="captures/031-dossier-vioscsi.png" alt="dossier-vioscsi" width="750"></p>

On sélectionne le pilote **Red Hat VirtIO SCSI pass-through controller**.

<p align="center"><img src="captures/032-pilote-vioscsi.png" alt="pilote-vioscsi" width="750"></p>

Le disque apparaît (**Espace non alloué**, 40 Go) : on le sélectionne et l'installation se poursuit avec ses redémarrages automatiques.

<p align="center"><img src="captures/033-disque-40go.png" alt="disque-40go" width="750"></p>

On définit le mot de passe du compte Administrateur, puis on se connecte avec **Ctrl+Alt+Suppr**, envoyé par le bouton du menu latéral de la console Proxmox.

<p align="center"><img src="captures/034-gestionnaire-de-serveur.png" alt="gestionnaire-de-serveur" width="750"></p>

**Conclusion :** Windows Server 2022 est installé sur le disque VirtIO, et la session Administrateur est ouverte.

---

## 3) Installation des pilotes et outils invités

Pendant l'installation, seul le pilote du disque a été chargé. Les autres périphériques VirtIO, dont la carte réseau, n'ont pas encore de pilote. Le programme `virtio-win-guest-tools` installe en une seule fois tous les pilotes VirtIO et l'agent QEMU.

Dans l'Explorateur de fichiers, sur le lecteur virtio-win, on lance `virtio-win-guest-tools.exe`.

<p align="center"><img src="captures/035-guest-tools-exe.png" alt="guest-tools-exe" width="750"></p>

On suit l'installation (licence acceptée, puis **Install**) et on redémarre si demandé.

<p align="center"><img src="captures/036-installation-guest-tools.png" alt="installation-guest-tools" width="750"></p>

Dans Proxmox, **109 > Résumé** affiche maintenant l'adresse IP de la VM : l'agent QEMU est reconnu. À ce stade, cette adresse est `169.254.79.11`, une adresse APIPA que Windows s'attribue quand il ne trouve pas de serveur DHCP. C'est normal : l'adresse fixe est configurée au point suivant.

**Conclusion :** les pilotes sont installés et l'agent QEMU est reconnu par Proxmox.

---

## 4) Configuration du nom et de l'adresse IP

Le nom par défaut de Windows est généré aléatoirement (`WIN-XXXX`) : on le remplace par `SRV-WIN01` pour identifier clairement le serveur. Les serveurs ont une adresse IP fixe, pour qu'on puisse toujours les joindre à la même adresse. L'adresse APIPA (169.254.x.x) ne permet pas de communiquer avec l'OPNsense. La passerelle et le DNS pointent vers l'OPNsense (`10.10.10.1`), qui assure la sortie vers Internet et la résolution des noms.

La touche Windows n'étant pas transmise par la console Proxmox, on ouvre **Exécuter** par un clic droit sur **Démarrer**. On lance `sysdm.cpl`, on clique sur **Modifier**, on saisit le nom `SRV-WIN01`, puis on redémarre.

<p align="center"><img src="captures/037-nom-srv-win01.png" alt="nom-srv-win01" width="750"></p>

On lance `ncpa.cpl`, on ouvre les **Propriétés** de la carte **Ethernet**, puis celles de **Protocole Internet version 4 (TCP/IPv4)**.

<p align="center"><img src="captures/038-tcp-ipv4.png" alt="tcp-ipv4" width="750"></p>

On coche **Utiliser l'adresse IP suivante** et on saisit l'adresse `10.10.10.10`, le masque `255.255.255.0`, la passerelle `10.10.10.1` et le DNS préféré `10.10.10.1`. On valide avec **OK** dans les deux fenêtres.

<p align="center"><img src="captures/039-adresse-fixe.png" alt="adresse-fixe" width="750"></p>

`ipconfig /all` confirme la configuration : DHCP désactivé, adresse `10.10.10.10`, passerelle et DNS `10.10.10.1`.

<p align="center"><img src="captures/040-ipconfig.png" alt="ipconfig" width="750"></p>

`ping 10.10.10.1` : l'OPNsense répond.

<p align="center"><img src="captures/041-ping-opnsense.png" alt="ping-opnsense" width="750"></p>

**Conclusion :** le serveur s'appelle SRV-WIN01 et a l'adresse `10.10.10.10/24`, avec l'OPNsense comme passerelle et DNS. Le Résumé de la VM 109 affiche maintenant `10.10.10.10`.

---

## 5) Autorisation du ping

Par défaut, le pare-feu de Windows bloque les requêtes ICMP entrantes : le serveur ne répond pas aux pings, même s'il fonctionne. Le ping précédent fonctionnait, car il partait de srv-win01 ; dans l'autre sens, le ping lancé depuis la console OPNsense (option 7) vers `10.10.10.10` échoue.

<p align="center"><img src="captures/042-ping-entrant-bloque.png" alt="ping-entrant-bloque" width="750"></p>

On active donc la règle qui autorise les demandes d'écho ICMPv4, pour pouvoir tester la connectivité vers srv-win01 depuis les autres machines (matrice de tests de la partie VII). On lance `wf.msc` et on ouvre **Règles de trafic entrant**.

<p align="center"><img src="captures/043-regles-trafic-entrant.png" alt="regles-trafic-entrant" width="750"></p>

On repère la règle **Partage de fichiers et d'imprimantes (Demande d'écho - Trafic entrant ICMPv4)**.

<p align="center"><img src="captures/044-regle-icmpv4.png" alt="regle-icmpv4" width="750"></p>

Par un clic droit, on choisit **Activer la règle** : elle affiche une coche verte et s'applique à tous les profils réseau.

<p align="center"><img src="captures/045-regle-activee.png" alt="regle-activee" width="750"></p>

Le même ping depuis la console OPNsense répond maintenant (`ttl=128`, valeur typique de Windows).

<p align="center"><img src="captures/046-ping-entrant-ok.png" alt="ping-entrant-ok" width="750"></p>

**Conclusion :** srv-win01 répond aux pings. La règle autorise seulement les requêtes de ping, qui servent à vérifier que la machine est joignable.

---

## 6) Administration de l'OPNsense depuis srv-win01

L'interface web d'OPNsense n'est accessible que depuis le LAN : on l'administre donc depuis srv-win01. On change d'abord le mot de passe root, car un mot de passe connu ou par défaut est une faille de sécurité. On corrige ensuite le piège du WAN vu dans la partie II, puis on vérifie deux services indispensables aux serveurs : le NAT sortant et le résolveur DNS Unbound.

Sur srv-win01, on ouvre Edge sur `https://10.10.10.1` et on accepte l'avertissement du certificat (**Avancé > Continuer**) : il s'agit du certificat auto-signé créé à l'installation. On se connecte en `root`.

<p align="center"><img src="captures/047-connexion-opnsense.png" alt="connexion-opnsense" width="750"></p>

L'assistant de configuration initiale s'affiche : on le quitte avec **Abort**, sans modifier la configuration. Le tableau de bord s'affiche.

<p align="center"><img src="captures/048-tableau-de-bord.png" alt="tableau-de-bord" width="750"></p>

Dans **System > Access > Users**, on modifie l'utilisateur `root`, on décoche **Scrambled Password** (qui remplacerait le mot de passe par un mot de passe aléatoire), on saisit le nouveau mot de passe et on enregistre avec **Save**.

Dans **Interfaces > [WAN]**, on décoche **Block private networks** et **Block bogon networks**, puis on clique sur **Save** et **Apply changes**.

<p align="center"><img src="captures/049-wan-options-decochees.png" alt="wan-options-decochees" width="750"></p>

Dans **Firewall > NAT > Source NAT** (appelé *Outbound* dans les versions précédentes), le mode est **Automatic** : des règles générées automatiquement traduisent le réseau des serveurs (`10.10.10.0/24`) vers l'adresse WAN du pare-feu (`192.168.0.103`). Sans ce NAT, les réponses ne pourraient pas revenir vers les serveurs, car leurs adresses privées ne sont pas connues à l'extérieur.

<p align="center"><img src="captures/050-source-nat-automatique.png" alt="source-nat-automatique" width="750"></p>

Dans **Services > Unbound DNS > General**, **Enable Unbound** est coché : Unbound répond aux requêtes DNS des serveurs, qui utilisent `10.10.10.1` comme DNS.

<p align="center"><img src="captures/051-unbound-active.png" alt="unbound-active" width="750"></p>

Sur srv-win01, `nslookup www.google.fr` montre que la requête est traitée par l'OPNsense (`10.10.10.1`) et que le nom est résolu. « Réponse ne faisant pas autorité » est normal : l'OPNsense n'est pas le serveur DNS officiel de google.fr, il relaie la réponse.

<p align="center"><img src="captures/052-nslookup.png" alt="nslookup" width="750"></p>

Un site Internet s'ouvre dans le navigateur.

<p align="center"><img src="captures/053-navigation-internet.png" alt="navigation-internet" width="750"></p>

**Conclusion :** srv-win01 accède à l'interface web de l'OPNsense et à Internet. L'accès au pare-feu est sécurisé (mot de passe changé), le WAN accepte le trafic de la salle, le NAT source permet aux serveurs de sortir sur Internet et Unbound leur fournit la résolution des noms.

---

[← II. Le pare-feu fw-opnsense](Partie-II-pare-feu-opnsense.md) · [Sommaire](README.md) · [IV. Le serveur Debian srv-deb01 →](Partie-IV-serveur-debian.md)
