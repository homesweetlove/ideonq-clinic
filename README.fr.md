<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <strong>Français</strong>
</p>

# IDEONQ Clinic — Démo d’interface pour l’accueil, la file d’attente et le planning des rendez-vous en clinique (Clinic Management UI Showcase)

Ceci est une **démo web statique hors ligne** qui présente les flux d’accueil et de file d’attente d’une clinique, les plannings de rendez-vous et de salles d’examen, les dossiers d’exemple et les listes de contrôle opérationnelles du personnel. Il s’agit d’un **prototype d’interface de gestion de clinique** en JavaScript vanilla sans dépendance, qui conserve chaque interaction dans la mémoire du navigateur et n’utilise que des données synthétiques.

<p>
  <a href="https://github.com/homesweetlove/ideonq-clinic/actions/workflows/verify.yml"><img src="https://github.com/homesweetlove/ideonq-clinic/actions/workflows/verify.yml/badge.svg" alt="Verify public showcase"></a>
  <a href="https://ideonq-clinic.vercel.app"><img src="https://img.shields.io/badge/demo-Vercel-000000?logo=vercel&logoColor=white" alt="Live demo"></a>
  <img src="https://img.shields.io/badge/Node.js-%3E%3D20-339933?logo=node.js&logoColor=white" alt="Node.js 20 or newer">
  <img src="https://img.shields.io/badge/JavaScript-vanilla%20ES%20modules-F7DF1E?logo=javascript&logoColor=black" alt="Vanilla JavaScript ES modules">
  <img src="https://img.shields.io/badge/dependencies-none-blue" alt="No external dependencies">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green" alt="MIT License"></a>
</p>

![ideonq-clinic demo](docs/demo.gif)

