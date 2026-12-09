# Predviđanje zadovoljstva putnika u avio-saobraćaju

Projekat iz predmeta **Uvod u nauku o podacima**. Na osnovu ankete o zadovoljstvu putnika analiziramo koji su faktori najviše povezani sa zadovoljstvom letom i gradimo model koji predviđa da li će putnik biti zadovoljan (*Satisfied*) ili nezadovoljan (*Not Satisfied*).

**Autori:** Đorđe Jovanović, Dušan Filipović, Milica Jevtić

## Podaci

Korišćen je skup [Airline Satisfaction Data](https://www.kaggle.com/datasets/arseniyshutko/binary-aviation-satisfaction-129k) sa platforme Kaggle: 129.880 putnika i 22 kolone (demografski podaci, podaci o letu, kašnjenja i ocene 13 usluga na skali 1–5, gde 0 znači da usluga nije ocenjena). Ciljna promenljiva je `satisfaction`.

Fajl `data.csv` treba smestiti u folder `data/`.

## Struktura repozitorijuma

```
├── data/
│   ├── data.csv                  # originalni skup podataka (Kaggle)
│   ├── airline_cleaned.csv       # očišćeni skup (pravi ga izveštaj)
│   └── results/                  # keširani rezultati sporih koraka (.rds)
├── model/
│   ├── gbm_produkcija.rds            # glavni model (sa ocenama usluga)
│   └── gbm_produkcija_bez_ocena.rds  # pomoćni model (bez ocena usluga)
├── reports/
│   ├── airline_satisfaction.Rmd  # kompletan izveštaj (kod + tekst)
│   └── airline_satisfaction.html # generisani izveštaj
├── produkcija.R                  # samostalno korišćenje modela
└── README.md
```

## Tok rada

1. **Pregled i čišćenje podataka:** ujednačavanje zapisa kategorija, konverzija u faktore, popunjavanje 393 nedostajuće vrednosti kašnjenja pri dolasku kašnjenjem pri polasku istog leta.
2. **Eksplorativna analiza:** univarijantna i bivarijantna analiza, hi-kvadrat test nezavisnosti i Cramerov V.
3. **Inženjering obeležja:** kategorije kašnjenja, starosti i dužine leta, razlika kašnjenja (`Delay_Difference`), broj neocenjenih usluga (`Not_Rated_Count`) i zbirne ocene usluga.
4. **Multivarijantna analiza:** Spearmanova korelacija, analiza glavnih komponenti (PCA) sa varimax rotacijom, provera multikolinearnosti (VIF) i provera interakcija.
5. **Modelovanje:** logistička regresija, drvo odlučivanja, random forest i gradient boosting, svaki na četiri varijante skupa promenljivih; podela 80/20 i podešavanje parametara unakrsnom validacijom ili OOB greškom.
6. **Model za produkciju:** funkcije za pripremu podataka novog putnika i predviđanje.

## Glavni rezultati

| Model | Tačnost | AUC |
|---|---|---|
| Gradient boosting (pojedinačne ocene) | 0,962 | 0,995 |
| Random forest (pojedinačne ocene) | 0,962 | 0,994 |
| Drvo odlučivanja (pojedinačne ocene) | 0,952 | 0,989 |
| Logistička regresija (pojedinačne ocene) | 0,908 | 0,969 |
| Gradient boosting bez ocena usluga | 0,804 | 0,870 |

Zadovoljstvo je najjače povezano sa svrhom putovanja, klasom leta, lojalnošću i ocenama usluga, posebno online ukrcavanjem. Poslovnim i ličnim putnicima nisu važne iste stvari: poslovnim putnicima su važni klasa, kabina, osoblje i digitalni koraci, a putnicima na ličnim putovanjima organizacija putovanja.

## Pokretanje

Potreban je R (verzija 4.x) i paketi:

```r
install.packages(c("tidyverse", "rpart", "rpart.plot", "randomForest", "gbm", "rmarkdown"))
```

Izveštaj se pokreće otvaranjem `reports/airline_satisfaction.Rmd` u RStudiju i klikom na **Knit** (preporučeno: *Knit to HTML*).

## Korišćenje modela

Modeli se mogu koristiti bez pokretanja izveštaja, preko skripte `produkcija.R`:

```r
source("produkcija.R")

novi_putnik <- data.frame(
  Gender = "Female", Customer_Type = "Loyal Customer", Age = 45,
  Type_of_Travel = "Business Travel", Class = "Business",
  Flight_Distance = 1800, Departure_Delay_in_Minutes = 0,
  Inflight_wifi_service = 4, Departure_Arrival_time_convenient = 4,
  Ease_of_Online_booking = 4, Gate_location = 3, Food_and_drink = 5,
  Online_boarding = 5, Seat_comfort = 5, Inflight_entertainment = 5,
  On_board_service = 5, Leg_room_service = 4, Baggage_handling = 5,
  Checkin_service = 4, Cleanliness = 5
)

predict_satisfaction(novi_putnik)            # glavni model
predict_satisfaction_bez_ocena(novi_putnik)  # procena pre ankete
```

- Ocene usluga su celi brojevi od 0 do 5, gde 0 znači da usluga nije ocenjena.
- `Arrival_Delay_in_Minutes` nije obavezna; ako nedostaje, koristi se kašnjenje pri polasku.
- Glavni model procenjuje zadovoljstvo na osnovu već popunjene ankete; model bez ocena služi samo kao gruba procena pre ankete.

## Ograničenja

- Ocene usluga i zadovoljstvo potiču iz iste ankete, pa glavni model ne predviđa zadovoljstvo unapred.
- Model je osetljiv na broj neocenjenih usluga.
- Eksplorativna analiza i PCA rađeni su pre podele na trening i test skup.

## Literatura

1. Materijali sa predavanja i vežbi iz predmeta Uvod u nauku o podacima.
2. Opis skupa podataka na Kaggle-u: https://www.kaggle.com/datasets/arseniyshutko/binary-aviation-satisfaction-129k
3. Dokumentacija R paketa `tidyverse`, `rpart`, `rpart.plot`, `randomForest` i `gbm`.
4. Wikipedia: Cramér's V, Principal component analysis, Varimax rotation, Akaike information criterion, Pseudo-R-squared.