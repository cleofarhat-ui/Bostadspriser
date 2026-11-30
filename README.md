# Prisprognoser för svenska bostadsrätter

Grupparbete. Vi förutsäger slutpriset för svenska bostadsrätter med maskininlärning och undersöker vad som driver priserna: läge, storlek, avgift, byggnadens skick och styrräntan.

**Resultat i korthet:** Gradient Boosting är bäst (R² 0,96, typiskt fel ca 10 %), före Random Forest (R² 0,93), linjär regression (R² 0,85) och en enkel baslinje (R² 0,65). Modellen håller även när den tränas på 2015–2022 och testas på 2023. Läge är den viktigaste faktorn, följt av storlek.

## Innehåll

| Fil | Beskrivning |
|---|---|
| `bostadspriser.ipynb` | Hela analysen: EDA, statistiska tester, datarensning, modeller, utvärdering och tolkning |
| `sold.csv` | Kommunstatistik från [SökHem öppna data](https://sokhem.se/sv/statistik/oppna-data) (CC BY 4.0), används som extern kontroll |
| `TAB1151_sv.csv` | SCB:s statistik över sålda bostadsrätter, används för att kontrollera att datan är representativ |
| `swedish_policy_rate_json.md` | Riksbankens styrränta per dag 2015–2025 |
| `requirements.txt` | Python-paket som behövs |

## Data

Huvuddatan `properties.csv` (ca 360 MB) ligger **inte** i repot, eftersom GitHub inte tillåter filer över 100 MB.

1. Ladda ned `properties.csv` från: [bostadsbussen.se/sold/data](https://bostadsbussen.se/sold/data)
2. Lägg filen i samma mapp som notebooken. Notebooken klarar även en komprimerad `properties.csv.gz`.

## Installation

Installera paketen som behövs:

```bash
pip install -r requirements.txt
```

## Köra notebooken

Öppna notebooken i VS Code eller Jupyter och kör alla celler uppifrån (**Run All**). Körningen tar en stund (räkna med 10 minuter eller mer beroende på dator), mest för hyperparametersökningen och Random Forest. Går det långsamt eller tar slut på minne kan `RF_TRAIN_SIZE` och `TUNE_SIZE` sänkas i första kodcellen.

Sista avsnittet (10) tränar om slutmodellen på all data och sparar den som `housing_model.joblib`.

## Begränsningar

Prisnivån motsvarar slutet av 2023. Modellen känner inte till skick, renovering, planlösning, utsikt eller föreningens ekonomi, och det typiska felet är ca 10 %.

## Grupp

- Cleopas
- Nikola
