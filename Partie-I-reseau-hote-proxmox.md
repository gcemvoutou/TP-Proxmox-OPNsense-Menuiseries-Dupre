# I. Réseau de l'hôte Proxmox

[Sommaire](README.md) · [II. Le pare-feu fw-opnsense →](Partie-II-pare-feu-opnsense.md)

**Dans cette partie :**

- [1) Vérification de l'accès et de vmbr0](#1-vérification-de-laccès-et-de-vmbr0)
- [2) Création du pont vmbr1](#2-création-du-pont-vmbr1)
- [3) Application de la configuration](#3-application-de-la-configuration)

Proxmox utilise des ponts réseau (*Linux Bridge*), qui fonctionnent comme des switchs virtuels : on y branche les cartes réseau des VM et des conteneurs. Le pont `vmbr0` existe déjà et donne accès au réseau de la salle. On crée un second pont, `vmbr1`, qui sert de réseau interne pour les serveurs.

---

## 1) Vérification de l'accès et de vmbr0

Avant de modifier le réseau, on vérifie que l'hôte est joignable et que `vmbr0` est bien relié à la carte physique, donc au réseau bureautique.

On ouvre `https://192.168.0.102:8006` et on se connecte en `root` (realm *Linux PAM*). Dans **Centre de données > pve100 > Système > Réseau**, `vmbr0` a l'adresse `192.168.0.102/24`, la passerelle `192.168.0.254`, et sa colonne **Ports/Esclaves** contient la carte physique `nic1`.

<p align="center"><img src="captures/001-vmbr0-verification.png" alt="vmbr0-verification" width="750"></p>

**Conclusion :** l'hôte est accessible sur son interface web, et `vmbr0` est relié à la carte physique `nic1`.

---

## 2) Création du pont vmbr1

`vmbr1` n'a ni carte physique ni adresse IP. Il est donc totalement isolé : aucune machine extérieure ne peut l'atteindre, et l'hôte Proxmox lui-même n'est pas présent sur ce réseau. Le seul moyen d'entrer ou de sortir de `vmbr1` passe par le pare-feu OPNsense, qui a une interface sur chaque pont.

On clique sur **Créer > Linux Bridge**.

<p align="center"><img src="captures/002-creer-linux-bridge.png" alt="creer-linux-bridge" width="750"></p>

On remplit le formulaire : nom `vmbr1`, champs **IPv4/CIDR**, **Passerelle** et **Ports du pont** vides, **Démarrage automatique** coché, commentaire `LAN-SERVEURS`. On clique sur **Créer**.

<p align="center"><img src="captures/003-formulaire-vmbr1.png" alt="formulaire-vmbr1" width="750"></p>

**Conclusion :** le pont `vmbr1` est créé, mais il n'est pas encore actif.

---

## 3) Application de la configuration

Proxmox prépare les modifications réseau sans les appliquer tout de suite. Le bouton **Appliquer la configuration** les active sans redémarrer l'hôte. Comme `vmbr0` n'est pas modifié, l'accès à l'interface web est conservé.

On clique sur **Appliquer la configuration**, puis on confirme avec **Oui**.

<p align="center"><img src="captures/004-confirmation-application.png" alt="confirmation-application" width="750"></p>

L'interface web reste accessible, et `vmbr1` apparaît avec l'état **Actif : Oui**.

<p align="center"><img src="captures/005-vmbr1-actif.png" alt="vmbr1-actif" width="750"></p>

**Conclusion :** `vmbr1` est actif, sans adresse IP ni port physique, et l'accès à l'hôte est conservé.

---

[Sommaire](README.md) · [II. Le pare-feu fw-opnsense →](Partie-II-pare-feu-opnsense.md)
