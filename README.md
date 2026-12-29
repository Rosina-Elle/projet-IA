# API de prédiction des retards de livraison

API FastAPI qui prédit le risque de retard d'une livraison à Madagascar, avec un
modèle Gradient Boosting (`models/final/gradient_boosting_final.pkl`).

## Lancer en local

```bash
python -m venv venv && source venv/bin/activate      # Windows : venv\Scripts\activate
pip install -r requirements-dev.txt
pip install "dvc[http]==3.67.1"
dvc pull data/Livraisons.csv.dvc models.dvc   # données et modèles (accès DagsHub)
uvicorn app.main:app --reload
```

Documentation interactive : http://localhost:8000/docs

> `scikit-learn` est volontairement figé (`==1.9.1`) : c'est la version qui a
> produit les `.pkl`. Une autre version peut donner des résultats faux ou planter.

## Endpoints

| Méthode | Route            | Rôle                                      |
|---------|------------------|-------------------------------------------|
| GET     | `/health`        | État de l'API et du modèle                |
| GET     | `/model/info`    | Features, modalités acceptées, seuil      |
| POST    | `/predict`       | Prédiction pour une livraison             |
| POST    | `/predict/batch` | Prédictions pour une liste (max 1000)     |

Exemple :

```bash
curl -X POST localhost:8000/predict -H "Content-Type: application/json" -d '{
  "dateCommande": "2025-01-10", "datePrevue": "2025-01-20",
  "transporteur": "Service Rapide", "modeExpedition": "Economique",
  "region": "Toliara", "categorieProduit": "Electronique",
  "quantite": 3, "distanceKm": 940
}'
# Réponse : {"retard": ..., "probabiliteRetard": ..., "seuil": 0.4}
```

L'API calcule elle-même `delaiPrevuJours`, `jourSemaine` et `mois` à partir des deux dates.
Une valeur hors modalités connues (ex. un nouveau transporteur) renvoie une erreur `422`.

## Configuration (variables d'environnement)

| Variable        | Défaut                                        |
|-----------------|-----------------------------------------------|
| `MODEL_DIR`     | `<racine du dépôt>/models/final`              |
| `MAX_BATCH`     | `1000`                                        |
| `CORS_ORIGINS`  | `http://localhost:3000,http://localhost:5173` |

Le seuil de décision n'est pas réglé par une variable d'environnement : l'API le
lit dans `models/final/seuil_decision.pkl`.

## Performances du modèle

Comparaison des modèles testés (`reports/comparaison_modeles.csv`) :

| Modèle              | Accuracy | Précision | Rappel | F1    | AUC-ROC |
|---------------------|----------|-----------|--------|-------|---------|
| **Gradient Boosting** | 0,656  | 0,535     | 0,659  | 0,591 | 0,709   |
| Random Forest       | 0,652    | 0,532     | 0,631  | 0,577 | 0,704   |
| Decision Tree       | 0,617    | 0,493     | 0,580  | 0,533 | 0,635   |
| Logistic Regression | 0,598    | 0,472     | 0,559  | 0,512 | 0,619   |

Matrice de confusion du modèle final sur le jeu de test
(`reports/matrice_test_finale.csv`) :

|                    | Prédit à temps | Prédit en retard |
|--------------------|----------------|------------------|
| **Réel à temps**   | 884            | 985              |
| **Réel en retard** | 215            | 916              |

Le modèle repère environ 81 % des retards réels (916 sur 1131). En contrepartie,
un peu moins d'une alerte sur deux est juste (916 sur 1901). Le seuil de 0,4
privilégie la détection des retards au prix de fausses alertes.

## Tests

```bash
pytest
```

Le test `test_fidelite_avec_le_pipeline_final` vérifie que l'API donne les mêmes
probabilités que le pipeline final sur de vraies lignes du dataset.

## Docker (depuis la racine du dépôt)

```bash
docker build -t api-retards .
docker run -p 8000:8000 api-retards
```
## Contributeurs

- Rosina (@Rosina-Elle)
