# Prix des carburants en France — médianes ouvertes

Prix **médians** des carburants en France, par jour et par mois, pour la France
entière, les régions et les départements. Calculés par [Quel Carbu](https://quelcarbu.fr/)
à partir des données officielles du ministère chargé de l'Économie
([prix-carburants.gouv.fr](https://www.prix-carburants.gouv.fr/)) et **mis à jour chaque jour**.

Les données brutes officielles sont publiées station par station, en XML, avec
des prix parfois aberrants et sans historique agrégé. Ce dépôt fournit des séries
prêtes à l'emploi : un CSV, une ligne par jour (ou mois), un prix en euros par litre.

## Fichiers

| Fichier | Contenu | Période |
|---|---|---|
| `data/quotidien/france.csv` | Prix médian quotidien, France | depuis le 1er janvier 2025 |
| `data/quotidien/regions.csv` | Prix médian quotidien par région | depuis le 1er janvier 2025 |
| `data/quotidien/departements-AAAA.csv` | Prix médian quotidien par département, un fichier par année | depuis le 1er janvier 2025 |
| `data/mensuel/france.csv` | Prix médian mensuel, France | depuis janvier 2007 |
| `data/mensuel/departements.csv` | Prix médian mensuel par département | depuis janvier 2007 |
| `data/instantane/prix.csv` | Distribution des prix au moment de la mise à jour : nombre de stations, min, p10, médiane, p90, max | dernier relevé |
| `data/ruptures/france.csv` | Stations en rupture de carburant chaque jour à midi, France | depuis le 1er janvier 2010 |
| `data/ruptures/departements-AAAA.csv` | Idem par département, un fichier par année | depuis le 1er janvier 2010 |
| `data/referentiel/` | Codes des carburants et des départements | — |
| `datapackage.json` | Description de tous les fichiers ([Frictionless Data](https://specs.frictionlessdata.io/data-package/)) | — |

Format commun : CSV UTF-8, séparateur virgule, point décimal, dates `AAAA-MM-JJ`
(jour en heure de Paris), prix en **euros par litre** avec 3 décimales.

Carburants : `gazole` (B7), `e10` (SP95-E10), `sp95`, `sp98`, `e85` (superéthanol), `gpl` (GPLc).

```csv
date,departement,carburant,prix_median
2026-12-05,69,gazole,2.039
```

## Méthode

- **Prix quotidien d'une station** : le dernier prix publié par la station ce jour-là ;
  sans nouveau relevé, le prix précédent est reconduit au plus **7 jours**, au-delà la
  station sort du calcul.
- **Médiane quotidienne** : médiane (rang le plus proche) des prix quotidiens des stations de la zone.
- **Médiane mensuelle** : médiane de tous les prix station × jour du mois ; publiée seulement
  si l'échantillon compte au moins 100 stations (France) ou 30 (département).
  Seuls les mois terminés sont publiés.
- **Instantané** : prix relevés depuis moins de 7 jours au moment de la mise à jour.
- **Ruptures** : nombre de stations en rupture temporaire d'un carburant chaque jour à **midi**
  (heure de Paris), reconstitué à partir des ruptures (début, fin) des archives officielles.
  Une rupture signalée depuis plus de 30 jours est considérée comme un carburant que la station
  ne vend plus, pas comme une pénurie. `stations_total` : stations ayant affiché un prix de ce
  carburant dans l'année ou signalé une rupture. Avant 2016 environ, les stations signalaient
  beaucoup moins leurs ruptures : les niveaux anciens sont sous-estimés.
- Le jour en cours n'est pas publié : la dernière date est celle de la veille.
- Les départements et régions d'outre-mer, où les prix sont réglementés, ne figurent
  pas dans les séries quotidiennes.

Pourquoi la médiane et pas la moyenne : quelques stations publient des prix aberrants
(erreurs de saisie) ; la médiane y est peu sensible.

## Utilisation

```python
import pandas as pd
url = "https://raw.githubusercontent.com/Quel-Carbu/prix-carburants-france/main/data/quotidien/france.csv"
df = pd.read_csv(url, parse_dates=["date"])
df[df.carburant == "gazole"].plot(x="date", y="prix_median")
```

## Licence et sources

Données sous [Licence Ouverte / Open Licence 2.0](https://www.etalab.gouv.fr/licence-ouverte-open-licence/) (Etalab) :
réutilisation libre, y compris commerciale, avec mention de la source.

Mention suggérée : *« Source : Quel Carbu (quelcarbu.fr), d'après prix-carburants.gouv.fr »*.

Sources :
- [Prix des carburants en France](https://donnees.roulez-eco.fr/opendata/instantane) — flux instantané et archives annuelles, ministère chargé de l'Économie, Licence Ouverte 2.0 ;
- [Flux instantané v2](https://data.economie.gouv.fr/explore/dataset/prix-des-carburants-en-france-flux-instantane-v2/) — ruptures, Licence Ouverte 2.0.

Ce dépôt ne contient que des agrégats ; pour les prix station par station, utilisez
directement les sources officielles ou [quelcarbu.fr](https://quelcarbu.fr/).

Une erreur, une question ? Ouvrez une *issue* ou écrivez-nous via [quelcarbu.fr/contact](https://quelcarbu.fr/contact).

---

**English.** Daily and monthly **median fuel prices in France** (national, regions,
departments; 2007 onwards for monthly, 2025 onwards for daily), computed by
[Quel Carbu](https://quelcarbu.fr/) from official government data and updated every day.
CSV, UTF-8, prices in EUR per litre. Licence Ouverte 2.0 (Etalab), compatible with CC BY 4.0.
