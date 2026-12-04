# VII. Validation

[← VI. Politique de sécurité sur OPNsense](Partie-VI-politique-securite.md) · [Sommaire](README.md) · [VIII. Exploitation →](Partie-VIII-exploitation.md)

**Dans cette partie :**

- [1) Preuve du passage par la passerelle](#1-preuve-du-passage-par-la-passerelle)
- [2) Matrice de tests](#2-matrice-de-tests)

Cette partie vérifie que la plateforme respecte le cahier des charges et produit les preuves du compte rendu.

---

## 1) Preuve du passage par la passerelle

`tracert` (Windows) et `traceroute` (Linux) affichent chaque routeur traversé jusqu'à la destination. Si le premier saut est `10.10.10.1`, le trafic vers Internet passe bien par l'OPNsense, comme l'exige le cahier des charges. L'option `-d` (Windows) ou `-n` (Linux) affiche les adresses sans chercher les noms, ce qui accélère le résultat.

Sur srv-win01 : `tracert -d 1.1.1.1`.

<p align="center"><img src="captures/082-tracert-srv-win01.png" alt="tracert-srv-win01" width="750"></p>

Sur srv-deb01, puis sur ct-intranet, en root :

```bash
apt install -y traceroute
traceroute -n 1.1.1.1
```

<p align="center"><img src="captures/083-traceroute-srv-deb01.png" alt="traceroute-srv-deb01" width="750"></p>

<p align="center"><img src="captures/084-traceroute-ct-intranet.png" alt="traceroute-ct-intranet" width="750"></p>

Le deuxième saut est la passerelle de la salle. Les lignes `* * *` correspondent à des routeurs d'Internet qui ne répondent pas, ce n'est pas une erreur.

**Conclusion :** le premier saut est `10.10.10.1` sur les trois serveurs : tout le trafic vers Internet passe par l'OPNsense.

---

## 2) Matrice de tests

Pour chaque test, on prédit d'abord le résultat en raisonnant sur le fonctionnement du réseau (même réseau ou non, routage, NAT, règles de filtrage), puis on lance le test et on compare. Un écart entre la prédiction et le résultat observé révèle une erreur de configuration ou de raisonnement, qu'on explique.

| N° | Source | Test | Prédit | Observé | Explication |
|---|---|---|---|---|---|
| 1 | srv-win01 | `ping 10.10.10.1` | OK | OK | Même réseau que l'OPNsense |
| 2 | srv-win01 | `ping 10.10.10.20` et `ping 10.10.10.30` | OK | OK | Même réseau, pas de filtrage entre serveurs |
| 3 | srv-deb01 | `ping -c 4 10.10.10.30` | OK | OK | Même réseau |
| 4 | srv-deb01 | `curl http://10.10.10.30` | OK | OK | nginx en écoute sur le port 80 |
| 5 | ct-intranet | `ping -c 4 1.1.1.1` | OK | OK | Sortie Internet via le NAT de l'OPNsense |
| 6 | ct-intranet | `apt update` | OK | OK | NAT et DNS fournis par l'OPNsense |
| 7 | srv-deb01 | `ping -c 4 192.168.0.254` | KO | KO | Bloqué par la règle vers le réseau bureautique |
| 8 | srv-win01 | `ping 192.168.0.102` (hôte Proxmox) | KO | KO | L'hôte est dans 192.168.0.0/24, donc bloqué par la même règle |
| 9 | PC de la salle | `ping 10.10.10.30` | KO | KO | Pas de route vers 10.10.10.0/24, et le WAN bloque le trafic entrant |
| 10 | PC de la salle | `https://192.168.0.103` | KO | KO | Aucune règle n'autorise l'accès à l'interface web depuis le WAN |
| 11 | Hôte Proxmox | `ping -c 4 10.10.10.30` | KO | KO | L'hôte n'a pas d'adresse sur vmbr1, et sa passerelle ne connaît pas 10.10.10.0/24 |

Test 1 :

<p align="center"><img src="captures/085-test-01.png" alt="test-01" width="750"></p>

Test 2 :

<p align="center"><img src="captures/086-test-02-srv-deb01.png" alt="test-02-srv-deb01" width="750"></p>

<p align="center"><img src="captures/087-test-02-ct-intranet.png" alt="test-02-ct-intranet" width="750"></p>

Test 3 :

<p align="center"><img src="captures/088-test-03.png" alt="test-03" width="750"></p>

Test 4 :

<p align="center"><img src="captures/089-test-04.png" alt="test-04" width="750"></p>

Test 5 :

<p align="center"><img src="captures/090-test-05.png" alt="test-05" width="750"></p>

Test 6 :

<p align="center"><img src="captures/091-test-06.png" alt="test-06" width="750"></p>

Test 7 :

<p align="center"><img src="captures/092-test-07.png" alt="test-07" width="750"></p>

Test 8 :

<p align="center"><img src="captures/093-test-08.png" alt="test-08" width="750"></p>

Test 9 :

<p align="center"><img src="captures/094-test-09.png" alt="test-09" width="750"></p>

Test 11 :

<p align="center"><img src="captures/095-test-11.png" alt="test-11" width="750"></p>

**Conclusion :** tous les résultats observés correspondent aux prédictions. Les serveurs communiquent entre eux et sortent sur Internet par l'OPNsense, mais ne peuvent pas joindre le réseau bureautique, et le réseau des serveurs n'est pas accessible depuis la salle.

---

[← VI. Politique de sécurité sur OPNsense](Partie-VI-politique-securite.md) · [Sommaire](README.md) · [VIII. Exploitation →](Partie-VIII-exploitation.md)
