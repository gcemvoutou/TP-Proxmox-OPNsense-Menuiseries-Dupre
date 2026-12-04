# IX. Annexes

[← VIII. Exploitation](Partie-VIII-exploitation.md) · [Sommaire](README.md)

**Dans cette partie :**

- [1) A1 – Relevés](#1-a1--relevés)
- [2) A3 – Questions](#2-a3--questions)
- [3) A4 – Difficultés rencontrées et solutions](#3-a4--difficultés-rencontrées-et-solutions)

Cette partie regroupe les relevés de configuration, les réponses aux questions et les difficultés rencontrées. La matrice de tests (annexe A2) se trouve dans la partie VII.

---

## 1) A1 – Relevés

Ces commandes affichent la configuration réelle de l'hôte et des machines. Elles sont lancées dans le **Shell** de l'hôte pve100.

`cat /etc/network/interfaces` : `vmbr0` est relié à `nic1` en `192.168.0.102/24`, et `vmbr1` n'a ni adresse ni port physique (commentaire `LAN-SERVEURS`). Le pont `vmbr2` appartient à un autre TP (réseau privé FOG) et n'est pas utilisé ici.

<p align="center"><img src="captures/116-interfaces.png" alt="interfaces" width="750"></p>

`ip -br a` : `vmbr1` est actif sans adresse IPv4, et les interfaces des VM 108, 109, 110 et du conteneur 200 sont présentes.

<p align="center"><img src="captures/117-ip-br-a.png" alt="ip-br-a" width="750"></p>

`qm list` : les VM 108, 109 et 110 sont en marche.

<p align="center"><img src="captures/118-qm-list.png" alt="qm-list" width="750"></p>

`pct list` : le conteneur 200 est en marche.

<p align="center"><img src="captures/119-pct-list.png" alt="pct-list" width="750"></p>

`qm config 108` : deux cartes VirtIO (`vmbr0` et `vmbr1`), lecteur CD vide, `onboot: 1`, `startup: order=1,up=60` et snapshot `etat-initial`.

<p align="center"><img src="captures/120-qm-config-108.png" alt="qm-config-108" width="750"></p>

`pct config 200` : `unprivileged: 1`, `onboot: 1`, adresse `10.10.10.30/24`, passerelle et DNS `10.10.10.1`.

<p align="center"><img src="captures/121-pct-config-200.png" alt="pct-config-200" width="750"></p>

Ordre de démarrage de chaque machine (lignes `startup`) :

```bash
qm config 108 | grep startup   # order=1,up=60
qm config 109 | grep startup   # order=2
qm config 110 | grep startup   # order=2
pct config 200 | grep startup  # order=3
```

<p align="center"><img src="captures/122-startup-108.png" alt="startup-108" width="750"></p>

<p align="center"><img src="captures/123-startup-109.png" alt="startup-109" width="750"></p>

<p align="center"><img src="captures/124-startup-110.png" alt="startup-110" width="750"></p>

<p align="center"><img src="captures/125-startup-200.png" alt="startup-200" width="750"></p>

**Conclusion :** les relevés confirment l'adressage, l'isolement de `vmbr1`, le conteneur non privilégié et l'ordre de démarrage.

---

## 2) A3 – Questions

**1. Pourquoi le pont vmbr1 n'a-t-il ni carte physique, ni adresse IP sur l'hôte ? Quel est l'intérêt pour la sécurité ?**

Sans carte physique, `vmbr1` n'est relié à aucun réseau extérieur : c'est un switch purement virtuel. Sans adresse IP, l'hôte Proxmox n'est pas présent sur ce réseau. Le seul point de passage entre le réseau des serveurs et l'extérieur est donc l'OPNsense, qui filtre tout le trafic. Un serveur compromis ne peut atteindre ni l'hôte, ni le réseau bureautique sans passer par le pare-feu.

**2. Pourquoi faut-il vérifier les options de blocage des réseaux privés sur l'interface WAN de l'OPNsense ?**

Par défaut, OPNsense bloque sur le WAN les adresses privées et les bogons, car un WAN est normalement relié à Internet, où ces adresses sont anormales. Ici, le WAN est lui-même dans un réseau privé (`192.168.0.0/24`) : ce blocage empêcherait le trafic légitime venant de la salle. Les deux options ont donc été décochées.

**3. Pourquoi l'hôte Proxmox ne peut-il pas joindre ct-intranet (test n°11), alors que le conteneur est sur le même hôte ?**

Le conteneur est relié à `vmbr1`, sur lequel l'hôte n'a pas d'adresse IP. Pour joindre `10.10.10.30`, l'hôte envoie donc le paquet à sa passerelle (`192.168.0.254`), qui ne connaît pas le réseau `10.10.10.0/24`. Être sur la même machine physique ne suffit pas : il faut une connexion réseau, qui passe obligatoirement par l'OPNsense.

**4. Quelle est la différence entre le NAT sortant (sortie des serveurs vers Internet) et une redirection de port ?**

Le NAT sortant (NAT source) modifie l'adresse **source** : les serveurs sortent vers Internet avec l'adresse WAN du pare-feu, et les réponses reviennent vers eux. La redirection de port (NAT de destination) modifie l'adresse **destination** : une connexion qui arrive sur un port du WAN est redirigée vers un serveur interne. Le premier permet de sortir, le second permet d'entrer vers un service précis.

**5. Pourquoi l'OPNsense doit-il démarrer en premier après une coupure de courant ?**

Les serveurs utilisent l'OPNsense comme passerelle et comme DNS. S'ils démarrent avant lui, ils n'ont ni accès à Internet ni résolution de noms au démarrage, et certains services peuvent échouer (mises à jour, synchronisation de l'heure). Le délai de 60 secondes laisse au pare-feu le temps d'être opérationnel.

