<div align="center">

# 🏭 Supervision d'atelier en temps réel

## Un coup d'œil, et tout l'atelier est là.

Qui est présent, qui est à quel poste, où sont les écarts.<br>
La pointeuse et l'ERP enfin réunis sur un seul écran.

**En cours de développement pour un industriel français** · Version 0.1 · Conçue par **ACT-IA**

</div>

<p align="center"><img src="captures/apercu.png" alt="Vue par équipe" width="100%"></p>
<p align="center"><sub>La vue par équipe. Données simulées, noms inventés, codes de postes floutés. Le code source appartient au projet client et reste privé : démonstration sur demande.</sub></p>

---

## Le constat

Dans un atelier qui tourne en plusieurs équipes, deux systèmes connaissent chacun la moitié de l'histoire. La pointeuse sait qui est présent. L'ERP sait qui est déclaré sur quel poste. Personne ne croise les deux.

Les écarts se découvrent donc après coup : un opérateur présent mais affecté nulle part, un poste déclaré occupé par quelqu'un qui est parti, un pointage oublié. Le chef d'équipe passe son temps à recouper au lieu de piloter.

## La promesse

**Un écran d'atelier qui croise présence et production en continu, et montre d'abord ce qui demande une décision.**

<table>
<tr>
<td width="33%" valign="top" align="center">

### 👁️ Lisible de loin

L'écran tient en entier, sans défilement, du portable au très grand écran.<br>**Une vignette par personne.**

</td>
<td width="33%" valign="top" align="center">

### 🚦 Les écarts d'abord

Le rouge est réservé aux vraies anomalies.<br>**Ce qui est normal reste discret.**

</td>
<td width="33%" valign="top" align="center">

### 🤝 Respectueux

Chaque libellé décrit une situation, jamais un manquement.<br>**Un outil d'équipe, pas de surveillance.**

</td>
</tr>
</table>

## Une journée avec l'écran

| | Moment | Ce qui se passe |
|:---:|---|---|
| 1 | **La prise de poste** | L'équipe pointe. Les vignettes des présents s'allument, celles des absents restent en retrait. |
| 2 | **La mise en production** | Un opérateur se déclare sur un poste : sa vignette le rejoint, avec son ordre de fabrication et l'heure de début. |
| 3 | **L'écart** | Quelqu'un est arrivé mais n'a pas de poste ? Sa vignette passe en attente, et le compteur l'affiche. |
| 4 | **La correction** | Le chef d'équipe modifie le poste du jour ou l'équipe d'un opérateur, directement depuis l'écran. |
| 5 | **La relève** | Les équipes se succèdent. Rotations hebdomadaires et équipes de week-end sont suivies avec leur historique. |

Ce déroulé tourne aujourd'hui sur des données simulées, et l'écran le dit en toutes lettres.

## À l'écran

<table>
<tr>
<td width="42%" valign="top">
<img src="captures/equipe.png" alt="Les vignettes d'une équipe" width="100%">
</td>
<td width="58%" valign="top">

**Cinq situations, cinq couleurs.**

- 🟩 **En poste** : l'opérateur, son poste, son ordre de fabrication, depuis quand.
- 🟦 **Hors ordre de fabrication** : maintenance, changement d'outil. Du temps utile, mais non productif.
- 🟧 **Sans affectation** : présent, en attente d'un poste, avec la durée d'attente.
- 🟥 **Erreur de pointage** : une donnée manque ou se contredit.
- ⬜ **Absent ou hors poste** : affiché en retrait, pour ne pas distraire.

**Trois lectures du même atelier** : par poste, par équipe, par affectation.

**Une machine à remonter le temps** : une heure plus tôt, une heure plus tard, la veille. On comprend ce qui s'est passé sans rien reconstituer.

</td>
</tr>
</table>

<p align="center"><img src="captures/compteurs.png" alt="Les compteurs de pied d'écran" width="100%"></p>
<p align="center"><sub>Le pied d'écran : présents sur attendus, puis chaque situation avec son compteur.</sub></p>

## Trois niveaux d'accès, zéro friction

> *Dans un atelier, personne n'a le temps de saisir un identifiant.*

- **Tout le monde consulte.** L'écran s'ouvre sans connexion.
- **Le chef d'équipe agit.** Un mot de passe suffit pour modifier une affectation.
- **Le superviseur règle.** Paramètres, comptes et état du registre de présence lui sont réservés.

Le mot de passe désigne à lui seul le compte. La connexion se met en pause après cinq essais manqués et se ferme seule après cinq minutes d'inactivité.

## Avant, après

| | Avec deux systèmes séparés | Avec l'écran |
|---|---|---|
| **Savoir qui est présent** | Consulter la pointeuse | Affiché en continu |
| **Savoir qui est sur quel poste** | Interroger l'ERP | Affiché en continu |
| **Repérer un écart** | Après coup, en recoupant | Immédiat, en couleur |
| **Corriger une affectation** | Passer par le bureau | Depuis l'écran |
| **Comprendre la matinée** | Reconstituer de mémoire | Remonter le temps, heure par heure |

## Conçue pour durer

- 🔌 **Un raccordement sans risque.** Les sources de données sont interchangeables. Le simulateur cède la place aux vrais systèmes sans toucher au reste.
- 📢 **Une transparence totale.** Tant que l'écran n'est pas relié à l'atelier, un bandeau l'affiche en clair.
- 🖥️ **Vérifiée sur trois tailles d'écran**, du portable à l'affichage mural en très haute définition.
- 🧾 **Aucune donnée client dans le code.** Les jeux d'essai utilisent des noms inventés.
- 🧱 **Un socle éprouvé.** La même architecture que mes autres applications : testée, conteneurisée, documentée.

## Comment ça marche

```mermaid
flowchart LR
    A["Logiciel de pointage : qui est présent"] --> C["Croisement en continu"]
    B["ERP : qui est déclaré sur quel poste"] --> C
    F["Référentiel : équipes, horaires, postes"] --> C
    C --> D["Écran d'atelier"]
    C --> E["Écarts mis en évidence"]
    D --> G["Correction par le chef d'équipe"]
```

## Sous le capot

| Couche | Choix |
|---|---|
| Serveur | Python 3.12, FastAPI, SQLAlchemy 2.0 asynchrone, Alembic |
| Interface | React 18, Vite, TypeScript, Tailwind CSS |
| Données | PostgreSQL 16 |
| Exploitation | Docker Compose, tests automatisés, contrôle de qualité du code |

## État du projet

Version 0.1. Le référentiel, l'écran de supervision, le registre de présence et les niveaux d'accès fonctionnent sur données simulées. Prochaine étape : le raccordement à l'ERP et au logiciel de pointage du client. Une seconde phase portera sur la déclaration des heures.

---

<div align="center">

### Et si votre atelier se lisait d'un coup d'œil ?

**Parlons-en : le premier échange ne coûte qu'un café.**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Mickaël_Moisan-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mickael-moisan-42605774/)
[![E-mail](https://img.shields.io/badge/E--mail-mickael.moisan@act--ia.fr-D97757?style=for-the-badge&logo=maildotru&logoColor=white)](mailto:mickael.moisan@act-ia.fr)

[Voir mes autres réalisations](https://github.com/actia-mickael)

<sub>© ACT-IA, Mickaël Moisan. Tous droits réservés. Ce dépôt est une présentation : il ne contient pas le code source.</sub>

</div>
