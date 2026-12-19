# Telco Customer Churn

Ovaj projektni zadatak izradile smo u okviru predmeta **Mašinsko učenje** u prvom semestru master studija na Odsjeku za računarstvo i informatiku Elektrotehničkog fakulteta Univerziteta u Sarajevu (UNSA).

Predviđanje odlaska korisnika telekomunikacijskog operatera na osnovu ugovora, usluga i troškova. Od 7.043 korisnika u skupu, njih 1.869 napustilo je operatera.

[Izvještaj (PDF)](docs/izvjestaj.pdf) · [Poređenje modela](notebooks/04-ansambli.ipynb) · [Pokretanje](#pokretanje)

## Rezultati

Model odabran na validaciji prepoznao je **248 od 374 odlaska** na testnom skupu. Kombinuje predikcije XGBoosta (75%) i ansambla stabala (25%) uz prag 0,63.

| Model | F1 na validaciji | F1 na testu |
|---|---:|---:|
| Stablo odlučivanja | 0,624 | 0,626 |
| XGBoost | 0,651 | 0,625 |
| XGBoost + Bagging, jednake težine | 0,653 | **0,642** |
| XGBoost + Bagging, odabrane težine | **0,659** | 0,632 |

Za svaki model prag je odabran na validacijskom skupu prema F1-mjeri za klasu `Churn = Yes`. Jednake težine dale su najbolji rezultat na testu. Zadržale smo izbor s validacije jer je testni skup već korišten u ranijim eksperimentima.

## Analiza i modeli

1. [Priprema podataka](notebooks/01-data-analysis-and-preprocessing.ipynb) — raspodjele, korelacije, nedostajuće vrijednosti i kodiranje.
2. [Stablo odlučivanja](notebooks/02-decision-tree.ipynb) — balansiranje klasa, obrezivanje i važnost atributa.
3. [XGBoost](notebooks/03-xgboost.ipynb) — pretraga 216 konfiguracija i izbor praga.
4. [Ansambli](notebooks/04-ansambli.ipynb) — poređenje devet konfiguracija i analiza grešaka.

## Pokretanje

Za rad u JupyterLabu potreban je Python 3.12. Preuzmite [Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) i sačuvajte CSV kao `data/telco.csv`. Ako folder `data` ne postoji, kreirajte ga.

U glavnom folderu projekta pokrenite sljedeće naredbe u PowerShellu.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m jupyterlab
```

Svaki notebook možete pokrenuti zasebno. U Google Colabu učitajte `telco.csv` u `/content`. Za ponavljanje eksperimenata koristite [verzije biblioteka iz projekta](requirements.txt).

## Autorice

Maida Biber · Nejla Ćenanović · Elvedina Halilović

Elektrotehnički fakultet Univerziteta u Sarajevu · Mašinsko učenje · 2026/2027.
