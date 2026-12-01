# ⚙️ GitHub Actions — CI/CD & Automation

<p align="center">
  <img src="https://img.shields.io/badge/GitHub_Actions-CI%2FCD-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions"/>
  <img src="https://img.shields.io/badge/DevOps-Learning-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="DevOps"/>
  <img src="https://img.shields.io/badge/Status-In_Progress-orange?style=for-the-badge" alt="In Progress"/>
</p>

<p align="center">
  <strong>Automatiser • Tester • Intégrer • Déployer</strong>
</p>

---

## 🎯 Présentation

Ce dossier est consacré à l'apprentissage pratique de **GitHub Actions**, un outil puissant permettant d'automatiser les workflows de développement logiciel.

L'objectif est de comprendre et de mettre en pratique les concepts de **CI/CD (Continuous Integration / Continuous Delivery)** à travers des projets progressifs.

Chaque exercice est organisé pour développer des compétences concrètes en automatisation et en DevOps.

## 📚 Objectifs d'apprentissage

- Comprendre le fonctionnement de GitHub Actions.
- Créer et configurer des workflows automatisés.
- Déclencher des workflows avec différents événements GitHub.
- Automatiser les tests et la validation du code.
- Mettre en place une pipeline CI/CD.
- Découvrir le déploiement automatisé des applications.

## 🛠️ Technologies utilisées

| Technologie | Utilisation |
|---|---|
| Git & GitHub | Gestion du code source |
| GitHub Actions | Automatisation des workflows |
| YAML | Configuration des workflows |
| Node.js | Environnement d'exécution |
| React | Application de test |
| npm | Gestion des dépendances |

## 📂 Organisation du dossier

```text
01-github-actions/
│
├── react-test/
│   ├── public/
│   ├── src/
│   ├── package.json
│   └── vite.config.js
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
└── README.md
```

## 🚀 Travaux pratiques

| N° | Projet | Description | Statut |
|---|---|---|---|
| 01 | React Test | Application React avec Vite pour les tests CI | 🟡 En cours |
| 02 | First Workflow | Création du premier workflow GitHub Actions | ⬜ À faire |
| 03 | CI Pipeline | Automatisation des tests et du build | ⬜ À faire |
| 04 | CD Pipeline | Automatisation du déploiement | ⬜ À faire |

## ⚡ Exemple de workflow

Un workflow GitHub Actions est généralement stocké dans :

`.github/workflows/`

Exemple de pipeline CI pour un projet React :

```yaml
name: React CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 24

      - name: Install dependencies
        run: npm ci
        working-directory: 01-github-actions/react-test

      - name: Build React application
        run: npm run build
        working-directory: 01-github-actions/react-test
```

## 📈 Progression

- [x] Création du repository DevOps.
- [x] Création du dossier GitHub Actions.
- [x] Création d'une application React de test.
- [ ] Premier workflow GitHub Actions.
- [ ] Automatisation du build.
- [ ] Pipeline CI complète.
- [ ] Déploiement automatisé.

## 🎓 Compétences développées

`CI/CD` `Workflow Automation` `GitHub Actions` `YAML` `Node.js` `React` `DevOps`

---

<p align="center">
  <strong>ISMAIL LEARNING LAB</strong><br/>
  Apprendre • Pratiquer • Construire • Progresser
</p>

<p align="center">
  <a href="https://github.com/Ismail-Learning-Lab">GitHub Organization</a>
</p>
alaouy ismail 