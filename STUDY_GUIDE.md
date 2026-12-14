# Fiche de préparation à la soutenance — Mini-projet DevOps

Cette fiche explique les choix du projet. Comprendre les idées et savoir les montrer dans le dépôt est plus important que réciter les définitions.

## 1. Le projet en une phrase

Nous partons d'une application Flask qui gère des contacts dans un fichier CSV. Nous ajoutons Docker pour l'exécuter dans un conteneur, puis GitHub Actions pour automatiser la construction, les tests, la publication de l'image et une vérification de déploiement.

## 2. Les notions indispensables

### DevOps
Une manière de rapprocher le développement (Dev) et l'exploitation (Ops), en automatisant et fiabilisant la livraison et l'exécution du logiciel.

### CI — Continuous Integration
À chaque changement de code, le système récupère le code et exécute automatiquement des vérifications, notamment les tests.

### CD — Continuous Delivery / Deployment
Automatiser la préparation de la livraison ou le déploiement. Dans notre workflow, le job Deploy démarre le conteneur sur le runner GitHub et vérifie son fonctionnement.

### Pipeline
Une suite d'étapes automatisées. Ici : Build, Test, Deploy.

### Git commit
Un instantané enregistré de changements dans le dépôt Git, accompagné d'un message qui explique le changement.

### Docker
Une plateforme permettant de construire et d'exécuter des applications dans des conteneurs.

### Image Docker
Le modèle empaqueté qui contient l'application, son environnement et ses dépendances. Une image sert à créer des conteneurs.

### Conteneur
Une instance en cours d'exécution créée à partir d'une image.

### Dockerfile
Le fichier d'instructions utilisé par Docker pour construire l'image.

### Volume Docker
Un espace de stockage géré par Docker, indépendant du cycle de vie du conteneur. Il permet de conserver les données quand on supprime et recrée le conteneur.

### Bind mount vs volume
Un bind mount relie un chemin précis de l'hôte au conteneur. Un volume Docker est géré par Docker. Dans ce projet, nous utilisons un volume nommé `contacts-data`.

### Flask
Un micro-framework Python utilisé pour créer l'application web et ses routes HTTP.

### Pytest
Un outil Python qui découvre et exécute les fonctions de test, ici les quatre tests fournis.

### CI/CD workflow
Le fichier `.github/workflows/ci-cd.yml` décrit les événements déclencheurs, les jobs et leurs étapes.

### Runner
La machine (ici une machine virtuelle Ubuntu fournie par GitHub) qui exécute les jobs GitHub Actions.

### GHCR
GitHub Container Registry : le registre dans lequel nous publions et stockons les images Docker.

### GITHUB_TOKEN
Un jeton temporaire fourni automatiquement à un workflow GitHub Actions. Ici, il permet de s'authentifier auprès de GHCR. La permission `packages: write` autorise la publication.

### `needs`
Une propriété GitHub Actions qui impose qu'un job attende la réussite d'un autre job.

### `localhost:5000`
Le port 5000 de la machine qui exécute Docker. `-p 5000:5000` relie le port 5000 de l'hôte au port 5000 du conteneur.

## 3. Comprendre les fichiers ajoutés

### Dockerfile

- `FROM python:3.12-slim` : image de base Python légère.
- `WORKDIR /app` : définit le dossier de travail dans le conteneur.
- `ENV CONTACTS_CSV=/data/contacts.csv` : indique à l'application où lire et écrire les données.
- `COPY requirements.txt .` : copie les dépendances.
- `RUN pip install ...` : installe les dépendances.
- `RUN mkdir ...` : crée le dossier de données et un utilisateur non privilégié.
- `COPY app.py .` : copie l'application.
- `USER appuser` : exécute l'application avec cet utilisateur.
- `EXPOSE 5000` : documente le port utilisé par l'application.
- `CMD [...]` : commande lancée au démarrage du conteneur.

### `.dockerignore`

Indique les fichiers inutiles à envoyer au contexte de construction Docker, comme `.git`, les caches Python et l'environnement virtuel.

