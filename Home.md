1. Struktura pamięci

**6 strona**
$0600 - inicjalizacja TIMER2
$061B - wejście TIMER2
$0658 - (CMCPROC) procedura obsługi CMC
$0664 - (CMCINI) procedura inicjalizacji CMC (wektor i wpięcie VBL)
$06E7 - flaga dla TIMER2
$06E8-$06FF - ikony maski O2 i skafandrów


**PM256 - początek PMG**  
PM256+0 - ilość ludzi/sprzętu  
PM256+1-PM256+99 - szczegóły ludzi/sprzętu  

Dla każdej jednostki istnieje 3-bajtowy rekord:  
ID | LOK | Stan  

PM256+100 (PMPL) - początek danych planety  
PMPL+0 - COLPF0  
PMPL+1 - COLPF1  
PMPL+2 - COLPF2  
PMPL+3 - COLBAK  
PMPL+4 - grawitacja  
PMPL+5 - klimat  
PMPL+6 - geologia  
PMPL+7 - zasoby lokalne  
PMPL+8-PMPL+31 - dane 24 pól planety

PM256+200 - parametry sprzętu i ludzi  

PM256+1014 - początek danych fontów  

2. Stałe

* Parametry ludzi i sprzętu

| ID | Nazwa       | Pochwycenie | Walka | Waga | Nośność | Szybkość |
|----|-------------|-----------|-----------|-----------|-----------|-----------|
| 1  | DOW         | 3         | 3         | 5         | 5         | 8         |
| 2  | LEK         | 3         | 2         | 6         | 5         | 6         |
| 3  | NAM         | 3         | 2         | 6         | 6         | 7         |
| 4  | INŻ         | 3         | 2         | 6         | 6         | 9         |
| 5  | ZWI         | 3         | 2         | 7         | 6         | 6         |
| 6  | NAU         | 4         | 2         | 6         | 5         | 6         |
| 7  | ŻOŁ         | 4         | 3         | 7         | 7         | 8         |
| 8  | SPECBOT     | 7         | 6         | 9         | 3         | 7         |
| 9  | REKONBOT    | 4         | 4         | 9         | 3         | 5         |
| 10 | TRANSBOT    | 1         | 2         | 9         | 3         | 5         |
| 11 | REPBOT      | 2         | 3         | 9         | 3         | 4         |
| 12 | LASER       | 4         | 8         | 2         |           |           |
| 13 | PARALIZER   | 5         | 2         | 2         |           |           |
| 14 | OGŁUSZACZ   | 6         | 4         | 1         |           |           |
| 15 | SPECNARZ    |           |           |           |           |           |
| 16 | APTECZKA    |           |           |           |           |           |
| 17 | DETEKTOR    |           |           |           |           |           |
| 18 | HOLAPARAT   |           |           |           |           |           |
| 19 | WSPINACZ    |           |           |           |           |           |
| 20 | NEURODETEKTOR |         |           |           |           |           |
| 21 | KLATKA-E    |           |           |           |           |           |

* Lokalizacja  

| LOK | Lokalizacja  |
|-----|--------------|
| 0   | BRAK         |
| 1   | Gwiazdolot   |
| 2   | Prom         |
| 3   | Ekspedycja   |
| 4   | Porzuć       |

* Stan

Człowiek - odporność  
Przedmiot - 0 (BRAK), 1 (USZKODZONY), 2 (OK)

* Teren

| Nr bitu| Teren       |
|----|-------------|
| 1  | Równina     |
| 2  | Roślinność  |
| 3  | Góry        |
| 4  | Budowle     |
| 5  | Lawa        |
| 6  | Woda        |

* Grawitacja

| Nr | Grawitacja      |
|----|-----------------|
| 1  | Niemal zerowa   |
| 2  | Niewielka       |
| 3  | Ziemska         |
| 4  | Duża            |
| 5  | Wielka          |

* Atmosfera  

| Nr | Atmosfera    |
|----|--------------|
| 1  | Brak         |
| 2  | Rozrzedzona  |
| 3  | Normalna     |
| 4  | Trująca      |
| 5  | Kwasowa      |

* Klimat

| Nr | Klimat       |
|----|--------------|
| 1  | Arktyczny    |
| 2  | Umiarkowany  |
| 3  | Tropikalny   |
| 4  | Pustynny     |
| 5  | Brak         |
