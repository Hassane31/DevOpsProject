# Mini-projet DevOps — Annuaire de contacts

**Université Oran 1 — FSEA — M1 SI — DevOps (2026–2027)**

## 1. Présentation

Ce projet industrialise une application web de gestion d'un annuaire de contacts développée avec Python et Flask. Les contacts sont stockés dans un fichier CSV et les tests automatisés sont exécutés avec Pytest.

L'objectif est d'automatiser les étapes Build, Test, Package et Deploy avec Docker et GitHub Actions.

## 2. Membres de l'équipe

- Nom et prénom : À compléter
- Binôme / trinôme : À compléter si applicable

## 3. Technologies

- Python 3.12
- Flask
- Pytest
- Docker
- GitHub Actions
- GitHub Container Registry (GHCR)

## 4. Structure du dépôt

```text
.
├── app.py
├── contacts.csv
├── requirements.txt
├── test_app.py
├── Dockerfile
├── .dockerignore
├── README.md
└── .github/
    └── workflows/
        └── ci-cd.yml
```

## 5. Exécution et tests en local

Créer un environnement virtuel et installer les dépendances :

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pytest -v
```

Lancer l'application :

```bash
python app.py
```

Ouvrir http://localhost:5000.

## 6. Containerisation avec Docker

Construire l'image :

```bash
docker build -t annuaire-contacts:local .
```

Créer un volume Docker pour conserver les données :

```bash
docker volume create contacts-data
```

Lancer le conteneur :

```bash
docker run -d --name contacts-app -p 5000:5000 -v contacts-data:/data annuaire-contacts:local
```

Ouvrir http://localhost:5000 et ajouter un contact de test.

Vérifier les logs :

```bash
docker logs contacts-app
```

Tester la persistance : supprimer le conteneur sans supprimer le volume, puis en recréer un avec le même volume :

```bash
docker rm -f contacts-app
docker run -d --name contacts-app -p 5000:5000 -v contacts-data:/data annuaire-contacts:local
```

Le contact ajouté doit toujours être visible sur http://localhost:5000.

Nettoyage après le test :

```bash
docker rm -f contacts-app
docker volume rm contacts-data
```

**Important :** ne supprimez le volume qu'après avoir terminé le test de persistance. Le volume contient les données CSV.

## 7. Pipeline CI/CD GitHub Actions

Le workflow se trouve dans `.github/workflows/ci-cd.yml`.

Il se déclenche lors d'un push sur la branche `main` et comporte trois jobs séquentiels :

1. **Build** : construit l'image Docker et la publie dans GHCR avec les tags `latest` et le SHA du commit.
2. **Test** : installe les dépendances Python et exécute `pytest -v`.
3. **Deploy** : récupère l'image publiée, démarre le conteneur avec un volume Docker, vérifie la page web et vérifie la persistance du CSV après recréation du conteneur.

Le workflow utilise `GITHUB_TOKEN` fourni automatiquement par GitHub Actions. La permission `packages: write` autorise la publication dans GHCR.

L'étape Deploy de ce mini-projet démarre et vérifie le conteneur sur le runner GitHub pendant l'exécution du job. Le runner hébergé est temporaire : ce n'est pas un serveur de production permanent accessible après la fin du job.

## 8. Difficultés rencontrées et solutions

À compléter avec les difficultés réellement rencontrées pendant l'exécution, par exemple :

- Persistance du fichier CSV : utilisation d'un volume Docker monté sur `/data`.
- Chemin du fichier CSV : configuration via la variable d'environnement `CONTACTS_CSV`.
- Authentification au registre : utilisation du `GITHUB_TOKEN` et de la permission `packages: write`.
- Ordre des étapes : utilisation de `needs` pour exécuter Test après Build et Deploy après les deux jobs.

## 9. Preuves à ajouter avant le dépôt sur Elearn

- Capture du dépôt GitHub et de son historique de commits.
- Capture des trois jobs Build, Test et Deploy réussis.
- Capture de l'image publiée dans GitHub Packages / GHCR.
- Capture de l'application accessible sur `localhost:5000`.
- Preuve de persistance d'un contact après suppression et recréation du conteneur.

## 10. Lien du dépôt

À compléter : `https://github.com/USERNAME/REPOSITORY`
