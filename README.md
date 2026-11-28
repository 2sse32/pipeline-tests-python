# Projet Python – Pipeline CI GitHub Actions

![Tests](https://github.com/TON_USER/TON_REPO/actions/workflows/tests.yml/badge.svg)

> Remplace `TON_USER` et `TON_REPO` par ton nom d'utilisateur GitHub et le nom du dépôt.

## Objectif
Lancer automatiquement les tests unitaires (pytest) à chaque `push` et `pull request` sur la branche `main`, grâce à GitHub Actions.

## Structure
```
.github/workflows/tests.yml   # le pipeline CI
src/calcul.py                 # le code
tests/test_calcul.py          # les tests unitaires
requirements.txt              # dépendances (pytest, pytest-cov)
pytest.ini                    # configuration pytest
```

## Lancer les tests en local
```bash
pip install -r requirements.txt
pytest -v --cov=src
```

## Fonctionnement du pipeline
1. Déclenché à chaque `push` / `pull request` sur `main`
2. Tourne sur Ubuntu, avec Python 3.10, 3.11 et 3.12 (matrix)
3. Installe les dépendances
4. Exécute les tests avec un rapport de couverture
5. Sauvegarde le rapport JUnit (`rapport-tests.xml`) en artifact téléchargeable
