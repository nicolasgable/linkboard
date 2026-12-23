# Linkboard

Petite interface web pour ranger les liens de vos applications par catégorie.
Flask + SQLite (un seul fichier `links.db`), packagée dans une image Docker.

## Lancer

```bash
docker compose up -d --build
```

Puis ouvrir http://localhost:8080

Sans compose :

```bash
docker build -t linkboard .
docker run -d --name linkboard -p 8080:8080 -v $(pwd)/data:/data linkboard
```

La base SQLite est stockée dans `./data/links.db` (volume `/data`) : pensez à la sauvegarder.

## Fonctionnalités
- Tableau de bord des liens groupés par catégorie (couleur, ordre), avec favicon
- Formulaire d'ajout / modification / suppression de liens
- Formulaire de gestion des catégories (supprimer une catégorie garde ses liens en « Sans catégorie »)
- Recherche instantanée (touche `/`)
- Thème clair / sombre automatique

## Variables d'environnement
| Variable | Défaut | Rôle |
|---|---|---|
| `DB_PATH` | `/data/links.db` | Emplacement de la base |
| `SECRET_KEY` | `change-me` | Clé de session Flask (messages flash), à mettre dans `.env` |
| `PUID` / `PGID` | `1000` | Utilisateur qui fait tourner l'appli et possède `/data` (`0` en Docker rootless) |

## Docker rootless

En mode rootless, le root du conteneur correspond à votre utilisateur sur l'hôte,
et l'uid 1000 du conteneur à un uid secondaire (ex. 100999). Avec les valeurs par
défaut, les fichiers que vous modifiez dans `./data` deviennent alors illisibles
en écriture pour l'appli (`attempt to write a readonly database`).

Mettez dans `.env` :

```
PUID=0
PGID=0
```

puis `docker compose up -d`. L'appli tourne en root *dans* le conteneur, ce qui
correspond à votre utilisateur non privilégié sur l'hôte, et `./data` vous appartient.
