# GameCheck

***It’s a French project and AI is being used srry...***

Bibliothèque de jeux commune à deux joueurs, avec suivi de progression, temps de jeu,
détection automatique des sessions Windows et synchronisation privée via Tailscale.

L0ckG3ar, Silv_05 et tous les profils que vous créez partagent une seule bibliothèque :
chaque jeu ajouté par l'un apparaît chez les autres, tandis que la progression et le temps
de jeu restent individuels.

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
- **ADD GAME** : recherche par nom via l'API IGDB, sélection du jeu, récupération automatique du
  nom, de la couverture, de la bannière, de l'éditeur, de la date de sortie, des genres et de la page Steam.
- Ajout manuel disponible quand IGDB n'est pas configuré.
- Refus des doublons (un même jeu IGDB ne peut être ajouté deux fois).
- Une seule bibliothèque, synchronisée entre les deux ordinateurs.

### Progression individuelle
- Quatre statuts par profil : **Pas commencé**, **En cours**, **Terminé**, **Abandonné**.
- Chaque profil a son propre statut et son propre temps de jeu pour le même jeu.
- Temps de jeu individuel cumulé, date de dernière session et date de terminage.
- Quand un profil termine un jeu, son pseudo apparaît dans la progression du jeu.

### Profils et appairage
- **Nombre de profils illimité**, chacun avec un nom personnalisable.
- À chaque création : jeton d'accès aléatoire de 256 bits, généré par le CSPRNG du système.
- Les jetons sont stockés sous forme d'empreinte **SHA-256** dans la base du serveur
  (seule la copie de sauvegarde locale du propriétaire permet de les réafficher).
- Le propriétaire peut consulter, copier, renommer, régénérer et révoquer les jetons.
- Le jeton du profil propriétaire est protégé : il ne peut pas être révoqué depuis
  l'application, pour ne jamais déconnecter la session en cours.
- Les autres PC n'ont qu'un **écran de connexion** : adresse du serveur + jeton personnel.
  Aucune configuration serveur ne leur est demandée.
- Les identifiants et secrets du serveur (IGDB, jetons) restent sur le PC serveur et ne
  sont jamais exposés aux clients.

### Détection des sessions
- Surveillance des processus Windows toutes les 2 secondes (Rust / `sysinfo`).
- Démarrage automatique du chronomètre, passage en « En cours » et affichage « En jeu » dans le profil.
- À la fermeture : arrêt du chrono, enregistrement du temps et notification Windows
  « As-tu terminé l'histoire de [jeu] ? » avec trois actions :
  - **Oui, terminé** → statut Terminé ;
  - **Non, pas encore** → rappel après 4 h ;
  - **Me demander plus tard** → rappel après 24 h.
- Aucune notification pour une session de moins d'une minute, aucun rappel dans les 4 h,
  et jamais de question pour un jeu déjà terminé.
- Les succès Steam ne sont **jamais** utilisés pour déterminer la fin d'une histoire.

### Groupes
- Créer, renommer, supprimer des groupes.
- Ajouter ou retirer des jeux, réorganiser les jeux et les groupes.
- Groupes d'exemple créés une seule fois à l'installation : Multijoueur, Jeux indépendants,
  À terminer, Favoris.

### AAA SOLO
- Affichage vertical : **une seule grande bannière 16:9 par ligne** (jamais une grille).
- Nom du jeu sur l'image, dégradé sombre pour la lisibilité, zoom discret au survol.
- Statuts et temps de jeu des deux joueurs, ouverture de la fiche au clic.

### Fiche détaillée
- Bannière, nom, éditeur, développeur, date de sortie, genres, plateformes, description.
- Progression et temps de jeu de L0ckG3ar et de Silv_05.
- Compatibilité PC : Processeur, Carte graphique, RAM, Système d'exploitation et espace disque
  comparés aux prérequis **saisis pour le jeu** (IGDB ne fournit pas les prérequis matériels).
- Boutons **Ouvrir dans Steam** et **Ouvrir dans AnkerGames** (liens configurables, aucune URL inventée).

### Recherche IGDB fluide
- Debounce de 250 ms et annulation des requêtes dépassées (aucun résultat périmé affiché).
- Double cache : mémoire côté interface et cache serveur (5 min par recherche, 30 min par fiche).
- Affichage progressif des résultats par petits lots, jaquettes chargées à la demande.
- Composants mémoïsés et mises à jour non urgentes (`startTransition`) pour ne jamais
  bloquer la saisie.

### Social
- Onglet **Social** : profils publics, statuts (En ligne, Absent, Ne pas déranger, Invisible, En jeu),
  messagerie privée et de groupe, historique, non-lus, indicateur de lecture, réponses et suppression.
