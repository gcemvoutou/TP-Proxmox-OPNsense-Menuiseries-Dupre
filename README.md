# TP – Mise en route de l'infrastructure serveurs des Menuiseries Dupré

![Proxmox VE](https://img.shields.io/badge/Proxmox_VE-9.2.2-E57000?logo=proxmox&logoColor=white)
![OPNsense](https://img.shields.io/badge/OPNsense-26.7-D94F00?logo=opnsense&logoColor=white)
![Windows Server](https://img.shields.io/badge/Windows_Server-2022-0078D6?logo=windows&logoColor=white)
![Debian](https://img.shields.io/badge/Debian-13-A81D33?logo=debian&logoColor=white)
![Apache](https://img.shields.io/badge/Apache-2-D22128?logo=apache&logoColor=white)
![nginx](https://img.shields.io/badge/nginx-Debian_13-009639?logo=nginx&logoColor=white)

## Présentation du projet

L'entreprise Menuiseries Dupré (PME de 25 salariés) virtualise son système d'information sur un serveur Proxmox VE 9, car son ancien serveur physique est tombé en panne deux fois en six mois. Ce TP d'entraînement de BTS SIO option SISR met en route cette nouvelle plateforme, dans le rôle d'un technicien de l'ESN InfoSud.

Les serveurs sont placés dans un réseau dédié (`10.10.10.0/24`), séparé du réseau bureautique (`192.168.0.0/24`), avec un pare-feu OPNsense comme unique point de passage entre les deux. Trois serveurs sont déployés derrière ce pare-feu : un serveur Windows, un serveur Debian en VM et un conteneur LXC Debian. Cette séparation limite la propagation d'une attaque : un serveur compromis ne peut pas atteindre directement les postes des salariés.

## Objectifs

- Créer un réseau des serveurs isolé (`vmbr1`) sur l'hôte Proxmox.
- Installer un pare-feu OPNsense, unique point de passage entre le réseau bureautique et le réseau des serveurs.
- Déployer un serveur Windows Server 2022, un serveur Debian (VM KVM) et un conteneur LXC Debian.
- Faire sortir les serveurs sur Internet uniquement par l'OPNsense.
- Empêcher les serveurs d'initier des connexions vers le réseau bureautique, avec journalisation.
- Valider la plateforme par une matrice de tests.
- Assurer un redémarrage automatique dans le bon ordre, avec snapshots, sauvegarde et export de configuration.

## Environnement

| Élément | Valeur |
|---|---|
| Hyperviseur | Proxmox VE 9.2.2, nœud `pve100` (`192.168.0.102/24`) |
| Pare-feu | VM 108 `fw-opnsense`, OPNsense 26.7 : WAN `192.168.0.103/24`, LAN `10.10.10.1/24` |
| Serveur Windows | VM 109 `srv-win01`, Windows Server 2022, `10.10.10.10/24` |
| Serveur Debian | VM 110 `srv-deb01`, Debian 13 + Apache2, `10.10.10.20/24` |
| Conteneur | CT 200 `ct-intranet`, Debian 13 (non privilégié) + nginx, `10.10.10.30/24` |
| Réseau bureautique | `192.168.0.0/24`, passerelle `192.168.0.254` (plage attribuée : `.100` à `.109`) |
| Réseau des serveurs | `10.10.10.0/24` sur `vmbr1`, passerelle et DNS `10.10.10.1` |
| Outils | ISO virtio-win, console xterm.js, `ping`, `curl`, `traceroute` |

### Plan d'adressage

Le plan d'adressage a été adapté à la plage attribuée (`192.168.0.100` à `192.168.0.109`).

| Machine | ID | Nom | Réseau | Adresse IP | Passerelle |
|---|---|---|---|---|---|
| Hôte | – | pve100 | vmbr0 | 192.168.0.102/24 | 192.168.0.254 |
| Pare-feu (WAN) | 108 | fw-opnsense | vmbr0 | 192.168.0.103/24 | 192.168.0.254 |
| Pare-feu (LAN) | 108 | fw-opnsense | vmbr1 | 10.10.10.1/24 | – |
| Serveur Windows | 109 | srv-win01 | vmbr1 | 10.10.10.10/24 | 10.10.10.1 |
| Serveur Debian | 110 | srv-deb01 | vmbr1 | 10.10.10.20/24 | 10.10.10.1 |
| Conteneur intranet | 200 | ct-intranet | vmbr1 | 10.10.10.30/24 | 10.10.10.1 |

### Schéma réseau

Le réseau bureautique est relié au pont `vmbr0` de l'hôte pve100. Le pare-feu fw-opnsense a son WAN sur `vmbr0` et son LAN sur `vmbr1`, le réseau isolé des serveurs : c'est le seul point de passage entre les deux réseaux.

<p align="center"><img src="captures/schema-reseau.png" alt="schema-reseau" width="750"></p>

## Sommaire

| Partie | Contenu |
|---|---|
| [I. Réseau de l'hôte Proxmox](Partie-I-reseau-hote-proxmox.md) | Vérification de l'accès et de vmbr0, Création du pont vmbr1, Application de la configuration |
| [II. Le pare-feu fw-opnsense](Partie-II-pare-feu-opnsense.md) | Téléversement des ISO, Création de la VM 108, Installation d'OPNsense, Vérification du modèle des cartes réseau, Affectation et adressage des interfaces, Test du WAN |
| [III. Le serveur Windows srv-win01](Partie-III-serveur-windows.md) | Création de la VM 109, Installation de Windows Server 2022, Installation des pilotes et outils invités, Configuration du nom et de l'adresse IP, Autorisation du ping, Administration de l'OPNsense depuis srv-win01 |
| [IV. Le serveur Debian srv-deb01](Partie-IV-serveur-debian.md) | Création de la VM 110, Installation de Debian, Installation de l'agent invité et d'Apache2, Remplacement de la page d'accueil |
| [V. Le conteneur ct-intranet](Partie-V-conteneur-intranet.md) | Téléchargement du modèle, Création du conteneur 200, Mise à jour et installation de nginx, Remplacement de la page d'accueil |
| [VI. Politique de sécurité sur OPNsense](Partie-VI-politique-securite.md) | Création de la règle de blocage, Journalisation des paquets bloqués, Vérification de l'ordre des règles, Démonstration du fonctionnement |
| [VII. Validation](Partie-VII-validation.md) | Preuve du passage par la passerelle, Matrice de tests |
| [VIII. Exploitation](Partie-VIII-exploitation.md) | Démarrage automatique et ordre de démarrage, Snapshots, Sauvegarde du conteneur, Export de la configuration de l'OPNsense, Test de reprise |
| [IX. Annexes](Partie-IX-annexes.md) | A1 – Relevés, A3 – Questions, A4 – Difficultés rencontrées et solutions |

## Organisation du dépôt

```text
TP-Proxmox-OPNsense-Menuiseries-Dupre/
├── README.md
├── Partie-I-reseau-hote-proxmox.md
├── Partie-II-pare-feu-opnsense.md
├── Partie-III-serveur-windows.md
├── Partie-IV-serveur-debian.md
├── Partie-V-conteneur-intranet.md
├── Partie-VI-politique-securite.md
├── Partie-VII-validation.md
├── Partie-VIII-exploitation.md
├── Partie-IX-annexes.md
└── captures/
```
