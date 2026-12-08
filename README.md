# EduMeet

Application backend dédiée à la gestion d'événements étudiants, développée dans le cadre d'un projet académique de Mastère à l'ESGI.

## Présentation

EduMeet est un projet orienté backend dont l'objectif est de fournir les services nécessaires à une application d'événements étudiants.

## Stack technique

- Go
- Fiber
- Redis
- JWT pour l'authentification
- Prometheus pour la supervision

## Démarrage et commandes utiles

Les commandes ci-dessous sont celles prévues par le projet. Elles doivent être exécutées depuis le répertoire du backend lorsque cela est indiqué.

### Génération du code de schéma

Après une modification du schéma, générer le code associé :

```bash
go generate ./ent
```

### Lancer le serveur

```bash
go run .
```

### Exécuter les migrations

```bash
go run . -mode=migrate
```

### Charger les fixtures

```bash
go run . -mode=fixture
```

### Développement avec rechargement automatique

```bash
cd server && air
```

## À propos

Projet académique réalisé en équipe dans le cadre du Mastère à l'ESGI. Le dépôt est présenté comme un travail d'apprentissage et de conception backend ; aucune instance publique de démonstration n'est actuellement annoncée.
