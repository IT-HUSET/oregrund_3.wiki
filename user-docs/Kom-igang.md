# Kom igång

Appen består av två delar som behöver köra samtidigt: en backend (Python) som läser in och
räknar på data, och en frontend (webbläsare) som visar resultatet.

## Förutsättningar

- Python installerat, för backend.
- Node.js installerat, för frontend.
- Repot klonat lokalt, med `data/`-mappen (handelslängder) och konstruktionsunderlaget på plats.

## 1. Starta backend

I mappen `backend/`:

```
uvicorn app.main:app --reload --port 8000
```

Backend läser in konstruktionsunderlaget vid start. Du kan verifiera att den svarar genom att
öppna `http://localhost:8000/docs` i webbläsaren — där finns en interaktiv API-dokumentation
(Swagger UI).

## 2. Starta frontend

I mappen `frontend/`:

```
npm run dev
```

Öppna sedan `http://localhost:5173` i webbläsaren. Frontend pratar automatiskt med backend på
port 8000 — du behöver inte ställa in något själv.

## Vad du ska se

När sidan har laddat visas fliken **Materialbehov** med en tabell fylld med rader direkt — inget
mer att klicka på för att komma igång. Om tabellen är tom eller sidan visar ett felmeddelande,
se [Felsökning](#felsökning) nedan.

## Felsökning

| Symptom | Trolig orsak |
|---|---|
| Sidan visar "Kunde inte läsa /api/bom: ..." | Backend körs inte, eller körs på fel port. Kontrollera att `uvicorn`-kommandot ovan fortfarande kör i sin terminal. |
| Tom sida / inget svar alls i webbläsaren | Frontend-servern (`npm run dev`) körs inte. |
| Tabellen laddar men är väldigt långsam | Normalt vid första laddning — konstruktionsunderlaget innehåller 731 poster som backend parsar vid uppstart. Ladda om sidan efter att backend har startat klart. |

Stäng ner en server genom att trycka `Ctrl+C` i dess terminal.
