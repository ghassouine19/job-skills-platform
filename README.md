# Job Skills Platform (Data Engineering + NLP + Dashboard)

Plateforme d’analyse d’offres d’emploi et d’extraction de compétences (skills) à partir de descriptions de jobs.

## Objectifs
- Ingestion d’offres d’emploi (dataset/API) vers une zone **RAW**
- Nettoyage/normalisation vers une zone **CLEAN / STAGING**
- Extraction automatique des **skills** via NLP (dictionnaire + regex, extensible)
- Dashboard **Streamlit** : Top skills, aperçu des offres, exploration par `raw_id`

---

## Architecture (RAW → STG → SKILLS)

### Tables PostgreSQL
- `raw_job_postings` : données brutes ingérées
- `stg_job_postings` : données nettoyées (titres/entreprises/locations normalisés)
- `job_skills` : skills extraites par offre

### Flux (MVP)
1. **Bootstrap / ingestion** → insert dans `raw_job_postings`
2. **Staging** → upsert dans `stg_job_postings`
3. **NLP skills extraction** → insert dans `job_skills`
4. **Streamlit app** → requêtes SQL + visualisations

---

## Prérequis
- Windows / Linux / macOS
- Python 3.10+ recommandé
- Docker Desktop (pour PostgreSQL)
- Git (optionnel)

---

## Démarrage rapide (local)

### 1) Cloner / créer le projet
Si tu as déjà le dossier, passe cette étape.

```bash
git clone <ton-repo>
cd job-skills-platform
```

### 2) Lancer PostgreSQL avec Docker
```bash
docker compose up -d
```

Le `docker-compose.yml` expose Postgres sur `localhost:5432`.

### 3) Créer et activer un environnement virtuel (venv)

#### Windows PowerShell
```powershell
py -3.10 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

#### Linux/macOS
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 4) Installer les dépendances
```bash
python -m pip install --upgrade pip
pip install pandas sqlalchemy psycopg2-binary python-dotenv streamlit plotly
```

> Note Streamlit/Protobuf (si tu as une erreur protobuf) :
```bash
pip install "protobuf<4,>=3.20.0"
```

### 5) Configurer les variables d’environnement
Créer un fichier `.env` à la racine :

```env
DATABASE_URL=postgresql+psycopg2://jobskills:jobskills@localhost:5432/jobskills
```

### 6) Bootstrap (seed + tables + extraction skills)
Ce script :
- crée les tables
- insère des offres de démo
- construit `stg_job_postings`
- extrait les skills vers `job_skills`

```bash
python etl/bootstrap_mvp.py
```

### 7) Lancer le dashboard
```bash
streamlit run app/app.py
```

Ouvre ensuite l’URL affichée dans le terminal (souvent `http://localhost:8501`).

---

## Structure du projet
```
job-skills-platform/
├─ app/
│  └─ app.py                  # dashboard Streamlit
├─ etl/
│  ├─ create_tables.py         # création table RAW (si utilisé)
│  ├─ load_csv_to_raw.py       # charge un CSV dataset vers RAW (optionnel)
│  └─ bootstrap_mvp.py         # script end-to-end MVP (recommandé)
├─ nlp/
│  ├─ create_skill_table.py    # création table skills (optionnel)
│  └─ extract_skills.py        # extraction skills (optionnel)
├─ data/
│  └─ raw/                     # datasets (optionnel)
├─ docker-compose.yml
├─ .env                        # non versionné (secrets)
└─ README.md
```

---

## Ajouter un vrai dataset (CSV) (optionnel)
1. Mets ton fichier ici : `data/raw/jobs.csv`
2. Mets à jour `CSV_PATH` dans `etl/load_csv_to_raw.py`
3. Lance :
```bash
python etl/load_csv_to_raw.py
```

Ensuite relance le staging + extraction (selon ta logique).

---

## Personnaliser la liste de skills
Dans `etl/bootstrap_mvp.py` tu peux enrichir la liste `SKILLS` :
- ajouter des technologies (ex: `snowflake`, `redshift`, `flink`, `scala`, `java`, etc.)
- ajouter des variantes (`powerbi` vs `power bi`)

> Astuce : pour un vrai projet, tu peux stocker les skills dans un fichier `skills.yml` ou une table `dim_skill`.

---

## Prochaines améliorations (Roadmap)
- ✅ Remplacer les données seed par une vraie source (API jobs + incrémental)
- ✅ Orchestration (Prefect/Airflow) + schedule
- ✅ dbt pour transformations + tests qualité
- ✅ Déduplication des offres (job_id + hash description)
- ✅ Géocodage/normalisation des locations
- ✅ Extraction skills plus avancée (spaCy EntityRuler, embeddings)
- ✅ Déploiement :
  - PostgreSQL sur Railway/Supabase
  - Streamlit sur Streamlit Community Cloud
  - Pipeline sur Render/Railway (cron) ou GitHub Actions

---

## Troubleshooting

### `No module named ...`
Tu n’es pas dans le bon venv. Vérifie :
```bash
python -c "import sys; print(sys.executable)"
```

### `FileNotFoundError: data/raw/jobs.csv`
Tu n’as pas mis de dataset ou le chemin est mauvais.
Utilise `etl/bootstrap_mvp.py` pour générer des données de démo.

### Erreur Streamlit Protobuf : `Descriptors cannot be created directly`
Fix :
```bash
pip install "protobuf<4,>=3.20.0"
```

---

## Licence
MIT (ou à définir).
