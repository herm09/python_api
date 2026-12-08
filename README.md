# python_api – API REST de bibliothèque (FastAPI)

API REST qui gère les livres d'une bibliothèque, écrite en Python avec [FastAPI](https://fastapi.tiangolo.com/). Les livres sont stockés en mémoire (une liste Python préremplie avec 4 livres), donc les données reviennent à leur état initial à chaque redémarrage.

## Fonctionnalités

| Méthode | Route | Description |
|---|---|---|
| `GET` | `/` | Message d'accueil, version et lien vers la documentation |
| `GET` | `/tests` | Vérification de l'état du service (*health check*) |
| `GET` | `/books/` | Liste des livres, filtrable avec `?available=true/false` et `?author=...` |
| `GET` | `/books/{book_id}` | Détail d'un livre |
| `POST` | `/books/` | Ajout d'un livre (titre, auteur, ISBN, année de publication) |
| `PUT` | `/books/{book_id}` | Modification d'un livre (tous les champs sont optionnels) |

Les données envoyées sont validées par des modèles **Pydantic** (longueur du titre et de l'auteur, format de l'ISBN, année entre 1000 et l'année en cours…). La documentation interactive Swagger est générée automatiquement sur `/docs`.

## Technologies

- Python 3.11+ (la CI utilise Python 3.13)
- FastAPI, Pydantic, Uvicorn
- pytest et le `TestClient` de FastAPI pour les tests
- Ruff pour le formatage et le lint
- GitHub Actions pour l'intégration continue

## Structure

```
python_api/
├── app/
│   ├── main.py               # création de l'application FastAPI et routes racine
│   ├── api/routes/books.py   # modèles Pydantic et routes CRUD /books
│   └── utils/logger.py       # configuration des logs
├── tests/test_books.py       # tests de l'API
├── requirements.txt          # dépendances
├── pyprojet.toml             # configuration de Ruff
├── .pre-commit-config.yaml
└── .github/workflows/ci.yml  # CI : format, lint puis tests
```

## Installation

```bash
git clone https://github.com/herm09/python_api.git
cd python_api

python3 -m venv .venv
source .venv/bin/activate        # Windows : .venv\Scripts\activate

pip install -r requirements.txt
```

## Lancer l'API

```bash
uvicorn app.main:app --reload
```

L'API est alors disponible sur http://127.0.0.1:8000 et sa documentation sur http://127.0.0.1:8000/docs.

## Tests et qualité du code

```bash
pytest tests/ -v                  # tests
ruff format --check app/ tests/   # vérification du formatage
ruff check app/ tests/            # lint
```

Ces trois étapes sont exécutées automatiquement par GitHub Actions à chaque push ou pull request sur `main`.
