<div align="center">

# 🏭 Supervision d'atelier en temps réel

### Qui est à quel poste, maintenant ?

Réalisé par **ACT-IA** pour un industriel français · En cours de développement

</div>

> **Ceci est une présentation.** Le code source appartient au projet client et reste privé. Démonstration sur demande.

<p align="center"><img src="captures/apercu.png" alt="Vue par équipe" width="100%"></p>
<p align="center"><sub>La vue par équipe : qui est en poste, qui attend une affectation, où se trouvent les écarts. Données simulées, noms inventés, codes de postes floutés.</sub></p>

---

## Le problème

Dans un atelier qui tourne en plusieurs équipes, deux systèmes connaissent chacun la moitié de l'histoire. La pointeuse sait qui est présent. L'ERP sait qui est déclaré sur quel poste. Personne ne croise les deux.

Les écarts se découvrent donc après coup : un opérateur présent mais affecté nulle part, un poste déclaré occupé par quelqu'un qui est parti, un pointage oublié.

## La solution

Un écran d'atelier, lisible de loin, qui croise présence et production en continu.

- 👥 **Trois lectures du même atelier.** Par poste, par équipe, ou par affectation.
- 🚦 **Les écarts sautent aux yeux.** Un code couleur distingue en poste, hors ordre de fabrication, sans affectation, erreur de pointage et absent.
- 🔢 **Les compteurs en un regard.** Présents sur attendus, en poste, en attente, pointages à vérifier.
- ⏪ **On remonte le temps.** Heure par heure, pour comprendre ce qui s'est passé plus tôt dans la journée.
- 🔁 **Les changements d'équipe sont suivis.** Permanents, temporaires ou ponctuels, avec leur historique.
- 🔓 **La consultation est libre, l'action est protégée.** L'écran s'ouvre sans connexion. Modifier une affectation ou un paramètre demande un mot de passe.

## Comment ça marche

```mermaid
flowchart LR
    A["Logiciel de pointage : qui est présent"] --> C["Croisement en continu"]
    B["ERP : qui est déclaré sur quel poste"] --> C
    C --> D["Écran d'atelier"]
    C --> E["Écarts mis en évidence"]
    F["Référentiel : équipes, horaires, postes"] --> C
```

## Ce qui fait la différence

| | |
|---|---|
| **Un raccordement sans risque** | Les sources de données sont interchangeables. Le simulateur cède la place aux vrais systèmes sans toucher au reste de l'application. |
| **Une transparence totale** | Tant que l'écran n'est pas relié à l'atelier, un bandeau l'affiche en clair. |
| **Une sécurité adaptée à l'atelier** | Un mot de passe suffit, la connexion se met en pause après cinq essais et se ferme seule après cinq minutes d'inactivité. |
| **Aucune donnée client dans le code** | Les jeux d'essai utilisent des noms inventés. |
| **Un socle éprouvé** | La même architecture que mes autres applications en service : testée, conteneurisée, documentée. |

## Sous le capot

| Couche | Choix |
|---|---|
| Serveur | Python 3.12, FastAPI, SQLAlchemy 2.0 asynchrone, Alembic |
| Interface | React 18, Vite, TypeScript, Tailwind CSS |
| Données | PostgreSQL 16 |
| Exploitation | Docker Compose, tests automatisés, contrôle de qualité du code |

## État du projet

Version 0.1. Le socle, le référentiel et l'écran de supervision fonctionnent sur données simulées. Prochaine étape : le raccordement à l'ERP et au logiciel de pointage du client.

---

<div align="center">

### Un besoin proche dans votre entreprise ?

**Parlons-en : le premier échange ne coûte qu'un café.**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Mickaël_Moisan-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mickael-moisan-42605774/)
[![E-mail](https://img.shields.io/badge/E--mail-mickael.moisan@act--ia.fr-D97757?style=for-the-badge&logo=maildotru&logoColor=white)](mailto:mickael.moisan@act-ia.fr)

[Voir mes autres réalisations](https://github.com/actia-mickael)

<sub>© ACT-IA, Mickaël Moisan. Tous droits réservés. Ce dépôt est une présentation : il ne contient pas le code source.</sub>

</div>
