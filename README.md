# Pipeline MLOps : Prédiction du churn client

Pipeline MLOps complet qui gère le cycle de vie d'un modèle de Machine Learning (données, entraînement, validation, déploiement, monitoring, versions) sur un cas de **prédiction du churn client**.

## Données

Dataset synthétique de 1 200 clients (graine aléatoire fixe pour la reproductibilité), généré par `generate_data.py`. Variables : ancienneté, nombre de plaintes, durée moyenne des sessions, type d'abonnement, région. La cible est `churn`.

## Étapes du pipeline

1. **Structure du projet** : séparation données / modèles / métadonnées / logs / scripts
2. **Environnement** : venv + Pandas, NumPy, Scikit-learn, FastAPI, Uvicorn, Joblib
3. **Génération des données** : `generate_data.py`
4. **Prétraitement et contrôle qualité** : colonnes, types, valeurs manquantes, sortie `processed.csv`
5. **Module partagé** : `pipeline_utils.py` (chemins, JSON, vérification SHA-256)
6. **Entraînement** : régression logistique (pipeline Scikit-learn), split 60 % train / 15 % validation (seuil) / 25 % test
7. **Évaluation** : Accuracy, Precision, Recall, F1 comparés à une baseline, sortie `metrics.json`
8. **Quality Gate** : modèle accepté si F1 ≥ 0,70 et > F1 de la baseline, puis enregistrement dans le Model Registry
9. **API FastAPI** : `/health` et `/predict`, chaque prédiction est loggée (entrées, probabilité, classe, version, latence)
10. **Monitoring** : détection de data drift avec le score Z, alerte si Z ≥ 2,5
11. **Versionnement et rollback** : retour à une version acceptée sans réentraînement

$$Z=\frac{|\mu_{production}-\mu_{entraînement}|}{\sigma_{entraînement}}$$

## Installation

```bash
python -m venv venv
venv\Scripts\activate        # Windows (Linux/macOS : source venv/bin/activate)
pip install pandas numpy scikit-learn fastapi uvicorn joblib
```

Lancer l'API :

```bash
uvicorn app:app --reload
```

## Technologies

Python, Pandas, NumPy, Scikit-learn, Joblib, FastAPI, Uvicorn, Pydantic, JSON, SHA-256, Git

## Concepts MLOps

Reproductibilité, Data Quality, Data Leakage, Quality Gate, Model Registry, Model Versioning, Model Serving, Logging, Monitoring, Data Drift, Rollback

## Limites et perspectives

Infrastructure locale et simplifiée. Pistes : utiliser le seuil optimisé dans l'API, synchroniser les stats avec le modèle actif, automatiser le pipeline, intégrer MLflow, utiliser une détection de drift plus avancée.

## Test du workflow CI sur une branche feature.