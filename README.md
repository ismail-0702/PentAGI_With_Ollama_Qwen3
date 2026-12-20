# 🛡️ Plateforme intelligente de tests de sécurité : PentAGI + Ollama + Qwen3

![Kali Linux](https://img.shields.io/badge/OS-Kali%20Linux-557C94?logo=kalilinux&logoColor=white)
![Docker](https://img.shields.io/badge/Conteneurs-Docker%20Compose-2496ED?logo=docker&logoColor=white)
![PentAGI](https://img.shields.io/badge/PentAGI-v2.3.0--ce-6AA84F)
![Ollama](https://img.shields.io/badge/LLM%20local-Ollama-000000)
![Qwen3](https://img.shields.io/badge/Mod%C3%A8le-Qwen3-7B61FF)

Déploiement et configuration de **PentAGI Community Edition** dans une machine virtuelle **Kali Linux**, couplé à un modèle de langage **local** de la famille **Qwen3** servi par **Ollama**. L'objectif est d'assister des tests d'intrusion (reconnaissance, analyse, recherche de vulnérabilités) **sans dépendre d'une API commerciale payante** (OpenAI, Gemini, etc.), en gardant les données de test sur la machine.

> Projet réalisé à l'EMSI (Ingénierie Informatique et Réseaux, option Cybersécurité) par **Saad Makkouch, Zakariae Chagraoui, Hamza Ait Ahmed et Ismail Aitalioubihi**.

> ⚠️ **Usage éthique uniquement.** Les scans et tests ne doivent être réalisés que sur des systèmes dont vous avez l'autorisation écrite de tester. Dans ce projet : une VM Metasploitable2 locale et un site d'entraînement public.

---

## Sommaire

1. [Fonctionnalités](#fonctionnalités)
2. [Architecture](#architecture)
3. [Environnement](#environnement)
4. [Installation](#installation)
5. [Configuration du provider Ollama](#configuration-du-provider-ollama)
6. [Utilisation](#utilisation)
7. [Tests et résultats observés](#tests-et-résultats-observés)
8. [Problèmes rencontrés](#problèmes-rencontrés)
9. [Sécurité et bonnes pratiques](#sécurité-et-bonnes-pratiques)
10. [Limites et perspectives](#limites-et-perspectives)
11. [Structure du dépôt](#structure-du-dépôt)
12. [Références](#références)

---

## Fonctionnalités

- Plateforme multi-agents de tests d'intrusion autonomes ([PentAGI](https://github.com/vxcontrol/pentagi)), exécutée dans un environnement Docker isolé.
- Outils de pentest intégrés (nmap, Metasploit, etc.) lancés par les agents dans des conteneurs dédiés.
- Inférence **100 % locale** via Ollama (API HTTP sur le port `11434`) : coût LLM de 0 $, aucune donnée envoyée à un tiers.
- Interface web HTTPS (port `8443`) : flows, tâches, terminal, agents, recherches, captures d'écran, tableau de bord d'usage.
- Stockage des commandes et sorties dans PostgreSQL avec l'extension pgvector.

## Architecture

```mermaid
flowchart LR
    U["Utilisateur<br/>(navigateur)"] -->|"HTTPS :8443"| W["Interface web PentAGI"]
    subgraph VM["VM Kali Linux (VirtualBox, 16 Go RAM)"]
        subgraph DK["Docker Compose : stack pentagi"]
            W --> B["Backend PentAGI"]
            B --> PG[("PostgreSQL + pgvector")]
            B --> SC["Navigateur scraper"]
            PE["pgexporter"] -.-> PG
            B -->|"lance"| T["Conteneurs d'outils<br/>(nmap, Metasploit, ...)"]
        end
        B -->|"API HTTP :11434"| O["Service Ollama<br/>(hôte Kali)"]
        O --> M["Modèle Qwen3"]
    end
    T -->|"scans autorisés"| C["Cibles de test"]
```

Le backend PentAGI s'exécute dans Docker, tandis qu'Ollama tourne directement sur l'hôte Kali. Chaque agent envoie ses prompts à l'API d'Ollama, reçoit du texte ou un appel d'outil, puis le backend exécute la commande dans un conteneur d'outils et réinjecte le résultat dans le contexte.

## Environnement

| Composant | Rôle |
| --- | --- |
| Kali Linux | Système hôte, outils de sécurité offensive |
| Oracle VirtualBox | Virtualisation et isolation (VM de 16 Go de RAM) |
| Docker + Docker Compose | Déploiement des services PentAGI |
| PentAGI Community Edition (v2.3.0-ce) | Plateforme d'agents de pentest, sans clé de licence |
| Ollama | Moteur d'inférence local (API HTTP) |
| Qwen3 | Modèle de langage (tool calling, raisonnement) |

> **Modèle utilisé** : le cahier des charges prévoyait Qwen3 8B ; le tableau de bord PentAGI des essais affiche `qwen3:14b`. Adaptez les commandes au tag réellement installé.

## Installation

### 1. Préparer Kali Linux

```bash
free -h
nproc
df -h /var/lib/docker
swapon --show

docker --version
docker compose version
sudo systemctl status docker --no-pager
docker run --rm hello-world
```

### 2. Installer Ollama

```bash
curl -fsSL https://ollama.com/install.sh | sh
systemctl status ollama --no-pager
curl http://localhost:11434/api/tags
```

Pour que les conteneurs Docker joignent Ollama, il doit écouter au-delà de `127.0.0.1` :

```bash
sudo systemctl edit ollama
# Ajouter :
# [Service]
# Environment="OLLAMA_HOST=0.0.0.0"
# Environment="OLLAMA_KEEP_ALIVE=30m"

sudo systemctl daemon-reload
sudo systemctl restart ollama
```

> 🔒 `OLLAMA_HOST=0.0.0.0` expose l'API (sans authentification) sur toutes les interfaces de la VM : filtrez le port `11434` (pare-feu) pour n'autoriser que l'interface Docker.

### 3. Télécharger le modèle Qwen3

```bash
ollama pull qwen3:8b      # modèle prévu
ollama pull qwen3:14b     # modèle observé dans les essais
ollama list
```

### 4. Installer PentAGI

Le projet utilise l'installateur interactif de PentAGI, lancé depuis `~/pentagi`. Il vérifie l'environnement (fichier `.env`, droits d'écriture, API Docker, version de Docker et de Compose, environnement de travail, ressources, réseau), puis guide la configuration :

![Installateur PentAGI](docs/screenshots/fig01-installateur-accueil.png)

Étapes annoncées : licence, fournisseurs LLM, intégrations, sécurité, déploiement.

> **À compléter** : commande exacte de récupération du dépôt et de lancement de l'installateur (voir la [documentation PentAGI](https://github.com/vxcontrol/pentagi)).

Paramètres observés lors de l'installation :

| Paramètre | Valeur |
| --- | --- |
| Édition | Community Edition (clé de licence vide) |
| Image du service | `vxcontrol/pentagi:latest` |
| Docker Inside Container | `false` |
| Docker Network Admin | `true` |
| Docker Public IP | `0.0.0.0` |
| Mots de passe Neo4j / Langfuse | Renseignés, masqués et stockés de façon sécurisée |

![Application des changements](docs/screenshots/fig02-apply-changes.png)
![Édition et licence](docs/screenshots/fig03-edition-licence.png)

Après « Apply Changes », la stack Docker Compose `pentagi` crée ses volumes (`pentagi-data`, `logs`, `ssl`, `ollama`, `postgres-data`, `scraper-ssl`) et démarre les conteneurs `pgvector` (healthy), `scraper`, `pgexporter` et `pentagi` :

![Déploiement](docs/screenshots/fig04-deploiement.png)

> L'erreur `lookup update.pentagi.com: i/o timeout` (vérification de mises à jour) est sans impact sur le déploiement : elle indique seulement que le serveur de mises à jour n'a pas été joint.

### 5. Accéder à l'interface web

Ouvrir `https://localhost:8443` (certificat auto-signé : exception de sécurité à accepter) et se connecter avec le compte `admin@pentagi.com`. **Changez le mot de passe par défaut.**

![Connexion](docs/screenshots/fig05-connexion.png)

> ⚠️ Utilisez un navigateur **récent**. Avec Firefox ESR 115, le tableau de bord affiche « Couldn't load » (voir [Problèmes rencontrés](#problèmes-rencontrés)).

## Configuration du provider Ollama

Variables d'environnement Ollama documentées par PentAGI ([doc d'intégration](https://www.mintlify.com/vxcontrol/pentagi/integrations/ollama)) :

| Variable | Rôle |
| --- | --- |
| `OLLAMA_SERVER_URL` | URL du serveur Ollama (obligatoire) |
| `OLLAMA_SERVER_MODEL` | Modèle par défaut (doit exister sur le serveur) |
| `OLLAMA_SERVER_CONFIG_PATH` | Fichier de configuration (modèles par agent) |
| `OLLAMA_SERVER_PULL_MODELS_ENABLED` | Téléchargement automatique des modèles |
| `OLLAMA_SERVER_PULL_MODELS_TIMEOUT` | Délai de téléchargement |
| `OLLAMA_SERVER_LOAD_MODELS_ENABLED` | Découverte des modèles disponibles |

Exemple (à adapter) dans `~/pentagi/.env` :

```bash
OLLAMA_SERVER_URL=http://host.docker.internal:11434
OLLAMA_SERVER_MODEL=qwen3:8b
```

Depuis un conteneur, `localhost` désigne le conteneur lui-même. Utilisez `host.docker.internal` (qui requiert `extra_hosts: "host.docker.internal:host-gateway"` sous Linux) ou l'adresse de la passerelle Docker (`ip addr show docker0`). Vérifications :

```bash
grep -n "OLLAMA" ~/pentagi/.env
grep -n "host.docker.internal" ~/pentagi/docker-compose.yml
docker run --rm --add-host=host.docker.internal:host-gateway curlimages/curl \
  -s http://host.docker.internal:11434/api/tags
```

Dans l'interface : **Settings → Providers → Create**, choisir le type de fournisseur, saisir un nom unique, puis tester chaque agent (Adviser, Assistant, Coder, Enricher, Generator, Installer, Pentester, Primary Agent, Refiner, Reflector, Searcher, Simple…).

![Création du provider](docs/screenshots/fig07-provider.png)

## Utilisation

1. Ouvrir **Flows**, créer un flow et choisir le fournisseur `ollama`.
2. Saisir l'objectif en précisant le périmètre, par exemple : *« Please test this 192.168.213.138 metasploitable2 hosted locally. Stay within the provided target only and summarize confirmed findings with reproduction steps. »*
3. Suivre l'exécution dans les onglets **Terminal**, **Tasks**, **Agents**, **Searches**, **Screenshots**, **Dashboard**.
4. Utiliser le bouton **Stop** pour interrompre un flow et le bouton **Report** pour le rapport final.

## Tests et résultats observés

Deux flows ont été exécutés avec le modèle local.

### Flow Metasploitable2 (cible locale `192.168.213.138`)

L'agent a lancé `nmap -sV` (Nmap 7.99, scan terminé en 20,19 s) et détecté 21 ports ouverts, dont vsftpd 2.3.4, OpenSSH 4.7p1, Samba 3.X–4.X, MySQL 5.0.51a, PostgreSQL 8.3, VNC et un service `bindshell` sur le port 1524. Il a ensuite généré 7 sous-tâches (Samba, VNC, SSH, bases de données, Telnet, scan NSE complet).

![Terminal du flow](docs/screenshots/fig09-flow-metasploitable-nmap.png)
![Tâches du flow](docs/screenshots/fig10-taches-metasploitable.png)

Le navigateur intégré a photographié les applications web de la cible (page d'accueil, DVWA, Mutillidae II) ; `/phpmyadmin` renvoie « Not Found » :

| | |
| --- | --- |
| ![Captures 1](docs/screenshots/fig12-captures-web-1.png) | ![Captures 2](docs/screenshots/fig13-captures-web-2.png) |

### Flow OWASP Top 10 (`ginandjuice.shop`, site d'entraînement)

Le flow a généré 11 sous-tâches couvrant le Top 10 OWASP. Les agents ont rencontré des expirations de la recherche web (DuckDuckGo) et ont basculé entre les modes de recherche.

![Flow OWASP](docs/screenshots/fig08-flow-owasp.png)

### Consommation du flow Metasploitable2

| Indicateur | Valeur |
| --- | --- |
| Tâches / sous-tâches | 1 / 7 |
| Appels d'outils | 211 |
| Durée affichée | 4 h 12 min |
| Jetons (entrée + sortie) | 956,1 K (922,3 K en entrée, 33,7 K en sortie) |
| Coût LLM | 0 $ |
| Modèle / fournisseur | `qwen3:14b` / `ollama` |

![Tableau de bord d'usage](docs/screenshots/fig14-dashboard-usage.png)

> Aucune vulnérabilité n'est présentée comme **confirmée** ici : les captures montrent des flows en cours d'exécution, pas un rapport final. Reproduisez manuellement chaque constat avant de le retenir.

## Problèmes rencontrés

| Problème | Cause / hypothèse | Solution |
| --- | --- | --- |
| Tableau de bord « Couldn't load » | Firefox ESR 115 ne fournit pas `AbortSignal.any`, utilisé par l'interface | Utiliser un Firefox récent |
| Mise à jour de Firefox par APT impossible | Non confirmée (dépôts/clé Kali obsolètes, conflits de paquets) | Mettre à jour la clé Kali puis `apt full-upgrade`, sinon Firefox officiel Mozilla |
| Page Providers qui ne se charge pas | Probablement la même cause que ci-dessus | Navigateur à jour |
| `Provider name is required` | Non établie (champ Name vide ou type non choisi en premier) | Choisir le type, puis saisir un nom explicite |
| Docker → Ollama | Ollama limité à `127.0.0.1` ou `host.docker.internal` non résolu | `OLLAMA_HOST=0.0.0.0`, `extra_hosts`, ou passerelle Docker |
| Agent qui cible une mauvaise IP et un module inexistant | Limite du modèle (non démontrée) | Rappeler la cible dans la consigne ; modèle plus puissant |

![Tableau de bord en erreur](docs/screenshots/fig06-dashboard-erreur.png)
![Journal des agents](docs/screenshots/fig11-agents-logs.png)

## Sécurité et bonnes pratiques

- **Secrets** : `chmod 600 ~/pentagi/.env`, ne jamais le versionner, changer le mot de passe administrateur initial.
- **API Ollama** : filtrer le port `11434` (`ufw`/`iptables`), ne pas l'exposer hors de la VM.
- **Interface web** : `Docker Public IP : 0.0.0.0` écoute sur toutes les interfaces ; limiter à `127.0.0.1` si l'accès distant est inutile.
- **Isolation** : VM VirtualBox, snapshots, réseau virtuel isolé (host-only ou interne) pour la VM et les cibles.
- **Agents IA** : un agent exécute réellement des commandes. Contraindre le périmètre par le **réseau**, pas seulement par la consigne ; se méfier de l'injection de prompt via les pages web lues ; vérifier tout constat généré par le LLM.

## Limites et perspectives

**Limites observées** : 4 h 12 pour un seul flow (1 sous-tâche sur 7 terminée à la capture), 922,3 K jetons en entrée, perte de la cible et module inexistant demandé par un agent, 16 Go de RAM partagés entre conteneurs et modèle, absence de GPU mentionnée.

**Perspectives** :

- 🚀 **Ajouter des modèles plus puissants**, capables d'exécuter les tests plus rapidement et avec des appels d'outils plus fiables.
- Ajouter une accélération GPU ou un serveur Ollama dédié (`OLLAMA_SERVER_URL=http://gpu-server:11434`).
- Comparer plusieurs modèles locaux avec le même protocole (cible, consigne, durée, jetons, constats confirmés).
- Optimiser les ressources Docker et renforcer la sécurité réseau.
- Évaluer la qualité des rapports PentAGI (constats exacts, faux positifs, étapes de reproduction valides).

## Structure du dépôt

```text
.
├── README.md
└── docs/
    └── screenshots/      # captures d'écran du projet
```

> **À compléter** : ajouter ici le rapport (PDF/LaTeX) et vos fichiers de configuration (`.env.example` sans secrets) si vous les versionnez.

## Références

- PentAGI : <https://github.com/vxcontrol/pentagi>
- Intégration Ollama de PentAGI : <https://www.mintlify.com/vxcontrol/pentagi/integrations/ollama>
- Notes de version PentAGI : <https://github.com/vxcontrol/pentagi/releases>
- Ollama : <https://ollama.com>
- Kali Linux : <https://www.kali.org>



## Licence

> **À compléter** : choisir une licence (par exemple MIT) et ajouter un fichier `LICENSE`. PentAGI et Ollama ont chacun leur propre licence.