- Gestion des membres et du rôle des responsables de groupe.
- Flux d'activité et pastille rouge discrète sur l'onglet en cas de message non lu (jamais de notification Windows).
- Paramètres de confidentialité : profil, statut, jeu en cours, messages, invitations, activité.

### Statistiques et liste de souhaits
- Statistiques personnelles calculées depuis les sessions réelles : temps total, semaine, jeux les plus joués,
  terminés, historique. Les profils restent séparés.
- Liste de souhaits indépendante de la bibliothèque, avec conversion en jeu possédé.

### Mon PC
- Détection matérielle (processeur, carte graphique, RAM, Windows, stockage) et actualisation à la demande.
- Analyse de compatibilité par jeu avec les quatre verdicts demandés, sans estimation de FPS.

### Sauvegarde du serveur
- Export/restauration réservés au propriétaire, avec vérification d'intégrité, copie de sécurité avant
  restauration et refus si votre profil propriétaire n'est pas présent dans la sauvegarde.

### Synchronisation privée
- API Rust (Axum) hébergée sur le PC serveur (celui du propriétaire) ; les autres profils s'y connectent via Tailscale.
- Écoute uniquement sur `127.0.0.1` et sur l'adresse Tailscale du serveur (jamais `0.0.0.0`).
- Un jeton par profil, vérifié par empreinte ; jeton propriétaire accepté uniquement depuis son propre PC.
- Restriction d'adresse Tailscale optionnelle pour les profils distants.
- Mise à jour en temps réel des statuts en ligne / en jeu / hors ligne.
- **Aucun partage du fichier SQLite sur le réseau** : tout passe par l'API.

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

Exécutez `GameCheck_x.y.z_x64-setup.exe` (par exemple `GameCheck_0.1.7_x64-setup.exe`) :
- installation **pour l'utilisateur courant**, sans droits administrateur ;
- raccourci dans le menu Démarrer (dossier GameCheck) ;
- désinstallation propre via « Applications installées » de Windows ;
- les données utilisateur (base et configuration) sont conservées lors des mises à jour.

Les installateurs sont aussi prévus pour être publiés dans les **GitHub Releases**.

### Prérequis pour compiler