---

## 3) A4 – Difficultés rencontrées et solutions

| Difficulté | Solution |
|---|---|
| Après l'installation, la VM 108 redémarrait sur l'ISO d'OPNsense. | Retrait de l'ISO du lecteur virtuel et disque placé en premier dans l'ordre de démarrage. |
| Les cartes de la VM 108 étaient en Intel E1000 (`em0`/`em1`). | Modèle des deux cartes changé en VirtIO. |
| Le WAN était resté en DHCP (`192.168.0.243`), hors de la plage attribuée. | Nouvelle configuration en `192.168.0.103/24` depuis la console (option 2). |
| La console d'OPNsense utilisait un clavier QWERTY : le mot de passe root ne correspondait pas, et l'accès web était bloqué après plusieurs échecs. | Déblocage avec `pfctl -t sshlockout -T flush`, réinitialisation du mot de passe (option 3), puis mot de passe définitif saisi depuis l'interface web. |
| La touche Windows n'était pas transmise par la console Proxmox. | Ouverture de **Exécuter** par un clic droit sur **Démarrer**. |
| La configuration IP de srv-win01 a été perdue après une mauvaise réponse à un message de Windows. | Arrêt complet de la VM, puis nouvelle saisie de l'adresse fixe. |
| Le Verr Num empêchait la saisie de certaines lettres (`u`, `i`, `o`…) dans la console de srv-deb01, et la connexion en root échouait. | Désactivation du Verr Num, connexion avec l'utilisateur créé, puis passage en root avec `su -`. |
| Après l'installation depuis le DVD, `apt update` renvoyait une erreur sur la source `cdrom`. | Ligne `cdrom` mise en commentaire dans `/etc/apt/sources.list`. |
| La console graphique ne permettait pas le copier-coller. | Ajout d'un port série à la VM 110, activation de `serial-getty@ttyS0` et utilisation de la console xterm.js. |
| La règle de blocage n'avait aucun effet : l'alias `Reseau_bureautique` était vide dans le pare-feu. | **Apply** dans **Firewall > Aliases**, puis réinitialisation de la table d'états. |
| Au premier test de reprise, la VM 108 ne redémarrait pas. | Activation de **Démarrer à l'amorçage** sur la VM 108, puis nouveau redémarrage de l'hôte. |

**Conclusion :** chaque difficulté a été identifiée et corrigée, et la plateforme répond à l'ensemble du cahier des charges.

---

[← VIII. Exploitation](Partie-VIII-exploitation.md) · [Sommaire](README.md)
