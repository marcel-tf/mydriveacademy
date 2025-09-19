# Deploying this Flask app to Render (step-by-step)

## 0) Clean your repo
- Delete any `.venv/` folder from the project root.
- Ensure the local SQLite file under `instance/` is **not** committed.

Add the provided `.gitignore` to keep those files out of git.

## 1) Add these files to your project root
- `requirements.txt`
- `Procfile`
- `gunicorn_config.py`
- `render.yaml` (optional, for Blueprint deploys)
- `.env.example` (for your reference; do not commit secrets)
- `init_db.py` (one-time DB initializer)

## 2) Commit to GitHub
```bash
git add .gitignore requirements.txt Procfile gunicorn_config.py render.yaml .env.example init_db.py
git commit -m "Production deploy: gunicorn + Postgres"
git push origin main
```

## 3) Create a Postgres database on Render
- If you use **render.yaml**, just click **New +** → **Blueprint** → select your repo. Render will create the web service and the DB and wire `DATABASE_URL` automatically.
- If creating manually:
  1. **New +** → **PostgreSQL** → pick a name (`mydriveacademy-db`).
  2. Wait for it to provision. Copy the **Internal Connection** string.
  3. On your Web Service (you'll create in the next step), set an env var **DATABASE_URL** to that string.

## 4) Create the Web Service
- **New +** → **Web Service** → Connect your GitHub repo.
- Runtime: Python (Render detects automatically).
- Build command: `pip install -r requirements.txt`
- Start command: `gunicorn app:app -c gunicorn_config.py`
- Add environment variable **SECRET_KEY** (use a long random value).
- Add environment variable **DATABASE_URL** if you didn't use Blueprint linking.

## 5) Initialize tables
One time only, open the **Shell** tab of your Web Service and run:
```bash
python init_db.py
```
You should see: `✅ Tables created in database.`

## 6) Open your URL
- Go to the web service URL Render gives you.
- Register a user, log in, and test completing activities. Progress will persist in Postgres.

## Notes
- Static files are served by Flask directly (`/static/...`). No extra CDN config is required.
- If you need to run on Railway instead: add Postgres, set `DATABASE_URL`, and use the same start command.
- To migrate data in the future, you may later add Alembic/Flask-Migrate; for now `db.create_all()` is sufficient.