- Windows 10 ou 11 (x64)
- [Rust](https://www.rust-lang.org/tools/install) avec la cible `stable-x86_64-pc-windows-msvc`
- [Node.js](https://nodejs.org/) 20 ou supérieur (npm inclus)
- Visual Studio 2022 Build Tools avec « Développement Desktop en C++ » (ou Visual Studio Community)
- WebView2 Runtime (préinstallé sur Windows 10/11 récents ; Tauri peut aussi le déployer)

## Première configuration

L'écran de connexion démarre au premier lancement.

### 1. Sur le PC serveur (le vôtre, propriétaire)
1. Cliquez sur le lien discret **« Configuration du serveur (développeur) »** en bas de l'écran.
2. Cliquez sur **Initialiser ce PC comme serveur** : GameCheck crée la base SQLite, démarre
   l'API sur le port **45821** et génère le jeton du profil propriétaire.
   Cette étape est refusée si une configuration avec des jetons existe déjà : votre session
   actuelle n'est jamais remplacée.
3. Renseignez les identifiants IGDB (facultatif) : Paramètres → IGDB.
4. Dans Paramètres → **Profils & Appairage**, créez un profil pour chaque personne
   (par exemple « Silv_05 », « Invité »), puis transmettez à chacune son jeton de façon privée
   avec l'**adresse du serveur** (`http://100.x.y.z:45821`).
5. Si besoin, restreignez les connexions distantes à un appareil Tailscale dans
   Paramètres → Synchronisation.

### 2. Sur le PC de chaque autre profil
1. Saisissez l'**adresse du serveur** et votre **jeton d'accès**.
2. Cliquez sur **Tester et se connecter** : GameCheck vérifie le jeton auprès du serveur avant
   d'enregistrer quoi que ce soit. Tailscale doit être connecté et le serveur ouvert.
3. Aucune configuration du serveur n'est demandée : l'écran de connexion suffit.

### 3. IGDB
1. Créer une application **Confidentiel** sur <https://dev.twitch.tv/console/apps>.
2. Copier le **Client ID** et le **Client Secret** dans Paramètres → IGDB sur le PC serveur.
3. GameCheck vérifie les identifiants auprès de Twitch avant de les enregistrer.

### 4. Détection des jeux
Dans la fiche d'un jeu (onglet « Fiche & réglages »), renseignez le nom du processus exécutable
sans `.exe` (ex. `eldenring` pour `EldenRing.exe`) ou choisissez un processus en cours.
Le nom généré automatiquement à partir du titre peut ne pas correspondre à l'exécutable réel.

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

# Installateur Windows en Release
npm run build
```

Résultat : `src-tauri/target/release/bundle/nsis/GameCheck_<version>_x64-setup.exe`.

Voir [docs/COMPILATION.md](docs/COMPILATION.md) pour les détails et
[docs/INSTALLATION.md](docs/INSTALLATION.md) pour la configuration des deux ordinateurs.

### Versions

Le numéro de version est partagé entre `package.json`, `src-tauri/tauri.conf.json` et
`src-tauri/Cargo.toml` :

```powershell
npm run version:set -- 0.2.0   # met à jour les trois fichiers
npm run version:check         # vérifie leur cohérence
```

## Structure du projet

```
GameCheck/
├─ src/                     # Interface React + TypeScript
│  ├─ components/           # Vues et composants (bibliothèque, AAA, groupes, fiche…)
│  ├─ lib/                  # Client API, formatage, résolution des liens
│  ├─ App.tsx               # Orchestration, synchronisation et événements
│  ├─ types.ts              # Types partagés avec le backend
│  └─ index.css             # Design system Tailwind
├─ src-tauri/               # Backend Rust + Tauri
│  ├─ src/
│  │  ├─ api.rs             # API privée Axum, authentification par jeton
│  │  ├─ db.rs              # SQLite, progression, sessions, groupes
│  │  ├─ igdb.rs            # Recherche IGDB (Twitch)
│  │  ├─ tailscale.rs       # Détection de Tailscale
│  │  ├─ scanner.rs         # Détection des sessions + notifications
│  │  ├─ compat.rs           # Analyse de compatibilité PC
│  │  ├─ server.rs          # Cycle de vie du serveur (loopback + Tailscale)
│  │  ├─ config.rs          # Configuration locale
│  │  └─ lib.rs             # Commandes Tauri et assemblage
│  ├─ capabilities/         # Autorisations Tauri minimales
│  ├─ icons/                # Icônes de l'application et de l'installateur
│  ├─ tauri.conf.json       # Configuration Tauri / NSIS
│  └─ Cargo.toml
├─ scripts/set-version.mjs  # Synchronisation du numéro de version
├─ docs/                    # Installation et compilation détaillées
├─ .github/workflows/       # Publication automatique des installateurs
├─ CHANGELOG.md
└─ README.md
```

## Données et confidentialité

| Élément | Emplacement |
|---|---|
| Base SQLite | `%APPDATA%\com.gamecheck.app\gamecheck.db` (PC serveur) |
| Configuration locale | `%APPDATA%\com.gamecheck.app\config.json` |
| Identifiants IGDB | uniquement dans `config.json` du PC serveur |
| Jetons en clair | copie locale du propriétaire (`config.json` du serveur) |
| Empreintes des jetons | table `profiles` de la base (SHA-256) |

- Rien de tout cela n'est versionné : `.gitignore` exclut `*.db`, `config.json`, `.env*`, etc.
- L'API n'est jamais exposée à Internet : elle n'écoute que la boucle locale et l'adresse Tailscale.
- Les jetons sont vérifiés par empreinte SHA-256 et ne transitent jamais dans l'interface React
  des autres profils.
- Le dossier de données peut être changé avec la variable d'environnement `GAMECHECK_DATA_DIR`
  (utile pour des tests ou un usage portable).

## Dépannage

| Problème | Solution |
|---|---|
| « Serveur GameCheck injoignable » | Vérifier Tailscale sur les deux PC, que GameCheck est ouvert sur le serveur et que le port 45821 est le même. |
| « Cet appareil n'est pas autorisé » | Sur le serveur : Paramètres → Synchronisation → restriction d'adresse (ou laissez-la vide). |
| « Jeton d'accès invalide » | Le jeton a peut-être été révoqué ou régénéré : Paramètres → Profils & Appairage sur le serveur. |
| Témoin Tailscale absent | Installer Tailscale, se connecter au même tailnet, puis « Actualiser ». |
| Pare-feu Windows | Autoriser GameCheck pour les réseaux privés si Windows le demande (l'interface Tailscale est traitée comme privée). |
| IGDB refusé | Vérifier l'application Twitch de type « Confidentiel » et les deux identifiants. |
| Session non détectée | Vérifier le nom de processus dans la fiche du jeu (sans `.exe`). |
| Pas de notification Windows | Les notifications de l'application installée sont plus fiables qu'en développement ; vérifier les réglages de notifications Windows. |

## Limites assumées

- Pas d'estimation de FPS : la compatibilité compare uniquement les modèles et la RAM saisis.
- Aucune URL AnkerGames n'est devinée : seuls les liens fournis sont utilisés.
- Les prérequis PC ne viennent pas d'IGDB : ils sont saisis dans la fiche du jeu.
- Détection basée sur les noms d'exécutables, pas sur les succès ou l'API des magasins.
- Le serveur est hébergé sur l'ordinateur du propriétaire ; les autres profils s'y connectent.

## Licence

[MIT](LICENSE) © 2026 GameCheck.
