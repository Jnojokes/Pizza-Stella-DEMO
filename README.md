# Pizza Stella — Dashboard

Motion graphic di presentazione per il sistema Pizza Stella (manager, dipendente, kiosk).

Sito statico, zero dipendenze, zero build.

## Struttura

```
pizza-stella/
├── index.html           ← motion graphic
├── vercel.json          ← config Vercel
├── .gitignore
├── README.md
└── screenshots/         ← 12 screenshot PNG
    ├── dashboard.png
    ├── planner-turni.png
    └── ...
```

## Deploy su Vercel

### 1. Carica su GitHub

Svuota il repo esistente e carica il contenuto di **questa cartella** (non la cartella, il contenuto).

Il tuo repo deve avere `index.html` nella root, altrimenti Vercel risponde 404.

### 2. Importa su Vercel

New Project → Import Git Repository → seleziona il repo.

Nei settings di Vercel:

| Campo | Valore |
|---|---|
| Framework Preset | **Other** |
| Build Command | *(vuoto)* |
| Output Directory | *(vuoto)* |
| Install Command | *(vuoto)* |
| Root Directory | `./` |

### 3. Deploy

Click su **Deploy**. Vercel vede `index.html` e serve il sito. Dopo 10-20 secondi hai un URL tipo `pizza-stella.vercel.app`.

## Note

- I nomi dei file screenshot sono ASCII kebab-case (niente spazi, niente accenti). Questo evita problemi di encoding tra macOS (NFD) e Linux/Vercel (NFC).
- `vercel.json` imposta cache immutable di 1 anno sugli screenshot (per performance) e qualche security header.
- Il file è pensato per essere visualizzato da desktop principalmente, ma funziona anche da mobile con scroll snap TikTok-style.

## Testing locale

```bash
# Con Python
python3 -m http.server 8080
# apri http://localhost:8080

# Oppure con Node
npx serve .
```
