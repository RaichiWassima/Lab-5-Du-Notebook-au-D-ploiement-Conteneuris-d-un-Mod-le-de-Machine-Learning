# Lab 5 – Du Notebook au Déploiement Conteneurisé d’un Modèle de Machine Learning

## Université Chouaib Doukkali  
**École Nationale des Sciences Appliquées d’El Jadida**  
Département Télécommunications, Réseaux et Informatique  
Module : **MLOps**  

**Filière :** SDIA  
**Niveau :** 2ème Année  
**Année Universitaire :** 2025/2026  

**Réalisé par :** Wassima RAICHI  

---

## Objectif du Lab

Ce lab a pour objectif de transformer un modèle de Machine Learning développé en notebook en une **API de prédiction déployable**, reproductible et orchestrée à l’aide de **Docker** et **Docker Compose**, dans une démarche MLOps complète.

---

## Contenu du Lab

### Étape 1 : Vérifier l’installation de Docker  
Vérification de la version de Docker et du bon fonctionnement du démon Docker afin de garantir un environnement prêt pour la conteneurisation.

### Étape 2 : Lancer un serveur Nginx dans un conteneur  
Déploiement d’un service Nginx simple pour valider le fonctionnement de Docker et le mapping des ports entre l’hôte et le conteneur.

### Étape 3 : Ouvrir un shell Linux isolé dans un conteneur  
Utilisation d’un conteneur Ubuntu interactif pour démontrer l’isolation des conteneurs et leur caractère éphémère.

### Étape 5 : Conteneuriser l’API churn  
Préparation de l’API churn du projet `mlops-lab-01`, vérification de son exécution locale et définition explicite des dépendances via `requirements.txt`.

### Étape 7 : Créer un Dockerfile pour l’API churn  
Création d’un Dockerfile décrivant l’environnement d’exécution de l’API FastAPI de manière reproductible.

### Étape 8 : Préparer un modèle actif avant la construction de l’image  
Vérification de la présence d’un modèle entraîné valide et mise à jour du fichier `registry/current_model.txt` afin de garantir l’utilisation du bon modèle lors du déploiement.

### Étape 9 : Construire l’image Docker  
Construction de l’image Docker `churn-api:latest` contenant le code, les dépendances et le modèle de Machine Learning actif.

### Étape 10 : Lancer l’API churn dans un conteneur  
Déploiement de l’API sous forme de conteneur Docker et validation de son fonctionnement via les endpoints `/health` et `/openapi.json`.

### Étape 11 : Vérifier les logs générés dans le conteneur  
Inspection des logs applicatifs afin de vérifier la traçabilité des prédictions et le bon fonctionnement du système de logging.

### Étape 12 : Orchestration locale avec Docker Compose  
Mise en place d’un fichier `docker-compose.yml` pour orchestrer et simplifier le déploiement local de l’API churn.

### Étape 13 : Démarrer l’API via Docker Compose  
Lancement centralisé de l’API via Docker Compose et validation de l’accessibilité des endpoints.

### Étape 14 : Lancer les services en arrière-plan et observer les logs  
Exécution des services en mode détaché et supervision du fonctionnement de l’API via les logs en temps réel.

### Étape 15 : Intégration avec Git et DVC  
Intégration de Docker Compose dans une démarche MLOps globale combinant :
- **Git** pour le versionnement du code
- **DVC** pour le versionnement des données et modèles
- **Docker / Docker Compose** pour le déploiement reproductible de l’API

---

## Résultat final

À l’issue de ce lab, le projet dispose :
- d’une **API de prédiction churn conteneurisée**,
- d’un **déploiement local reproductible**,
- d’une **architecture MLOps cohérente de bout en bout**, prête à être étendue vers un déploiement cloud ou CI/CD.

---