[**▶ Ouvrir la démo web interactive**](https://ideonq-clinic.vercel.app)

> **Public demonstration only.** Every person, record, schedule, clinic, and event shown here is invented. This repository contains **no production backend, real health records, authentication system, database schema, credentials, or deployment configuration.**

IDEONQ Clinic Public Showcase est une démo web statique autonome qui présente l’orientation produit et les parcours d’écran d’IDEONQ Clinic. Ce n’est pas un projet qui publie un système réel d’exploitation d’un établissement médical ni qui utilise des informations de patients réels.

**[Ouvrir la démo web interactive](https://ideonq-clinic.vercel.app)** — comprend un parcours guidé en quatre étapes, une mise en page adaptative et un tiroir de dossier synthétique.

- Aucun appel d’API, connexion, cookie, outil d’analyse, stockage navigateur ni dépendance externe.
- Tous les patients, rendez-vous et noms de clinique d’exemple sont explicitement fictifs.
- Les modifications restent en mémoire et sont réinitialisées au rechargement.
- Le changement de rôle ne modifie que l’interface de démonstration ; il n’implémente pas d’autorisation.
- Le backend clinique privé, l’historique des sources, les migrations de base de données, les identifiants et la configuration d’exploitation **ne sont pas inclus**.

### Features

- **Tableau de bord** — compteurs d’accueil, d’attente, de consultation en cours et de visites terminées, ainsi que l’état des salles d’examen 1, 2 et 3
- **Accueil · file d’attente** — tableaux en attente / en consultation / terminé. Recherche par nom du patient, code d’accueil ou salle d’examen, puis appel ou clôture de la visite
- **Transitions d’état** — `대기 중` (en attente) → `호출` (appel) → `완료` (terminé). Un accueil terminé ne peut pas être rouvert par cette action de démo
- **Ajouter un accueil synthétique** — ajoute à la file d’attente un patient synthétique avec un code `DEMO-P-`
- **Rendez-vous · planning des salles** — frise en lecture seule. Affiche l’état d’arrivée et de réservation ainsi que l’affectation de salle. Ne crée pas de vrais rendez-vous
- **Dossier d’exemple** — ouvre un panneau de détail de dossier d’exemple en lecture seule depuis la liste des visites. Aucune information personnelle, diagnostic, prescription ni dossier clinique réel
- **Liste de contrôle opérationnelle** — basculer quatre éléments opérationnels synthétiques met à jour la progression
- **Démo guidée en quatre étapes** — enregistrer un accueil synthétique → appeler vers une salle d’examen → ouvrir un dossier d’exemple → marquer comme terminé
- **Changement de rôle (simulation d’interface)** — administrateur, médecin, personnel d’accueil. Seuls les menus visibles changent ; ce n’est pas un contrôle d’autorisation
- **Mise en page adaptative** — mise en page adaptée à la taille d’écran, menu mobile et panneau de détail

| Rôle | Écrans visibles |
| --- | --- |
| Administrateur | Tableau de bord, accueil · attente, rendez-vous · planning, travail clinique, contrôle opérationnel |
| Médecin | Tableau de bord, rendez-vous · planning, travail clinique |
| Personnel d’accueil | Tableau de bord, accueil · attente, rendez-vous · planning, contrôle opérationnel |

Chaque interaction se déroule uniquement dans la mémoire du navigateur et est réinitialisée au rechargement. Le code de la démo n’a ni requête serveur, ni cookie, ni stockage local, et les tests de périmètre public bloquent `fetch`, `XMLHttpRequest`, `WebSocket`, les URL externes, `localStorage` et `sessionStorage`. Le changement de rôle est une **simulation d’interface, et non une implémentation d’autorisation de sécurité**.

### Workflow

```mermaid
flowchart LR
    A[Enregistrer un accueil synthétique] --> B[En attente]
    B --> C[Appelé]
    C --> D[Consulter le dossier d’exemple]
    D --> E[Terminé]
```

```mermaid
flowchart TD
    A[Browser demo] --> B[UI views]
    B --> C[In-memory model]
    C --> D[Synthetic fixtures]
```

La démo guidée parcourt le flux d’accueil ci-dessus uniquement dans le navigateur. Le schéma de structure ci-dessous décrit uniquement cette vitrine publique ; ce n’est ni une topologie de déploiement ni un backend privé.

### Quickstart

Node.js 20 ou plus récent. Aucun paquet externe n’est installé.

```bash
npm run serve
```

Ouvrez `http://127.0.0.1:4173` dans un navigateur. `tools/serve.mjs` sert uniquement `demo/` et se lie à `127.0.0.1:4173`. Pour inspecter uniquement les fichiers de démo, vous pouvez aussi servir `demo/index.html` avec un serveur web statique.

```bash
npm test
```

`node --test tests/*.test.mjs` vérifie les données synthétiques, les transitions d’état, la recherche, les menus selon le rôle et les limites du périmètre public. GitHub Actions `Verify public showcase` exécute `npm test` avec Node.js 22 lors des push et des pull requests.

### Tech Stack

| Domaine | Technologie |
| --- | --- |
| UI | HTML, CSS, vanilla JavaScript ES modules |
| État | Données synthétiques dans la mémoire du navigateur (`demo/model.mjs`, `demo/sample-data.mjs`) |
| Icônes | SVG Lucide inclus dans le dépôt (`demo/icons.mjs`) |
| Serveur local | Node.js `http` (`tools/serve.mjs`), sans paquet externe |
| Tests | Lanceur de tests intégré de Node.js |
| CI | GitHub Actions, Node.js 22 |
| Démo publique | [ideonq-clinic.vercel.app](https://ideonq-clinic.vercel.app) |

### Repository Structure

```text
.
├── .github/workflows/verify.yml   # npm test lors d’un push et d’une pull request
├── demo/
│   ├── index.html                 # coquille du document
│   ├── app.mjs                    # rendu et interaction
│   ├── model.mjs                  # état en mémoire, filtres, changements d’état
│   ├── sample-data.mjs            # jeux de données fictifs
│   ├── icons.mjs                  # icônes SVG Lucide autonomes
│   └── styles.css                 # mise en page adaptative
├── docs/
│   ├── ARCHITECTURE.md
│   └── PUBLIC-SCOPE.md
├── tests/
│   ├── model.test.mjs
│   └── public-scope.test.mjs
├── tools/serve.mjs                # serveur statique de demo/ sur 127.0.0.1:4173
├── package.json
├── LICENSE
├── SECURITY.md
└── THIRD_PARTY.md
```

### Périmètre du projet

| Inclus | Non inclus |
| --- | --- |
| Interface HTML/CSS/JavaScript autonome | Code source complet de l’application Flutter privée d’origine |
| Données synthétiques et interaction locale | Implémentations d’authentification, d’autorisation et de chiffrement des informations médicales |
| Parcours d’écran et documentation technique | Serveur d’API, PostgreSQL, migrations |
| Tests automatisés, fichiers statiques | Sauvegarde et restauration, infrastructure d’exploitation, secrets |

Cette démo est une **version abrégée destinée à expliquer le flux de travail et l’interface du produit**. Elle ne doit pas être utilisée pour rédiger de vrais dossiers cliniques, traiter des informations personnelles, exploiter un établissement médical, prouver un niveau de sécurité ou déployer un service de production.

Voir le [périmètre public](docs/PUBLIC-SCOPE.md) pour les principes de séparation public/privé, et l’[architecture](docs/ARCHITECTURE.md) pour la structure simplifiée.
Les mentions de licence des icônes se trouvent dans [THIRD_PARTY.md](THIRD_PARTY.md). Les consignes de sécurité et de confidentialité se trouvent dans [SECURITY.md](SECURITY.md).

Exécutez `npm run serve`, ouvrez `http://127.0.0.1:4173`, puis exécutez `npm test` pour la suite de tests locale (Node.js 20+).

**Ceci n’est pas un dispositif médical, un système de dossier médical électronique ni une solution clinique prête pour la production.** Ne l’utilisez pas avec des données de patients ni pour des décisions cliniques.

### License

Le code de **ce dépôt de vitrine uniquement** est disponible sous la [MIT License](LICENSE). Le nom IDEONQ et les signes distinctifs ne sont pas concédés en tant que marques. Cette licence ne couvre aucun dépôt IDEONQ privé distinct ni le code de tiers.
