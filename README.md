# Predviđanje odlaska korisnika telekomunikacijskog operatera

Možemo li na osnovu ugovora, korištenih usluga i mjesečnih troškova prepoznati korisnike koji će napustiti operatera? Na skupu **Telco Customer Churn** uporedile smo stablo odlučivanja, XGBoost i nekoliko načina kombinovanja modela.

[Izvještaj u PDF-u](docs/izvjestaj.pdf) · [Rezultati eksperimenata](notebooks/04-ansambli.ipynb) · [Pokretanje](#pokretanje)

## Rezultati

Od 7.043 korisnika, njih 1.869 (26,54%) napustilo je operatera. Za izbor modela koristile smo F1-mjeru za klasu `Churn = Yes`. Ponderisani ansambl odabran na validaciji prepoznao je **248 od 374 stvarna odlaska** na testnom skupu. Propustio je 126 odlazaka i dao 163 lažno pozitivna upozorenja.

| Model | Prag | F1 na validaciji | F1 na testu | ROC-AUC na testu |
|---|---:|---:|---:|---:|
| Stablo odlučivanja | 0,56 | 0,624 | 0,626 | 0,838 |
| XGBoost | 0,63 | 0,651 | 0,625 | 0,843 |
| Bagging stabala | 0,63 | 0,643 | 0,639 | 0,846 |
| XGBoost + Bagging (50% / 50%) | 0,62 | 0,653 | **0,642** | 0,847 |
| XGBoost + Bagging (75% / 25%) | 0,63 | **0,659** | 0,632 | 0,846 |

Najviši testni F1 ostvarila je kombinacija s jednakim težinama. Zadržale smo model odabran na validaciji jer bi naknadni izbor prema testnom rezultatu uticao na procjenu uspješnosti. Testni skup korišten je i u ranijim eksperimentima, pa rezultate treba tumačiti u okviru ove podjele.

![F1, Cohenova kappa i ROC-AUC za svih devet konfiguracija](docs/rezultati.png)

## Redoslijed čitanja

| Notebook | Sadržaj |
|---|---|
| [01 · Analiza i priprema podataka](notebooks/01-priprema.ipynb) | Raspodjele, povezanost atributa, nedostajuće vrijednosti, kodiranje i skaliranje |
| [02 · Stablo odlučivanja](notebooks/02-decision-tree.ipynb) | Prenaučenost, balansiranje klasa, obrezivanje i važnost atributa |
| [03 · XGBoost](notebooks/03-xgboost.ipynb) | Pretraga 216 konfiguracija i izbor praga odluke |
| [04 · Ansambli](notebooks/04-ansambli.ipynb) | Soft voting, stacking, bagging, Random Forest, optimizacija težina i McNemarov test |

Svaki notebook učitava podatke samostalno. U prvom smo ispitale uklanjanje 22 ponovljena zapisa i podjelu 80/20. U modeliranju smo zadržale svih 7.043 korisnika jer se iza istih vrijednosti atributa nalaze različiti identifikatori. Stratifikovana podjela daje 4.225 primjera za trening i po 1.409 za validaciju i testiranje.

U drugom notebooku stablo pri standardnom pragu 0,50 postiže testni F1 od 0,621. U četvrtom notebooku za isto stablo odabran je prag 0,56, pa je F1 u tabeli 0,626.

## Pokretanje

Prije pokretanja provjerite da se datoteka [Telco Customer Churn](data/README.md) nalazi na putanji `data/telco.csv`.

Za lokalno pokretanje koristite Python 3.12. U glavnom folderu repozitorija otvorite PowerShell i pokrenite sljedeće naredbe.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m jupyterlab
```

U JupyterLabu otvorite željeni notebook iz foldera `notebooks` i pokrenite ćelije redom. Koristite [navedene verzije biblioteka](requirements.txt) jer se pri promjeni verzije XGBoosta mogu promijeniti predikcije i odabrane težine ansambla.

U Google Colabu otvorite željeni notebook i učitajte datoteku `telco.csv` u `/content`. Povezivanje s Google Driveom nije potrebno.

## Tim

Maida Biber · Nejla Ćenanović · Elvedina Halilović

Mašinsko učenje, Elektrotehnički fakultet Univerziteta u Sarajevu, akademska 2026/2027. godina.
