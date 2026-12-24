
# Docker

## 1. Introduction

Docker est une plateforme de conteneurisation permettant
de développer, déployer et exécuter des applications
dans des environnements isolés et reproductibles.

## 2. Concepts fondamentaux

- Image : modèle contenant l'application et ses dépendances.
- Container : instance d'exécution d'une image Docker.
- Dockerfile : fichier contenant les instructions de
  construction d'une image.
- Docker Hub : registre permettant de stocker et partager
  des images Docker.
- Docker Compose : outil permettant de gérer des
  applications composées de plusieurs conteneurs.

## 3. Commandes principales

| Commande | Description |
| --- | --- |
| `docker --version` | Vérifier la version de Docker |
| `docker pull nginx` | Télécharger une image |
| `docker images` | Lister les images locales |
| `docker ps` | Lister les conteneurs actifs |
| `docker ps -a` | Lister tous les conteneurs |
| `docker stop web` | Arrêter un conteneur |
| `docker rm web` | Supprimer un conteneur arrêté |

## 4. Exemple pratique

Démarrer un serveur web Nginx dans un conteneur :

```bash
docker run -d --name web -p 8080:80 nginx
```

Le serveur est accessible depuis :

http://localhost:8080

## 5. Avantages dans un environnement DevOps

- Standardisation des environnements.
- Portabilité des applications.
- Isolation des services.
- Simplification des déploiements.
- Intégration avec les pipelines CI/CD.

## 6. Bonnes pratiques

- Utiliser des images officielles et fiables.
- Éviter les images inutilement volumineuses.
- Ne pas stocker de secrets dans les images.
- Utiliser des versions d'images explicites.
- Analyser régulièrement les vulnérabilités.

## Auteur

Walid Ennaciri