### Modification de `app.py`

La ligne `CONTACTS_CSV` permet de configurer le chemin du CSV avec une variable d'environnement. Sans variable, l'application continue d'utiliser `contacts.csv`, comme avant. Dans Docker, le chemin devient `/data/contacts.csv`.

### `ci-cd.yml`

- `on: push` sur `main` : déclenche le pipeline après un push sur la branche principale.
- `permissions` : donne les droits nécessaires au workflow.
- `build` : construit et publie l'image dans GHCR.
- `test` : installe Python et les dépendances, puis lance Pytest.
- `deploy` : télécharge l'image publiée, démarre un conteneur, vérifie la page et teste que le CSV survit à la recréation du conteneur.
- `needs: build` et `needs: [build, test]` : imposent l'ordre des jobs.

## 4. Questions probables de l'enseignante

### Q1. Pourquoi utiliser Docker ?
Pour avoir un environnement d'exécution reproductible, avec l'application et ses dépendances, et éviter les différences entre machines.

### Q2. Quelle est la différence entre une image et un conteneur ?
L'image est le modèle ; le conteneur est l'instance créée à partir de ce modèle.

### Q3. Pourquoi un volume ?
Les données écrites uniquement dans le système de fichiers du conteneur risquent d'être perdues quand le conteneur est supprimé. Le volume conserve les données indépendamment du conteneur.

### Q4. Pourquoi le fichier CSV est-il dans `/data` dans Docker ?
Parce que `/data` est le point de montage du volume nommé `contacts-data`. L'application lit et écrit donc dans le volume persistant.

### Q5. Pourquoi modifier `app.py` ?
Pour rendre le chemin du CSV configurable par variable d'environnement, sans imposer un chemin Docker à l'exécution locale.

### Q6. À quoi sert Pytest ?
À exécuter automatiquement les tests qui vérifient la lecture, l'ajout, le refus d'un formulaire incomplet et la suppression d'un contact.

### Q7. Que fait le pipeline ?
Il construit et publie l'image, exécute les tests, puis télécharge et démarre l'image pour vérifier le fonctionnement et la persistance.

### Q8. Pourquoi utiliser GHCR ?
Pour stocker les images Docker et permettre au job Deploy de récupérer l'image construite.

### Q9. Qu'est-ce qu'un runner ?
La machine qui exécute les instructions du workflow. Ici, `ubuntu-latest` désigne un runner hébergé par GitHub.

### Q10. Pourquoi `needs` ?
Pour garantir que Test commence après Build, et que Deploy ne commence qu'après la réussite de Build et Test.

### Q11. Est-ce un déploiement permanent ?
Non. Le job vérifie le déploiement sur un runner GitHub temporaire. Pour un service accessible en permanence, il faudrait déployer sur un serveur ou une machine hôte persistante.

### Q12. Comment vérifier la persistance ?
Ajouter un contact, supprimer le conteneur, en recréer un en montant le même volume, puis vérifier que le contact existe toujours.

## 5. Commandes à connaître

```bash
pytest -v
docker build -t annuaire-contacts:local .
docker images
docker volume create contacts-data
docker run -d --name contacts-app -p 5000:5000 -v contacts-data:/data annuaire-contacts:local
docker ps
docker logs contacts-app
docker rm -f contacts-app
docker volume ls
```

## 6. Ce qu'il faut savoir expliquer sans hésiter

1. Le rôle de Dockerfile, image, conteneur et volume.
2. Pourquoi le CSV doit être persistant.
3. Les trois jobs du pipeline et leur ordre.
4. La différence entre GitHub Actions et GHCR.
5. Ce que vérifient les quatre tests fournis.
6. La limite du déploiement sur un runner temporaire.

## 7. Règle pour le rapport et la soutenance

Ne prétends pas qu'une étape a réussi avant de l'avoir exécutée. Ajoute les captures réelles, complète les difficultés réellement rencontrées et sois capable de montrer le fichier ou la commande qui prouve chaque affirmation.
