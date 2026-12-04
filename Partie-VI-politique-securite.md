# VI. Politique de sécurité sur OPNsense

[← V. Le conteneur ct-intranet](Partie-V-conteneur-intranet.md) · [Sommaire](README.md) · [VII. Validation →](Partie-VII-validation.md)

**Dans cette partie :**

- [1) Création de la règle de blocage](#1-création-de-la-règle-de-blocage)
- [2) Journalisation des paquets bloqués](#2-journalisation-des-paquets-bloqués)
- [3) Vérification de l'ordre des règles](#3-vérification-de-lordre-des-règles)
- [4) Démonstration du fonctionnement](#4-démonstration-du-fonctionnement)

Par défaut, OPNsense autorise tout le trafic venant du LAN (règle *Default allow LAN to any rule*). Les serveurs peuvent donc joindre les postes du réseau bureautique (`192.168.0.0/24`). Le cahier des charges l'interdit : si un serveur est compromis, l'attaque ne doit pas pouvoir se propager vers les postes des salariés. Les serveurs doivent en revanche garder leur accès à Internet.

---

## 1) Création de la règle de blocage

La règle est placée sur l'interface **LAN**, dans le sens **entrant** (*in*), car c'est par là que le trafic des serveurs entre dans le pare-feu. Elle bloque tout ce qui part du réseau des serveurs (*LAN net*) vers le réseau bureautique, quel que soit le protocole.

Le champ **Destination** de cette version d'OPNsense n'accepte pas la saisie directe d'un réseau. Le réseau bureautique est donc déclaré dans un **alias**, un nom qui représente le réseau `192.168.0.0/24` : la règle est plus lisible, et l'alias peut être réutilisé dans d'autres règles.

Sur srv-win01, dans l'interface web de l'OPNsense, on va dans **Firewall > Aliases** et on clique sur **+** : nom `Reseau_bureautique`, type **Network(s)**, contenu `192.168.0.0/24`, description « Réseau des postes des salariés ». On clique sur **Save**, puis sur **Apply**.

<p align="center"><img src="captures/073-alias-reseau-bureautique.png" alt="alias-reseau-bureautique" width="669"></p>

Sans **Apply**, l'alias est enregistré mais reste vide dans le pare-feu. **Firewall > Diagnostics > Aliases** permet de vérifier qu'il contient bien `192.168.0.0/24`.

<p align="center"><img src="captures/074-alias-charge.png" alt="alias-charge" width="562"></p>

Dans **Firewall > Rules > LAN**, on clique sur le bouton **+** (en bas à droite de la liste) et on remplit le formulaire : description `Blocage serveurs vers réseau bureautique`, interface **LAN**, **Quick** coché, action **Block**, direction **In**, version **IPv4**, protocole **any**.

<p align="center"><img src="captures/075-regle-blocage-filtre.png" alt="regle-blocage-filtre" width="662"></p>

**Conclusion :** la règle de blocage est renseignée, avec l'alias comme destination.

---

## 2) Journalisation des paquets bloqués

La journalisation enregistre chaque paquet bloqué par la règle. Elle sert à prouver que la règle fonctionne et, en production, à repérer un comportement suspect (par exemple, un serveur compromis qui tenterait de joindre les postes).

Dans le même formulaire, la source est **LAN network**, la destination **Reseau_bureautique**, et la case **Log** est cochée. On enregistre avec **Save**.

<p align="center"><img src="captures/076-regle-blocage-log.png" alt="regle-blocage-log" width="750"></p>

**Conclusion :** la règle est enregistrée, avec la journalisation activée.

---

## 3) Vérification de l'ordre des règles

OPNsense lit les règles d'une interface de haut en bas et applique la première qui correspond au paquet (option *Quick*). Après sa création, la règle de blocage se trouvait sous les règles *Default allow LAN to any rule* : le trafic vers le réseau bureautique aurait été autorisé avant que le blocage ne soit lu.

On coche la case de la règle de blocage, puis on clique sur le bouton **←** de la ligne **Default allow LAN to any rule** (IPv4) : la règle sélectionnée passe avant celle-ci. On clique ensuite sur **Apply**.

<p align="center"><img src="captures/077-regle-blocage-premiere.png" alt="regle-blocage-premiere" width="750"></p>

<p align="center"><img src="captures/078-liste-regles-lan.png" alt="liste-regles-lan" width="750"></p>

**Conclusion :** la règle de blocage est en première position, avant la règle générale d'accès à Internet.

---

## 4) Démonstration du fonctionnement

On vérifie que la règle a l'effet attendu : les serveurs ne joignent plus le réseau bureautique, mais accèdent toujours à Internet. Avant le test, on vide la table d'états (**Firewall > Diagnostics > States > Reset state table**), pour supprimer les connexions autorisées avant la règle.

Sur srv-deb01, `ping -c 4 192.168.0.254` affiche **100 % packet loss**.

<p align="center"><img src="captures/079-ping-bureautique-bloque.png" alt="ping-bureautique-bloque" width="636"></p>

`ping -c 4 1.1.1.1` répond : l'accès à Internet est conservé.

<p align="center"><img src="captures/080-ping-internet-ok.png" alt="ping-internet-ok" width="612"></p>

Sur srv-win01, **Firewall > Log Files > Live View** (filtre `10.10.10.20`) montre les paquets ICMP de srv-deb01 vers `192.168.0.254`, bloqués sur l'interface LAN par la règle **Blocage serveurs vers réseau bureautique**.

<p align="center"><img src="captures/081-live-view-blocage.png" alt="live-view-blocage" width="750"></p>

**Conclusion :** les serveurs ne joignent plus le réseau bureautique mais accèdent toujours à Internet, et les blocages sont journalisés.

---

[← V. Le conteneur ct-intranet](Partie-V-conteneur-intranet.md) · [Sommaire](README.md) · [VII. Validation →](Partie-VII-validation.md)
