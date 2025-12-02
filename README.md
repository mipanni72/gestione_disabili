# Gestione Disabili / Archivio Libri

Questa applicazione Flask offre due insiemi di API:

1. **Gestione delle persone** basata su SQLAlchemy (SQLite di default, oppure database configurato via `DATABASE_URL`).
2. **Archivio dei libri** basato su Firebase Firestore.

## Requisiti

- Python 3.11+
- Dipendenze Python: `pip install -r requirements.txt`
- Per l'archivio libri è necessario un progetto Firebase con credenziali di servizio.

## Configurazione

Variabili d'ambiente principali:

- `DATABASE_URL` (opzionale): URI SQLAlchemy; se assente viene usato `sqlite:///personas.db`.
- `FIREBASE_CREDENTIALS` o `GOOGLE_APPLICATION_CREDENTIALS`: percorso al file JSON della service account Firebase. Se nessuna delle due è impostata, l'app proverà a usare le Application Default Credentials.

## Esecuzione locale

```bash
export FLASK_APP=app.py
export FLASK_ENV=development
# export FIREBASE_CREDENTIALS=/percorso/alla/service_account.json
# export DATABASE_URL=postgresql://user:pwd@host:5432/dbname
flask run --port 5000
```

## API Principali

### Anagrafica persone (SQL)

- `POST /api/persone`: crea una persona.
- `GET /api/persone`: elenca le persone.
- `GET /api/persone/ricerca?q=...`: ricerca per nome/cognome.
- `DELETE /api/persone/<id>`: elimina una persona.

### Archivio libri (Firestore)

- `POST /api/books`: crea un libro (campi obbligatori: `titolo`, `autore`).
- `GET /api/books`: elenca i libri; parametro facoltativo `q` filtra per titolo/autore.
- `GET /api/books/<id>`: dettaglio libro.
- `PATCH /api/books/<id>`: aggiorna i campi forniti.
- `DELETE /api/books/<id>`: elimina un libro.

## Note su Firebase

Il client Firestore viene inizializzato lazy alla prima richiesta: se le credenziali non sono configurate l'API libri restituisce `503 Firebase/Firestore non configurato`.
