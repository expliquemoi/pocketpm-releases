# PocketPM Releases

Ce dépôt héberge les **assets publics des releases** de [PocketPM](https://github.com/expliquemoi/amiri-musique) :
installateur Windows, empreintes SHA-256, archives de paquets et APK. Le code source (amiri-musique,
launcher/…) reste dans le dépôt privé
[expliquemoi/amiri-musique](https://github.com/expliquemoi/amiri-musique).

L'aperçu ci-dessous présente le projet complet : le bot Discord **Amiri Musique** et le
gestionnaire de processus **PocketPM** (CLI, démon, API HTTP v1, applications Android et bureau,
installateur).

<div align="center">

# Amiri Musique × PocketPM

**Un bot Discord de musique, et le gestionnaire de processus qui le fait tourner.**

[![Licence](https://img.shields.io/badge/licence-MIT-2ea44f)](https://github.com/expliquemoi/amiri-musique/blob/main/LICENSE)
[![Node](https://img.shields.io/badge/node-%E2%89%A522.12-3c873a)](https://github.com/expliquemoi/amiri-musique/blob/main/package.json)
[![discord.js](https://img.shields.io/badge/discord.js-v14-5865f2)](https://discord.js.org)
[![DisTube](https://img.shields.io/badge/DisTube-v5-ff6b6b)](https://distube.js.org)
[![Plateformes](https://img.shields.io/badge/plateformes-Windows%20%7C%20macOS%20%7C%20Linux%20%7C%20Android-6e7681)](#pocketpm)

[Bot](#amiri-musique--le-bot) · [PocketPM](#pocketpm--le-gestionnaire-de-processus) · [API](#api-http-v1) · [Documentation](#documentation) · [Sécurité](#sécurité)

</div>

---

## Sommaire

- [Vue d’ensemble](#vue-densemble)
- [Amiri Musique — le bot](#amiri-musique--le-bot)
  - [Fonctionnalités](#fonctionnalités)
  - [Commandes](#commandes)
  - [Démarrage rapide](#démarrage-rapide)
  - [Configuration](#configuration)
  - [Structure](#structure)
- [PocketPM — le gestionnaire de processus](#pocketpm--le-gestionnaire-de-processus)
  - [CLI, démon et tableau de bord web](#cli-démon-et-tableau-de-bord-web)
  - [Application Android](#application-android)
  - [Application de bureau](#application-de-bureau)
  - [Installateur PocketPM Setup](#installateur-pocketpm-setup)
  - [Accès mobile (QR code / PIN)](#accès-mobile-qr-code--pin)
- [API HTTP v1](#api-http-v1)
- [Sécurité](#sécurité)
- [Documentation](#documentation)
- [Développement](#développement)
- [Paquets](#paquets)
- [Contribuer](#contribuer)
- [Licence](#licence)

---

## Vue d’ensemble

Ce dépôt réunit deux projets qui se complètent :

| Projet | Rôle | Techno |
|---|---|---|
| **Amiri Musique** | Bot Discord de musique : lecture YouTube / Spotify / SoundCloud, file d’attente, filtres, 23 langues | Node.js, discord.js v14, DisTube v5 |
| **PocketPM** | Gestionnaire de processus façon PM2 : démon, CLI, tableau de bord web, applications Android et bureau | Node.js sans dépendance, Electron, Kotlin |

Le bot peut tourner seul (`node index.js`) ou être supervisé par PocketPM, qui le redémarre,
conserve ses journaux et expose une API — y compris depuis un téléphone.

---

## Amiri Musique — le bot

### Fonctionnalités

- **Lecture de haute qualité** — DisTube v5 avec extraction `yt-dlp`, sources YouTube, Spotify et
  SoundCloud, repli automatique quand une piste YouTube est bloquée.
- **File d’attente complète** — ajout, recherche, déplacement, suppression, boucle, aléatoire,
  saut, précédent, seek, volume, autoplay.
- **Interface persistante** — panneau « Now playing » avec barre de progression rafraîchie,
  boutons de contrôle et gestion des interactions.
- **23 langues** — fichiers JSON dans `languages/`, sélection par serveur ou par utilisateur.
- **Robuste** — sharding automatique, limiteurs par utilisateur et par commande, reprise sur
  erreur réseau, proxys, journaux tronqués.

### Commandes

| Musique | File d’attente | Utilitaires |
|---|---|---|
| `/play` `/search` `/pause` `/resume` `/skip` `/stop` | `/queue` `/move` `/remove` `/jump` `/shuffle` `/loop` `/seek` | `/help` `/language` `/lyrics` `/nowplaying` `/filter` `/volume` `/autoplay` `/previous` `/clear` |

### Démarrage rapide

Prérequis : **Node.js 22.12 ou plus récent** (ou Bun), `ffmpeg` recommandé, un jeton de bot.

```bash
git clone https://github.com/expliquemoi/amiri-musique.git
cd amiri-musique
npm install
cp .env.example .env      # puis renseignez DISCORD_TOKEN
npm start
```

Déployer les commandes sur un serveur de test (mise à jour immédiate) :

```bash
GUILD_ID=123456789012345678 npm run deploy
```

### Configuration

Tout se règle dans `.env` (modèle complet : [`.env.example`](https://github.com/expliquemoi/amiri-musique/blob/main/](https://github.com/expliquemoi/amiri-musique/blob/main/.env.example)). Les variables
essentielles :

| Variable | Rôle |
|---|---|
| `DISCORD_TOKEN` | **obligatoire** — jeton du bot |
| `CLIENT_ID` | identifiant de l’application (déduit du jeton si vide) |
| `GUILD_ID` | déploiement des commandes sur un seul serveur |
| `DEFAULT_LANGUAGE`, `DEFAULT_VOLUME` | réglages par défaut |
| `SPOTIFY_CLIENT_ID` / `SPOTIFY_CLIENT_SECRET` | métadonnées Spotify |
| `YTDLP_PATH`, `FFMPEG_PATH`, `PROXY_URL` | binaires et réseau |
| `SHARD_MODE`, `TOTAL_SHARDS` | sharding |

> `.env` n’est **jamais** versionné. Voir [Sécurité](#sécurité).

### Structure

```text
amiri-musique/
├── index.js              # point d’entrée du bot
├── src/
│   ├── core/             # client, binaires, configuration
│   ├── commands/         # 22 commandes (musique, file, utilitaires)
│   ├── handlers/         # événements et interactions
│   └── music/            # lecture, file d’attente, sources
├── languages/            # 23 fichiers de traduction
├── test/                 # 16 suites (unitaires et e2e)
├── scripts/              # déploiement, vérifications, binaires
├── launcher/             # PocketPM (CLI, démon, Android, bureau)
└── .env.example          # modèle de configuration
```

---

## PocketPM — le gestionnaire de processus

[`launcher/`](https://github.com/expliquemoi/amiri-musique/blob/main/](https://github.com/expliquemoi/amiri-musique/blob/main/launcher/README.md) contient **PocketPM** : un superviseur de processus inspiré de
PM2, **sans aucune dépendance npm**, qui tourne sur un ordinateur comme sur un téléphone Android
(Termux). Il redémarre les processus qui tombent, tronque les journaux, mesure CPU/RAM et persiste
sa liste au redémarrage.

### CLI, démon et tableau de bord web

```bash
cd launcher && npm install -g .      # fournit la commande `pocketpm`

pocketpm start "node index.js" --name bot
pocketpm ls
pocketpm logs bot --follow
pocketpm restart bot
pocketpm ui --open                   # tableau de bord dans le navigateur
```

- **Démon local** sur `127.0.0.1:3737`, jeton dans `~/.pocketpm/config.json`.
- **Redémarrage automatique** (backoff exponentiel, plafond d’échecs, cron), autostart au boot
  (systemd, launchd, Planificateur de tâches, Termux:Boot).
- **Tableau de bord web** : processus, métriques, journaux, actions.

### Application Android

[`launcher/android/`](https://github.com/expliquemoi/amiri-musique/blob/main/](https://github.com/expliquemoi/amiri-musique/blob/main/launcher/android/README.md) — application Kotlin native : même travail
**sans PC, sans Termux et sans Node.js**, via **Shizuku** (ou root). Service de premier plan,
journaux complets, CPU/RAM, démarrage au boot, import de bot par ZIP, édition de `.env`,
tableau de bord et six thèmes.

```bash
cd launcher/android && ./gradlew assembleRelease
# → launcher/android/dist/PocketPM-1.2.0-release.apk (signé, keystore hors du dépôt)
```

### Application de bureau

[`launcher/desktop/`](https://github.com/expliquemoi/amiri-musique/blob/main/](https://github.com/expliquemoi/amiri-musique/blob/main/launcher/desktop/README.md) — **PocketPM Desktop**, application Electron
(Windows, macOS, Linux) : tableau de bord, courbe de charge, détail par processus, journaux,
assistant de lancement en quatre étapes (environnement → projet/ZIP → dépendances → démarrage),
plugins activables, diagnostic des erreurs et failles, moteurs PocketPM **ou PM2**, accès mobile
par QR code.

```bash
cd launcher/desktop && npm install && npm start
```

![PocketPM Desktop](https://github.com/expliquemoi/amiri-musique/blob/main/](https://raw.githubusercontent.com/expliquemoi/amiri-musique/main/launcher/desktop/dev/apercu-dashboard.png)

![Assistant de lancement](https://github.com/expliquemoi/amiri-musique/blob/main/](https://raw.githubusercontent.com/expliquemoi/amiri-musique/main/launcher/desktop/dev/apercu-lancement.png)

### Installateur PocketPM Setup

[`launcher/desktop/installer/`](https://github.com/expliquemoi/amiri-musique/blob/main/](https://github.com/expliquemoi/amiri-musique/blob/main/launcher/desktop/installer/README.md) — installateur graphique
dédié : choix du dossier, raccourcis bureau et menu, démarrage automatique, journal d’installation
en direct, désinstallation propre (les données `~/.pocketpm` sont conservées).

```bash
cd launcher/desktop/installer && ../node_modules/.bin/electron .
```

**Windows** : l’installateur est déjà construit — `release/PocketPM-Setup-1.0.0.exe`
(Windows 10/11 64 bits, application et Electron inclus, aucun Node.js à installer). Il est
joint à la [release GitHub](https://github.com/expliquemoi/pocketpm-releases/releases/latest).

![PocketPM Setup](https://github.com/expliquemoi/amiri-musique/blob/main/](https://raw.githubusercontent.com/expliquemoi/amiri-musique/main/launcher/desktop/installer/dev/apercu-setup-accueil.png)

### Accès mobile (QR code / PIN)

L’application de bureau peut ouvrir un serveur sur le réseau local (port 3739) qui sert une
interface pour téléphone : liste des bots, CPU/RAM, journaux, démarrage/arrêt et plugins.
L’appairage se fait par **QR code** ou **code à 6 chiffres**, puis une session `HttpOnly` de
12 heures. Désactivé par défaut ; le jeton du démon ne quitte jamais l’ordinateur.

![Accès mobile](https://github.com/expliquemoi/amiri-musique/blob/main/](https://raw.githubusercontent.com/expliquemoi/amiri-musique/main/launcher/desktop/dev/apercu-mobile.png)

---

## API HTTP v1

L’API est **incluse dans le paquet `pocketpm`** : une seule installation fournit le CLI, le
démon et l’API.

```bash
pocketpm api                  # http://127.0.0.1:3740/v1  ·  http://127.0.0.1:3740/docs
pocketpm api --port 8080      # autre port
pocketpm api --print-token    # jeton courant
```

Au premier démarrage, un jeton aléatoire est créé dans `~/.pocketpm/api.json` (mode `0600`) et
affiché une seule fois.

```bash
curl -s -H "Authorization: Bearer $(pocketpm api --print-token)" \
  http://127.0.0.1:3740/v1/apps
```

- Routes `/v1/*` : applications, actions, journaux, métriques, état.
- Erreurs JSON normalisées, `request-id`, limite de débit par client.
- Spécification **OpenAPI 3.1** servie sur `/v1/openapi.json`, documentation HTML sur `/docs`.
- Jeton **dédié à l’API**, distinct du jeton interne du démon.
- Options : `--host`, `--port`, `--token`, `--rate-limit`, `--origins`, `--print-token`.

Détails et référence des routes : [launcher/api/README.md](https://github.com/expliquemoi/amiri-musique/blob/main/](https://github.com/expliquemoi/amiri-musique/blob/main/launcher/api/README.md).

---

## Sécurité

- **Aucun secret dans le dépôt.** `.env` est ignoré (voir `.gitignore`), un modèle sans valeur est
  fourni dans [`.env.example`](https://github.com/expliquemoi/amiri-musique/blob/main/](https://github.com/expliquemoi/amiri-musique/blob/main/.env.example).
- Si un `.env` a déjà été poussé un jour, **régénérez le jeton Discord** : le retirer du suivi ne
  l’efface pas de l’historique Git.
- Les API (démon et `/v1`) n’écoutent que sur `127.0.0.1` par défaut et exigent un jeton.
- Ne publiez jamais les ports du démon ou de l’accès mobile sur Internet : l’accès mobile est
  prévu pour le réseau local.

---

## Documentation

| Sujet | Document |
|---|---|
| Démon — installation | [launcher/docs/INSTALLATION.md](https://github.com/expliquemoi/amiri-musique/blob/main/](https://github.com/expliquemoi/amiri-musique/blob/main/launcher/docs/INSTALLATION.md) |
| Démon — commandes | [launcher/docs/COMMANDES.md](https://github.com/expliquemoi/amiri-musique/blob/main/](https://github.com/expliquemoi/amiri-musique/blob/main/launcher/docs/COMMANDES.md) |
| Démon — architecture | [launcher/docs/ARCHITECTURE.md](https://github.com/expliquemoi/amiri-musique/blob/main/](https://github.com/expliquemoi/amiri-musique/blob/main/launcher/docs/ARCHITECTURE.md) |
| Démon — dépannage | [launcher/docs/DEPANNAGE.md](https://github.com/expliquemoi/amiri-musique/blob/main/](https://github.com/expliquemoi/amiri-musique/blob/main/launcher/docs/DEPANNAGE.md) |
| Démon — API interne | [launcher/docs/API.md](https://github.com/expliquemoi/amiri-musique/blob/main/](https://github.com/expliquemoi/amiri-musique/blob/main/launcher/docs/API.md) |
| Android / Termux | [launcher/docs/ANDROID.md](https://github.com/expliquemoi/amiri-musique/blob/main/](https://github.com/expliquemoi/amiri-musique/blob/main/launcher/docs/ANDROID.md) |
| Application Android | [launcher/android/README.md](https://github.com/expliquemoi/amiri-musique/blob/main/](https://github.com/expliquemoi/amiri-musique/blob/main/launcher/android/README.md) · [architecture](https://github.com/expliquemoi/amiri-musique/blob/main/](https://github.com/expliquemoi/amiri-musique/blob/main/launcher/android/docs/ARCHITECTURE.md) · [compiler](https://github.com/expliquemoi/amiri-musique/blob/main/](https://github.com/expliquemoi/amiri-musique/blob/main/launcher/android/docs/CONSTRUIRE.md) · [versions](https://github.com/expliquemoi/amiri-musique/blob/main/](https://github.com/expliquemoi/amiri-musique/blob/main/launcher/android/CHANGELOG.md) |
| Application de bureau | [launcher/desktop/README.md](https://github.com/expliquemoi/amiri-musique/blob/main/](https://github.com/expliquemoi/amiri-musique/blob/main/launcher/desktop/README.md) |
| Installateur | [launcher/desktop/installer/README.md](https://github.com/expliquemoi/amiri-musique/blob/main/](https://github.com/expliquemoi/amiri-musique/blob/main/launcher/desktop/installer/README.md) |
| API v1 | [launcher/api/README.md](https://github.com/expliquemoi/amiri-musique/blob/main/](https://github.com/expliquemoi/amiri-musique/blob/main/launcher/api/README.md) |

---

## Développement

```bash
npm install            # bot
npm test               # 16 suites (node:test)
npm run check          # vérification de syntaxe

cd launcher && npm run check          # démon, CLI, serveur
cd launcher/desktop && npm run check  # application de bureau
cd launcher && npm run test:api       # API v1 (17 tests)
```

Aperçu de l’interface de bureau sans Electron :

```bash
cd launcher/desktop && npm run preview    # http://127.0.0.1:4173 (+ /setup/ pour l’installateur)
```

---

## Paquets

Archives prêtes à installer (générées avec `npm pack`, sans dépendance) :

| Archive | Contenu | Commande |
|---|---|---|
| [`release/pocketpm-1.1.0.tgz`](https://github.com/expliquemoi/amiri-musique/blob/main/](https://github.com/expliquemoi/amiri-musique/blob/main/release/pocketpm-1.1.0.tgz) | CLI + démon + tableau de bord **+ API v1** | `npm install -g ./release/pocketpm-1.1.0.tgz` |
| [`release/pocketpm-api-1.1.0.tgz`](https://github.com/expliquemoi/amiri-musique/blob/main/](https://github.com/expliquemoi/amiri-musique/blob/main/release/pocketpm-api-1.1.0.tgz) | API v1 seule (installation séparée) | `npm install -g ./release/pocketpm-api-1.1.0.tgz` |

```bash
npm install -g ./release/pocketpm-1.1.0.tgz
pocketpm help
```

Détails et republication : [release/README.md](https://github.com/expliquemoi/amiri-musique/blob/main/](https://github.com/expliquemoi/amiri-musique/blob/main/release/README.md).

## Contribuer

1. Ouvrez une *issue* pour discuter d’un changement important.
2. Créez une branche (`feat/…`, `fix/…`) et gardez des commits lisibles.
3. Ajoutez ou adaptez les tests, puis lancez `npm test` et les `npm run check` concernés.
4. Ouvrez une *pull request* en décrivant le comportement avant/après.

---

## Licence

[MIT](https://github.com/expliquemoi/amiri-musique/blob/main/](https://github.com/expliquemoi/amiri-musique/blob/main/LICENSE) — © Amiri Musique et contributeurs.

Projet de fan, non officiel : aucune affiliation avec Discord, YouTube, Spotify ou SoundCloud.
