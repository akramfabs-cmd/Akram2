# FABS Import Manager V3 — modifications

## Ce qui a été ajouté
- Serveur Node.js / Express (`server.mjs`).
- Authentification avec session HTTP sécurisée, mot de passe haché avec bcrypt et limitation des tentatives de connexion.
- Compte administrateur initial défini par variables d'environnement.
- Création et désactivation des comptes utilisateurs depuis l'interface.
- Permissions par utilisateur sur les modules du menu.
- Stockage centralisé SQLite dans le volume persistant `data/`.
- Synchronisation de l'état de l'application avec le serveur au lieu de dépendre uniquement du navigateur.
- Connexion n8n via webhook côté serveur : le secret éventuel reste dans `.env` et n'est pas exposé au navigateur.
- Accès LibreChat par URL configurable, avec iframe si l'instance LibreChat autorise l'intégration et lien externe en secours.
- Dockerfile, Docker Compose et fichiers d'environnement.

## Variables d'environnement
Copier `.env.example` vers `.env`, puis remplacer impérativement :
- `SESSION_SECRET` : secret aléatoire long (au moins 32 caractères, recommandé 64).
- `ADMIN_USERNAME` et `ADMIN_PASSWORD` : identifiants du premier administrateur (mot de passe d'au moins 12 caractères).
- `N8N_WEBHOOK_BASE_URL` : URL de base n8n, généralement `https://votre-n8n/webhook`.
- `N8N_WEBHOOK_TOKEN` : secret facultatif partagé avec le workflow n8n.
- `LIBRECHAT_URL` : URL de l'interface web LibreChat.

Ne jamais publier `.env`, les mots de passe ou les tokens dans Git ou dans le navigateur.

## Démarrage avec Docker
1. Installer Docker Engine et le plugin Docker Compose sur le VPS.
2. Copier le dossier du projet sur le VPS.
3. `cp .env.example .env`
4. Modifier `.env` avec vos vraies valeurs.
5. `docker compose up -d --build`
6. Ouvrir `http://ADRESSE_DU_SERVEUR:3000`.

Les données SQLite et les sessions sont conservées dans le volume Docker `fabs_data`. Sauvegarder ce volume régulièrement.

## Configuration n8n
1. Créer un workflow avec un nœud **Webhook** en méthode POST.
2. Utiliser comme chemin le nom transmis par le champ « Nom du webhook » dans FABS (par exemple `fabs-assistant`).
3. Activer le workflow et renseigner dans `.env` `N8N_WEBHOOK_BASE_URL=https://votre-n8n/webhook`.
4. Si un secret est utilisé, configurer le workflow pour vérifier l'en-tête `X-FABS-TOKEN`, puis mettre la même valeur dans `N8N_WEBHOOK_TOKEN`.
5. Redémarrer : `docker compose up -d`.

FABS appelle `POST /api/n8n/:webhook` après authentification et relaie le webhook vers n8n. L'utilisateur connecté est transmis comme `fabsUser`.

## Configuration LibreChat
Définir `LIBRECHAT_URL=https://votre-instance-librechat` dans `.env`, puis redémarrer.
L'intégration utilise l'interface web LibreChat. Si votre déploiement refuse l'affichage dans une iframe (en-têtes de sécurité/CSP), le bouton « Ouvrir LibreChat » ouvre l'instance dans un nouvel onglet. L'authentification LibreChat reste gérée par LibreChat.

## Comptes et droits
- Le premier compte administrateur est créé au premier démarrage à partir de `ADMIN_USERNAME` et `ADMIN_PASSWORD`.
- L'administrateur crée les utilisateurs depuis **Gestion > Utilisateurs** et coche les modules autorisés.
- Un compte utilisateur ne voit que les modules qui lui sont attribués.
- Pour renforcer la sécurité en production, placer l'application derrière HTTPS avec un reverse proxy et régler `COOKIE_SECURE=true` et `TRUST_PROXY=1` selon votre infrastructure.

## Fichiers livrés
- `.dockerignore`
- `Dockerfile`
- `docker-compose.yml`
- `.env.example`
- `README-MODIFICATIONS.md`
- `index.html`
- `package.json`
- `package-lock.json`
- `server.mjs`
- `server.mjs.dockerignore` (fichier informatif ; Docker lit `.dockerignore` à la racine).

## Limites à connaître
- Les URL, tokens n8n et paramètres LibreChat ne peuvent pas être devinés : ils doivent être renseignés dans `.env`.
- La liaison LibreChat fournie ici est une intégration de son interface web, pas une API LibreChat personnalisée.
- Les permissions pilotent l'affichage des modules et les écritures de données générales ; pour un déploiement multi-société ou des restrictions ligne par ligne, il faudra définir des règles métier supplémentaires.
- `package-lock.json` contient les métadonnées racine initiales. Il sera complété par `npm install` lors de la construction Docker, car le registre npm n'était pas joignable depuis l'environnement de préparation.
