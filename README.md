# GameCheck

***It’s a French project and AI is being used srry...***

Bibliothèque de jeux commune, suivi de progression, social privé, statistiques et
synchronisation entre plusieurs joueurs via Tailscale.

GameCheck réunit les jeux d'un groupe sur un seul serveur privé : chaque jeu ajouté par
un profil apparaît chez les autres, tandis que la progression et le temps de jeu restent
individuels. Les discussions, l'activité et les réglages de confidentialité complètent
l'expérience.

Version actuelle : **0.3.0**

## Sommaire

- [Fonctionnalités](#fonctionnalités)
- [Technologies](#technologies)
- [Installation](#installation)
- [Première configuration](#première-configuration)
- [Compilation](#compilation)
- [Structure du projet](#structure-du-projet)
- [Données et confidentialité](#données-et-confidentialité)
- [Dépannage](#dépannage)
- [Limites assumées](#limites-assumées)
- [Licence](#licence)

## Fonctionnalités

### Bibliothèque commune
- **ADD GAME** : recherche par nom via l'API IGDB, sélection du jeu, récupération automatique
  du nom, de la couverture, de la bannière, de l'éditeur, de la date de sortie, des genres et
  de la page Steam.
- Ajout manuel disponible quand IGDB n'est pas configuré.
- Refus des doublons (un même jeu IGDB ne peut pas être ajouté deux fois).
- Une seule bibliothèque, partagée entre tous les profils du serveur.

### Progression individuelle
- Quatre statuts par profil : **Pas commencé**, **En cours**, **Terminé**, **Abandonné**.
- Chaque profil a son propre statut et son propre temps de jeu pour le même jeu.
- Quand un profil termine un jeu, son pseudo apparaît dans la progression du jeu.

### Profils, appairage et sécurité
- **Nombre de profils illimité**, chacun avec un nom personnalisable.
- Jeton d'accès aléatoire de 256 bits par profil, généré par le CSPRNG du système.
- Jetons stockés sous forme d'empreinte **SHA-256** dans la base du serveur ; seule la
  copie locale du propriétaire permet de les réafficher.
- Le propriétaire peut consulter, copier, renommer, régénérer, révoquer ou supprimer un
  profil. Son propre profil est protégé pour ne jamais interrompre sa session.
- Les autres PC n'ont qu'un **écran de connexion** (adresse du serveur + jeton) : aucune
  configuration serveur ne leur est demandée.
- Les identifiants IGDB et les jetons du serveur ne quittent jamais le PC serveur.

### Détection des sessions
- Surveillance des processus Windows toutes les 2 secondes (Rust / `sysinfo`).
- Classification **jeu / launcher / logiciel / processus secondaire** à partir du nom, du
  chemin, des processus parents et d'associations connues (Roblox, etc.).
- Reconnaissance par **dossier d'installation** en plus du nom de processus : `re9.exe`
  lancé depuis « Resident Evil Requiem » est associé au bon jeu.
- Liste d'applications ignorées (Discord, navigateurs, outils système…).
- Démarrage automatique du chronomètre, statut « En cours » et présence « En jeu ».
- À la fermeture : temps enregistré et question Windows **« Histoire terminée ? »**
  avec trois actions courtes : **Fini**, **Pas encore**, **Plus tard**.
- Anti-répétition : pas de question pour une session de moins d'une minute, dans les
  4 heures, ni pour un jeu déjà terminé.
- Jeu inconnu lancé assez longtemps : proposition **« Ajouter ce jeu ? »** avec recherche IGDB
  préremplie et association du processus détecté, ou mémorisation du refus.
- Les succès Steam ne sont **jamais** utilisés pour déterminer la fin d'une histoire.

### Social
- Onglet **Social** : profils publics, statuts **En ligne, Absent, Ne pas déranger,
  Invisible, En jeu**, jeu en cours.
- **Messagerie privée et de groupe** : historique persistant, non-lus, indicateur de
  lecture, réponses aux messages, suppression, gestion des membres et des rôles.
- **Flux d'activité** : ajouts de jeux, terminages, joueurs en jeu.
- **Pastille rouge** sur l'onglet Social en cas de message non lu (aucune notification
  Windows pour les événements sociaux).
- **Confidentialité** appliquée côté serveur : visibilité du profil, du statut, du jeu en
  cours, des messages, des invitations et du partage d'activité.
- Les conversations ne sont accessibles qu'à leurs membres.

### Statistiques
- Temps de jeu total, temps de la semaine, jeux les plus joués, jeux terminés, taille de la
  bibliothèque, historique des sessions et totaux séparés par profil.
- Calculées uniquement à partir des données réelles de GameCheck.

### Liste de souhaits
- Jeux repérés sur IGDB mais pas encore possédés, séparés de la bibliothèque.
- Ajout, retrait, et conversion en jeu de la bibliothèque en un clic.

### Ressources
- Liens utiles choisis par les utilisateurs (patchs officiels, mods, sauvegardes, guides,
  pages de jeux), stockés sur le serveur.
- Catégories, recherche, ouverture sécurisée dans le navigateur.
- Tout profil peut ajouter ; seul l'auteur ou le propriétaire peut modifier ou supprimer.

### Mon PC et compatibilité
- Détection du processeur, de la carte graphique, de la RAM, de Windows et du stockage,
  avec actualisation à la demande.
- Analyse de compatibilité par jeu à partir des prérequis saisis dans la fiche :
  **Compatible**, **Compatible avec limitations**, **Non recommandé**, **Informations insuffisantes**.
- Aucune estimation de FPS : un modèle non reconnu est signalé honnêtement.

### AAA SOLO
- Défilement cinématique par écran : une seule grande bannière 16:9 par ligne, centrée,
  jamais deux images à moitié visibles (molette, clavier, repères cliquables).
- Nom affiché sur l'image, dégradé pour la lisibilité, zoom discret au survol, statuts et
  temps de jeu de chaque profil.

### Autres
- Groupes personnalisables : création, renommage, suppression, ajout/retrait de jeux,
  réorganisation des jeux et des groupes.
- Fiche détaillée : bannière, informations, progression de chaque profil, compatibilité PC,
  boutons Steam et AnkerGames configurables.
- Recherche IGDB fluide : debounce 250 ms, annulation des requêtes dépassées, double cache
  (interface et serveur), affichage progressif, jaquettes différées, aperçu maître/détail,
  navigation clavier.
- **Vérification des mises à jour** : notification discrète au démarrage et vérification à la
  demande (Paramètres → À propos), avec lien vers la release GitHub. Aucune installation
  automatique.
- **Sauvegarde / restauration du serveur** réservées au propriétaire, avec vérification
  d'intégrité et copie de sécurité automatique avant restauration.

### Mode arrière-plan
- Fermer la fenêtre ne quitte plus GameCheck : l'application reste dans la zone de notification
  (menu **Ouvrir GameCheck / Quitter**).
- La WebView est détruite pour libérer la mémoire, puis recréée à la demande.
- Le scanner de sessions, le serveur et les notifications continuent de tourner : votre activité
  est suivie même interface fermée.
- **Démarrage avec Windows** en arrière-plan (`--minimized`), activé au premier lancement de la
  version installée et désactivable dans Paramètres → Général.

## Technologies

| Domaine | Choix |
|---|---|
| Backend | Rust (édition 2021, MSVC) |
| Application Windows | Tauri 2 |
| Interface | React 19 + TypeScript 5 |
| Styles | Tailwind CSS 3 |
| Base de données | SQLite (`rusqlite`, mode WAL) |
| API privée | Axum 0.8 + Tokio |
| Recherche de jeux | API IGDB (Twitch) |
| Réseau privé | Tailscale |
| Installateur | NSIS (Tauri 2) |

## Installation

### Depuis l'installateur

Exécutez `GameCheck_x.y.z_x64-setup.exe` (par exemple `GameCheck_0.3.0_x64-setup.exe`) :
- installation **pour l'utilisateur courant**, sans droits administrateur ;
- raccourci dans le menu Démarrer (dossier GameCheck) ;
- désinstallation propre via « Applications installées » de Windows ;
- les données utilisateur sont conservées lors des mises à jour.

Les installateurs sont prévus pour être publiés dans les **GitHub Releases** ; GameCheck
peut vous prévenir dans l'application lorsqu'une nouvelle version y est disponible.

### Prérequis pour compiler

- Windows 10 ou 11 (x64)
- [Rust](https://www.rust-lang.org/tools/install) avec la cible `stable-x86_64-pc-windows-msvc`
- [Node.js](https://nodejs.org/) 20 ou supérieur (npm inclus)
- Visual Studio 2022 Build Tools avec « Développement Desktop en C++ » (ou Visual Studio Community)
- WebView2 Runtime (préinstallé sur Windows 10/11 récents)

## Première configuration

### 1. Sur le PC serveur (le vôtre, propriétaire)
1. Cliquez sur le lien discret **« Configuration du serveur (développeur) »** en bas de l'écran de connexion.
2. Cliquez sur **Initialiser ce PC comme serveur** : GameCheck crée la base SQLite, démarre
   l'API sur le port **45821** et génère le jeton du profil propriétaire.
   Cette étape est refusée si une configuration avec des jetons existe déjà : votre session
   actuelle n'est jamais remplacée.
3. Renseignez les identifiants IGDB (facultatif) : Paramètres → IGDB.
4. Dans Paramètres → **Profils & Appairage**, créez un profil par personne, puis transmettez à
   chacune son jeton et l'**adresse du serveur** (`http://100.x.y.z:45821`).
5. Facultatif : Paramètres → Synchronisation → **Restriction d'adresse** pour limiter les
   connexions distantes à un appareil Tailscale.

### 2. Sur le PC de chaque autre profil
1. Saisissez l'**adresse du serveur** et votre **jeton d'accès**.
2. Cliquez sur **Tester et se connecter** : GameCheck vérifie le jeton avant d'enregistrer.
   Tailscale doit être connecté et le serveur ouvert.
3. Aucune configuration du serveur n'est demandée.

### 3. IGDB
1. Créez une application **Confidentiel** sur <https://dev.twitch.tv/console/apps>.
2. Copiez le **Client ID** et le **Client Secret** dans Paramètres → IGDB sur le PC serveur.
3. GameCheck vérifie les identifiants auprès de Twitch avant de les enregistrer.

## Compilation

```powershell
# Dépendances de l'interface
npm install

# Développement (interface Vite + application Tauri)
npm run dev

# Uniquement l'interface dans un navigateur (sans fonctions natives)
npm run dev:web

# Vérifications
npm run typecheck      # TypeScript
npm run test:rust      # tests Rust (cargo test)
npm run check          # typecheck + tests Rust

# Installateur Windows en Release
npm run build

# Build Tauri en mode debug
npm run build:debug
```

Résultat : `src-tauri/target/release/bundle/nsis/GameCheck_<version>_x64-setup.exe`.

Voir [docs/COMPILATION.md](docs/COMPILATION.md) et [docs/INSTALLATION.md](docs/INSTALLATION.md).

### Versions

Le numéro de version est partagé entre `package.json`, `src-tauri/tauri.conf.json` et
`src-tauri/Cargo.toml` :

```powershell
npm run version:set -- 0.3.1   # met à jour les trois fichiers
npm run version:check         # vérifie leur cohérence
```

## Structure du projet

```
GameCheck/
├─ src/                          # Interface React + TypeScript
│  ├─ components/
│  │  ├─ AaaSoloView.tsx         # Défilement cinématique par écran
│  │  ├─ AddGameModal.tsx        # Ajout IGDB / manuel
│  │  ├─ GameDetailModal.tsx     # Fiche détaillée + compatibilité
│  │  ├─ GroupsView.tsx          # Groupes personnalisables
│  │  ├─ IgdbSearchTab.tsx       # Recherche IGDB (cache, annulation, aperçu)
│  │  ├─ LibraryView.tsx         # Bibliothèque commune
│  │  ├─ MonPcView.tsx           # Configuration matérielle
│  │  ├─ Onboarding.tsx          # Connexion / configuration serveur
│  │  ├─ PrivacyForm.tsx         # Réglages de confidentialité
│  │  ├─ PromptModal.tsx         # Question de fin de session
│  │  ├─ RecentView.tsx          # Récemment joués
│  │  ├─ ResourcesView.tsx       # Ressources partagées
│  │  ├─ SettingsView.tsx        # Paramètres complets
│  │  ├─ Sidebar.tsx             # Navigation et profils
│  │  ├─ SocialView.tsx          # Profils, messages, activité
│  │  ├─ StatsView.tsx           # Statistiques personnelles
│  │  ├─ Toasts.tsx              # Notifications internes
│  │  ├─ ui.tsx                  # Composants communs
│  │  └─ WishlistView.tsx        # Liste de souhaits
│  ├─ lib/
│  │  ├─ api.ts                 # Client API typé
│  │  ├─ format.ts              # Formatage et statuts
│  │  └─ launch.ts              # Résolution des liens de lancement
│  ├─ App.tsx                   # Orchestration, synchronisation, événements
│  ├─ types.ts                  # Types partagés avec le backend
│  └─ index.css                 # Design system Tailwind
├─ src-tauri/                    # Backend Rust + Tauri
│  ├─ src/
│  │  ├─ api.rs                 # API privée Axum, authentification
│  │  ├─ backup.rs              # Sauvegarde / restauration (propriétaire)
│  │  ├─ compat.rs              # Analyse de compatibilité PC
│  │  ├─ config.rs              # Configuration locale, jetons, hachage
│  │  ├─ db.rs                  # SQLite, migration, progression, sessions
│  │  ├─ error.rs               # Erreurs applicatives et HTTP
│  │  ├─ game_detection.rs      # Classification des processus
│  │  ├─ hardware.rs            # Détection matérielle
│  │  ├─ igdb.rs                # Recherche IGDB + cache
│  │  ├─ lib.rs                 # Commandes Tauri et assemblage
│  │  ├─ main.rs                # Point d'entrée
│  │  ├─ models.rs              # Types partagés
│  │  ├─ resources.rs           # Ressources partagées
│  │  ├─ scanner.rs             # Sessions + notifications
│  │  ├─ server.rs              # Serveur loopback + Tailscale
│  │  ├─ social.rs              # Profils, messages, activité
│  │  ├─ state.rs               # État applicatif
│  │  ├─ stats.rs               # Statistiques
│  │  ├─ tailscale.rs           # Détection Tailscale
│  │  └─ wishlist.rs            # Liste de souhaits
│  ├─ capabilities/             # Autorisations Tauri minimales
│  ├─ icons/                    # Icônes application et installateur
│  ├─ tauri.conf.json           # Configuration Tauri / NSIS
│  └─ Cargo.toml
├─ scripts/set-version.mjs       # Synchronisation du numéro de version
├─ docs/                        # Installation, compilation, notes de version
├─ .github/workflows/           # Publication des installateurs
├─ CHANGELOG.md
└─ README.md
```

## Données et confidentialité

| Élément | Emplacement |
|---|---|
| Base SQLite | `%APPDATA%\com.gamecheck.app\gamecheck.db` (PC serveur) |
| Configuration locale | `%APPDATA%\com.gamecheck.app\config.json` |
| Sauvegardes serveur | `%APPDATA%\com.gamecheck.app\backups\` |
| Identifiants IGDB | uniquement dans `config.json` du PC serveur |
| Jetons en clair | copie locale du propriétaire (`config.json` du serveur) |
| Empreintes des jetons | table `profiles` de la base (SHA-256) |

- Rien de tout cela n'est versionné : `.gitignore` exclut `*.db`, `config.json`, `.env*`, etc.
- L'API n'est jamais exposée à Internet : elle n'écoute que la boucle locale et l'adresse
  Tailscale du serveur.
- Les conversations et les profils sont filtrés côté serveur selon l'authentification et la
  confidentialité.
- Le dossier de données peut être changé avec la variable d'environnement `GAMECHECK_DATA_DIR`.

## Dépannage

| Problème | Solution |
|---|---|
| « Serveur GameCheck injoignable » | Vérifier Tailscale sur les PC, que GameCheck est ouvert sur le serveur et que le port 45821 est identique. |
| « Cet appareil n'est pas autorisé » | Sur le serveur : Paramètres → Synchronisation → restriction d'adresse (ou laissez-la vide). |
| « Jeton d'accès invalide » | Le jeton a peut-être été révoqué ou régénéré : Paramètres → Profils & Appairage sur le serveur. |
| Témoin Tailscale absent | Installer Tailscale, se connecter au même tailnet, puis « Actualiser ». |
| Pare-feu Windows | Autoriser GameCheck pour les réseaux privés si Windows le demande. |
| IGDB refusé | Vérifier l'application Twitch de type « Confidentiel » et les deux identifiants. |
| Session non détectée | Vérifier le nom de processus dans la fiche du jeu (sans `.exe`), ou choisir le processus en cours. |
| Pas de notification Windows | Les notifications de l'application installée sont plus fiables qu'en développement ; vérifier les réglages Windows. |
| Mise à jour non détectée | Vérifier la release GitHub et `updateRepo` dans la configuration locale. |
| L'application reste ouverte après fermeture de la fenêtre | Normal : elle continue en arrière-plan. Utilisez **Quitter** dans le menu de l'icône de notification pour l'arrêter complètement. |

## Limites assumées

- Pas d'estimation de FPS : la compatibilité compare uniquement les modèles et la RAM saisis.
- Aucune URL AnkerGames n'est devinée : seuls les liens fournis sont utilisés.
- Les prérequis PC ne viennent pas d'IGDB : ils sont saisis dans la fiche du jeu.
- Détection basée sur les processus, pas sur les succès ou l'API des magasins.
- Le serveur est hébergé sur l'ordinateur du propriétaire ; les autres profils s'y connectent.
- La mise à jour n'est jamais installée automatiquement : vous téléchargez l'installateur.
- Le mode arrière-plan utilise une icône de notification (pas de service Windows).

## Licence

[MIT](LICENSE) © 2026 GameCheck.
