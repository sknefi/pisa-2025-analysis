# PISA 2025 – analýza žiackych dát

Tímový projekt skúma súvislosti rodinného zázemia, motivácie a používania AI
s výsledkami žiakov. Vojtěch a Ondřej skúmajú prírodovedné skóre Science,
Filip digitálne riešenie problémov CMPS.

## 1. Čo potrebujete

- **Python 3.11** a internet na stiahnutie dát a knižníc.
- Rozbalený projekt alebo kópiu [repozitára](https://github.com/sknefi/pisa-2025-analysis).
  Pri kontrole odovzdania použite commit uvedený v odovzdávacích informáciách.
- Miesto na pôvodný SAV (približne 2,17 GB), Parquet (približne 1 GB) a knižnice.

Všetky príkazy nižšie spúšťajte z hlavného priečinka projektu, kde sú
`README.md` a `requirements.txt`.

## 2. Stiahnutie dát

1. Otvorte [oficiálnu databázu OECD PISA 2025](https://www.oecd.org/en/data/datasets/pisa-2025-database.html#data).
2. V časti **Data** kliknite na **Download the datasets** a vyplňte prístupový formulár OECD.
3. Stiahnite **Student questionnaire vo formáte SPSS**. Ak je v ZIP archíve, rozbaľte ho.
4. Súbor `CY09_MS_STU_PUF.sav` vložte do:

   ```text
   data/raw/CY09_MS_STU_PUF.sav
   ```

Veľké dáta nie sú súčasťou Git repozitára. Každý si ich získava z OECD podľa
jeho podmienok prístupu. SPSS netreba inštalovať, súbor načíta Python.

Použitý zdroj obsahuje **755 721 riadkov a 885 premenných**. Pre zhodu výsledkov
musí ísť o rovnakú verziu dát. Jej kontrolný súčet SHA-256 je:

```text
6f6fa1e1ecce23d39183d44ec82ba05b245fe88a2416c8d8dc1b016d556fc379
```

## 3. Príprava a spustenie

Vyberte príkazy pre svoj systém. Vytvoria prostredie, nainštalujú knižnice,
pripravia dáta a otvoria JupyterLab.

**Windows – PowerShell:**

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m ipykernel install --sys-prefix --name pisa-2025 --display-name "Python (pisa-2025)"
.\.venv\Scripts\python.exe src/prepare_data.py
.\.venv\Scripts\python.exe -m jupyterlab
```

**macOS / Linux:**

```bash
python3.11 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m ipykernel install --sys-prefix --name pisa-2025 --display-name "Python (pisa-2025)"
.venv/bin/python src/prepare_data.py
.venv/bin/python -m jupyterlab
```

Prevod dát môže trvať niekoľko minút. Vytvorí dva súbory:

- `data/processed/student_full.parquet` – všetky pôvodné riadky a premenné,
- `data/processed/student_full_metadata.json` – popisy premenných, kódy a verzia zdroja.

**Parquet sa pripravuje iba raz**, nie pred každou analýzou. Výber krajín,
čistenie a kategorizáciu vykonávajú jednotlivé notebooky. Pôvodný SAV sa nemení.

Pri ďalšom spustení stačí posledný príkaz pre JupyterLab. Ak sa zmenil
`requirements.txt`, najprv zopakujte inštaláciu knižníc.

## 4. Analýzy

V JupyterLab otvorte notebook z priečinka `notebooks/`, vyberte jadro
**Python (pisa-2025)** a použite **Kernel → Restart Kernel and Run All Cells**.
Notebooky analýz sú samostatné, netreba ich spúšťať v číselnom poradí.

| Autor a téma | Blok 1: kontingenčná tabuľka, 4ft, SD4ft, CF | Blok 2: modely a vysvetlenia |
| --- | --- | --- |
| Vojtěch – rodinné zázemie | [03_vojtech_rodinne_zazemi_blok1.ipynb](notebooks/03_vojtech_rodinne_zazemi_blok1.ipynb) | [07_vojtech_rodinne_zazemi_blok2.ipynb](notebooks/07_vojtech_rodinne_zazemi_blok2.ipynb) |
| Ondřej – motivácia a učenie | [04_ondrej_blok1.ipynb](notebooks/04_ondrej_blok1.ipynb) | [05_ondrej_blok2.ipynb](notebooks/05_ondrej_blok2.ipynb) |
| Filip – AI a digitálne problémy | [06_filip_ai_digitalne_problemy.ipynb](notebooks/06_filip_ai_digitalne_problemy.ipynb) | [08_filip_ai_digitalne_problemy_blok2.ipynb](notebooks/08_filip_ai_digitalne_problemy_blok2.ipynb) |

Notebooky `01` a `02` slúžia na zoznámenie s dátami a Parquetom.
Výsledky, interpretácie a kontroly sú v notebookoch. Ondřejove a Filipove
analýzy navyše ukladajú grafy a tabuľky do `outputs/`.

## 5. Kde čo nájdete

- `src/prepare_data.py` – prevod pôvodných dát do Parquetu.
- `data/reference/PISA2025_Codebook.xlsx` – významy premenných a odpovedí.
- `notebooks/` – kód analýz a vysvetlenia jednotlivých krokov.
- `outputs/` – vygenerované výsledky a kontroly; vznikajú lokálne, Git ich ignoruje.
- `archive/` – staršie súbory, ktoré aktuálne analýzy nepotrebujú.

Ak chýba knižnica, overte zvolené jadro a zopakujte inštaláciu z
`requirements.txt`. Ak chýbajú dáta, skontrolujte ich umiestnenie a dokončite
prevod. Parquet a metadata JSON musia pochádzať z rovnakého prevodu.
