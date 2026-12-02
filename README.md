# TP DevOps – Industrialiser un modèle de churn

[![ci-cd-churn](https://github.com/lnddxoxo/churn-api/actions/workflows/ci-cd.yml/badge.svg)](https://github.com/lnddxoxo/churn-api/actions/workflows/ci-cd.yml)

API FastAPI qui estime la probabilité qu'un abonné résilie son offre, avec la chaîne de livraison complète :
conteneur, intégration et livraison continues, supervision Prometheus et Grafana, et retour arrière par étiquette d'image.

Binôme : Axelle LOGBO et Christopher TAPE – M2 Data Science & IA.

**Compte rendu (Q1 à Q12)** : [docs/Compte_rendu_TP_DevOps_churn-api.pdf](docs/Compte_rendu_TP_DevOps_churn-api.pdf)

## Chaîne de livraison

| Étape | Outil | Bloque la livraison si… |
|---|---|---|
| Analyse statique | ruff | une règle est violée |
| Entraînement | scikit-learn | le script échoue |
| Porte de qualité | `src/porte_qualite.py` + `seuils.json` | AUC < 0,75 ou F1 < 0,35 |
| Tests | pytest | un test échoue |
| Image | Docker Buildx (multi-étapes, non-root, healthcheck) | la construction échoue |
| Test de fumée | curl sur `/sante` et `/predire` | le service ne répond pas |
| Analyse de sécurité | Trivy 0.76.2 | une vulnérabilité critique corrigible est trouvée dans l'image |
| Publication | GHCR (`sha-xxxxxxx`, version, `latest`) | – |
| Supervision | Prometheus + règles d'alerte | – |
| Tableau de bord | Grafana 13.3.2 (provisionné par fichiers) | – |

Le job `qualite` tourne à chaque push et pull request ; le job `image` seulement sur `main` et sur les étiquettes `v*.*.*`,
en réutilisant le modèle validé par `qualite` (artefact du pipeline). La branche `main` est protégée :
une pull request ne peut être fusionnée que si le job `qualite` réussit.

## Lancer en local

    python -m venv .venv && source .venv/bin/activate      # Windows : .venv\Scripts\activate
    pip install -r requirements-dev.txt
    python src/donnees.py && python -m src.entrainer && python src/porte_qualite.py
    ruff check . && pytest -q

## API et supervision

    cp .env.exemple .env                # puis choisir le mot de passe de Grafana
    docker compose up -d --build        # API :8000, Prometheus :9090, Grafana :3000
    curl localhost:8000/sante
    python src/generer_trafic.py http://localhost:8000/predire 120

Requêtes PromQL utiles :

| Indicateur | Requête |
|---|---|
| Débit | `sum(rate(churn_requetes_total[1m]))` |
| Latence p95 | `histogram_quantile(0.95, sum(rate(churn_latence_secondes_bucket[1m])) by (le))` |
| Part de risque élevé | `sum(rate(churn_requetes_total{resultat="eleve"}[5m])) / sum(rate(churn_requetes_total[5m]))` |
| Disponibilité | `up{job="churn-api"}` |

## Tableau de bord Grafana (bonus)

Grafana est lancé avec la composition et se configure tout seul au démarrage : la source de données
Prometheus et le tableau de bord *churn-api : supervision du service* sont décrits dans `monitoring/grafana/`
(infrastructure as code, aucun réglage manuel). Il affiche la disponibilité, le débit, la latence p95,
la part d'abonnés à risque élevé et les requêtes par niveau de risque.

Ouvrir http://localhost:3000 (identifiant `admin`). Le mot de passe est lu dans le fichier `.env`,
qui n'est jamais versionné ; `.env.exemple` documente la variable `GRAFANA_MOT_DE_PASSE`.

## Versions et retour arrière

Les images sont publiées sur `ghcr.io/lnddxoxo/churn-api` (`1.0.0`, `1.1.0`, `latest`, `sha-…`).
Pour revenir à une version précédente :

    IMAGE=ghcr.io/lnddxoxo/churn-api:1.0.0 docker compose up -d --pull always api
    curl localhost:8000/sante          # version_app = v1.0.0