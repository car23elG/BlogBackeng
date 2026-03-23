## BlogBackend – API Backend pour Blog

## Description
Ce projet est une API backend pour gérer un blog simple avec des articles. Chaque article contient : `titre`, `contenu`, `auteur`, `date`, `categorie` et `tags`. L’API est développée avec Python **FastAPI**, utilise **SQLite** comme base de données et est documentée automatiquement via **Swagger UI**. Cette API permet de créer, lire, modifier, supprimer et rechercher des articles.

## Technologies utilisées
- Python 3.8+
- FastAPI – framework web pour créer l’API
- SQLite – base de données légère
- SQLAlchemy – ORM pour gérer les interactions avec la base
- Pydantic – validation des données
- Uvicorn – serveur ASGI pour lancer l’application

## Prérequis
- Installer Python 3 et pip
- Cloner ce dépôt
- Créer un environnement virtuel pour isoler les dépendances (optionnel mais recommandé)

## Installation
1. Cloner le dépôt GitHub :
```bash
git clone https://github.com//BlogBackend.git
cd BlogBackend

2. Créer un environnement virtuel et l’activer :
python3 -m venv venv
source venv/bin/activate

3. Installer les dépendances :
pip install fastapi uvicorn sqlalchemy pydantic

4. Lancer le serveur :
uvicorn main:app --reload --port 8000

    -L’API sera disponible à : http://127.0.0.1:8000

    -Documentation Swagger : http://127.0.0.1:8000/docs

    -Redoc (alternative) : http://127.0.0.1:8000/redoc
    
## Structure du projet:
BlogBackend/
├── main.py        # fichier principal avec tous les endpoints
├── models.py      # définition de la table Article
├── database.py    # connexion à SQLite
├── schemas.py     # validation des données entrantes et sortantes
├── .gitignore     # fichiers à ignorer dans Git
└── README.md      # ce fichier

## Endpoints disponibles :

Méthode     	Endpoint	        Description
POST	        /api/articles	        Créer un article
GET	            /api/articles	      Lister tous les articles
GET	            /api/articles/{id}	    Lire un article unique
PUT	            /api/articles/{id}	    Modifier un article
DELETE	        /api/articles/{id}	    Supprimer un article
GET	        /api/articles/search?query=	Rechercher un article par texte

##Exemple d’utilisation avec curl

=>creer un article : 
curl -X POST "http://127.0.0.1:8000/api/articles" -H "Content-Type: application/json" -d '{
  "titre": "Mon premier article",
  "contenu": "Contenu de l article",
  "auteur": "Duval Ts",
  "categorie": "Tech",
  "tags": "Python,Backend"
}'

=>Lister tous les articles:
curl -X GET "http://127.0.0.1:8000/api/articles"

=>Lire un article précis :
curl -X GET "http://127.0.0.1:8000/api/articles/1"

=> Modifier un article :
curl -X PUT "http://127.0.0.1:8000/api/articles/1" -H "Content-Type: application/json" -d '{
  "titre": "Article modifié",
  "contenu": "Contenu modifié",
  "auteur": "Duval Ts",
  "categorie": "Tech",
  "tags": "Python,Backend"
}'

=>Supprimer un article:
curl -X DELETE "http://127.0.0.1:8000/api/articles/1"

=>Rechercher un article :
curl -X GET "http://127.0.0.1:8000/api/articles/search?query=Python"

##Déploiement (optionnel)

    -L’API peut être déployée sur Railway, Render ou Heroku.

    -Swagger sera accessible directement après déploiement pour tester les endpoints.
    
    
##Auteur : 




