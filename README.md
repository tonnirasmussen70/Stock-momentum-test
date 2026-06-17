# Momentum Dashboard Cloud v1

Browserbaseret Streamlit-app til momentumrapport på ETF'er og aktier.

## Sådan lægges appen på Streamlit Cloud

1. Opret et nyt GitHub repository, fx `momentum-dashboard`.
2. Upload alle filer fra denne mappe til repository root:
   - `app.py`
   - `requirements.txt`
   - mappen `modules/`
3. Gå til Streamlit Community Cloud.
4. Vælg **Create app** / **Deploy an app**.
5. Vælg dit GitHub repository.
6. Sæt main file path til:

```text
app.py
```

7. Tryk **Deploy**.

## Brug

Når appen er online, uploader du dine Excel-filer direkte i browseren:

- AI_ETF.xlsx
- AI_Stock.xlsx
- AI_portfolio.xlsx

Tickerkoder skal helst være Yahoo Finance-kompatible.

## Vigtig note

Appen gemmer ikke data permanent i denne første version. Filerne behandles ved upload i sessionen.
