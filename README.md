# Application de vote : déploiement avec Docker

Application de vote répartie en plusieurs conteneurs et déployée avec Docker Compose. L'utilisateur vote entre deux options (Cats ou Dogs) et les résultats s'affichent en temps réel.

## Sommaire

- [Architecture](#architecture)
- [Services](#services)
- [Réseaux et volume](#réseaux-et-volume)
- [Prérequis](#prérequis)
- [Déploiement](#déploiement)
- [Bonus réalisés](#bonus-réalisés)


## Architecture

![Architecture de l'application](login-nuage-voting.drawio.svg)

Trajet d'un vote :

1. L'utilisateur ouvre la page de vote. La requête arrive sur **nginx**, qui la répartit entre les 3 instances de **vote**.
2. **vote** ajoute le vote à une file d'attente dans **redis**.
3. **worker** lit les votes dans **redis** et les enregistre dans la base PostgreSQL **db**.
4. **result** lit les totaux dans **db** chaque seconde et met à jour la page des résultats.

## Services

| Service | Rôle | Image de base | Port interne | Port sur la machine |
|---|---|---|---|---|
| `nginx` | Répartiteur de charge, point d'entrée du vote | `nginx` | 8000 | 8000 |
| `vote` | Page de vote (Python, Flask), 3 réplicas | `python:3.11-slim` | 5000 | aucun |
| `result` | Page des résultats (Node.js) | `node:18-slim` | 4000 | 4000 |
| `worker` | Transfert des votes de Redis vers PostgreSQL (.NET) | `dotnet/sdk:8.0`, puis `dotnet/runtime:8.0` | aucun | aucun |
| `seed` | Envoi automatique de 3000 votes de test | `python:3.9-slim` | aucun | aucun |
| `redis` | File d'attente des votes | `redis:alpine` | 6379 | aucun |
| `db` | Base de données PostgreSQL | `postgres:15-alpine` | 5432 | aucun |

`nginx`, `vote`, `result`, `worker` et `seed` ont chacun leur Dockerfile. `redis` et `db` utilisent directement les images officielles.

### Ordre de démarrage

| Service | Attend |
|---|---|
| `vote` | que `redis` soit opérationnel (`healthy`) |
| `worker` | que `redis` et `db` soient opérationnels (`healthy`) |
| `result` | que `db` soit opérationnel (`healthy`) |
| `nginx` | que `vote` soit démarré |
| `seed` | que `nginx` soit démarré |

## Réseaux et volume

| Réseau | Services connectés |
|---|---|
| `front-net` | `nginx`, `seed`, `vote`, `result` |
| `back-net` | `redis`, `db`, `worker`, `vote`, `result` |

`redis`, `db` et `worker` sont uniquement sur `back-net` et ne publient aucun port : ils ne sont pas accessibles directement depuis la machine hôte.

Le volume `db-data` est monté sur `/var/lib/postgresql/data`. Les votes sont donc conservés quand le conteneur `db` est supprimé.

## Déploiement

1. Récupérer le projet :

   ```bash
   git clone -b docker https://github.com/Wissal-Chbani/IaC-project.git
   cd IaC-project
   ```

2. Construire les images et démarrer l'application :

   ```bash
   docker compose up --build -d
   ```

3. Vérifier l'état des conteneurs :

   ```bash
   docker compose ps -a
   ```

   `redis` et `db` doivent être `healthy`. `seed` s'arrête tout seul après avoir envoyé ses votes, c'est normal.

4. Ouvrir l'application :

   - Page de vote : <http://localhost:8000>
   - Page des résultats : <http://localhost:4000>


### Arrêter l'application

```bash
docker compose down
```

Pour supprimer aussi la base de données et tous les votes :

```bash
docker compose down -v
```


## Bonus réalisés

### Healthchecks

- **`redis`** : commande `redis-cli ping`, toutes les 10 secondes.
- **`db`** : script `healthchecks/postgres.sh`, qui exécute `SELECT 1` dans la base toutes les 30 secondes.

Les services qui dépendent de `redis` et de `db` attendent que ces contrôles réussissent avant de démarrer.

### Build multi-stage du worker

Le Dockerfile du `worker` comporte deux étapes :

1. **Compilation** avec l'image `dotnet/sdk:8.0`, qui contient tous les outils de développement.
2. **Exécution** avec l'image `dotnet/runtime:8.0`, plus légère, qui reçoit uniquement l'application compilée.

### Réduction de la taille des images

- Images de base légères : `slim` pour Python et Node.js, `alpine` pour Redis et PostgreSQL.
- Pas de cache `pip` conservé (`--no-cache-dir`) et cache `npm` nettoyé.
- Installation de `apache2-utils` sans les paquets recommandés, puis suppression des listes `apt`.
- Fichiers `.dockerignore` pour `vote` et `result`, afin d'exclure les fichiers inutiles.

