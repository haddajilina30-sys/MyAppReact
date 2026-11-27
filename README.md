# TP4 : Docker et Docker Compose

**Matière :** Introduction au DevOps
**Projet :** Application MERN (MongoDB, Express, React, Node.js)

## 1. Objectif du TP

Le but de ce TP est de mettre une application MERN dans des conteneurs Docker, puis de lancer tous les conteneurs ensemble avec Docker Compose.

L'application est composée de 3 parties :

- **client** : la partie visible (React), qui tourne sur le port 3000.
- **server** : l'API (Express / Node.js), qui tourne sur le port 9000.
- **mongodb** : la base de données (image officielle `mongo`).

## 2. Ce dont on a besoin

- Docker Desktop (qui contient aussi Docker Compose)
- Git

## 3. Ce que j'ai fait, étape par étape

### Étape 1 : Cloner le projet

J'ai téléchargé le code du projet avec cette commande :

    git clone https://github.com/wiem-kb/MyAppReact.git

Le projet contient deux dossiers : `Client` (React avec Vite) et `Server` (Express).

### Étape 2 : Créer le Dockerfile du serveur

J'ai créé le fichier `Server/Dockerfile`. Voici ce qu'il fait :

- il part de l'image `node:lts-alpine` (Node.js léger) ;
- il crée un dossier de travail `/app` ;
- il copie les fichiers `package*.json` puis installe les dépendances avec `npm install` ;
- il copie le reste du code ;
- il indique le port 9000 ;
- il définit la variable `MONGO_URI` (adresse de MongoDB) ;
- il démarre le serveur avec `npm start`.

J'ai aussi créé un fichier `.dockerignore` pour ne pas copier le dossier `node_modules` dans l'image.

### Étape 3 : Créer le Dockerfile du client

J'ai créé le fichier `Client/Dockerfile`. Il fait presque la même chose, avec en plus :

- `npm run build` : transforme le code React en fichiers prêts à être affichés (dossier `dist`, car le projet utilise Vite) ;
- installation de `serve`, un petit serveur web ;
- le port 3000, et le démarrage de `serve` pour afficher le dossier `dist`.

### Étape 4 : Construire les images

    docker build -t mern-server ./Server
    docker build -t mern-client ./Client

Une **image** est le modèle de l'application. Cette commande la fabrique à partir du Dockerfile.

*Remarque :* dans l'énoncé du TP, la commande du client était écrite avec `-t mern-server`. C'est une faute de frappe, j'ai utilisé `mern-client`.

### Étape 5 : Créer un réseau Docker

    docker network create mern-network

Ce réseau permet aux conteneurs de se parler entre eux en utilisant leur nom (par exemple, le serveur peut joindre la base avec le nom `mongodb`).

### Étape 6 : Lancer MongoDB

    docker run -d --name mongodb --network mern-network mongo

### Étape 7 : Lancer le serveur et le client

    docker run -d --name server --network mern-network -p 9000:9000 -e MONGO_URI=mongodb://mongodb:27017/mydb mern-server
    docker run -d --name client --network mern-network -p 3000:3000 mern-client

- `-p 9000:9000` ouvre le port pour y accéder depuis le navigateur.
- `-e MONGO_URI=...` donne au serveur l'adresse de la base de données.

Avec `docker ps`, j'ai vérifié que les 3 conteneurs sont bien démarrés. En ouvrant `http://localhost:3000`, l'application s'affiche.

### Étape 8 : Utiliser Docker Compose

Lancer 4 commandes à chaque fois est long. J'ai donc créé le fichier `docker-compose.yml` à la racine du projet. Il décrit :

- le service **mongodb** (image `mongo`) ;
- le service **server** (construit depuis `./Server`, port 9000, variable `MONGO_URI`, démarre après mongodb) ;
- le service **client** (construit depuis `./Client`, port 3000, démarre après server) ;
- le réseau **mern-network** de type `bridge`.

Avant de passer à Compose, j'ai supprimé les conteneurs créés à la main :

    docker rm -f client server mongodb
    docker network rm mern-network

## 4. Comment lancer l'application

Depuis la racine du projet :

    docker compose up --build

Puis ouvrir dans le navigateur :

- Client : http://localhost:3000
- API : http://localhost:9000 (le message "Cannot GET /" est normal, l'API n'a pas de page d'accueil)

Pour tout arrêter :

    docker compose down

## 5. Résultat

Les 3 conteneurs (`mongodb`, `server`, `client`) démarrent correctement. Dans les logs, on voit :

- MongoDB : `Waiting for connections`
- Server : `Server running on port 9000`
- Client : `Accepting connections at http://localhost:3000`

La page du client affiche le message "API is running", ce qui montre que le client communique bien avec le serveur.

## 6. Captures d'écran

### Les conteneurs en cours d'exécution (docker ps)

![docker ps](captures/docker-ps.png)

### L'application dans le navigateur (http://localhost:3000)

![application](captures/app.png)


## 7. Ce que j'ai appris

- Un **Dockerfile** décrit comment fabriquer une image.
- Un **conteneur** est une image en cours d'exécution.
- Un **réseau Docker** permet aux conteneurs de communiquer par leur nom.
- **Docker Compose** permet de lancer toute l'application avec une seule commande.
