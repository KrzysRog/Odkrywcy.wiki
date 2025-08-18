### 1. Struktura pamięci

* **Ogólnie**

Ramtop->A800

| Co       | Gdzie |
|:----------|:-------|
| OS       | C000  |
| FNT      | BC00  |
| PMB      | B800  |
| CMCMus   | AFC2  |
| CMCRep   | A800  |



* **6 strona**  
600 - inicjalizacja TIMER2  
61B - wejście TIMER2  
658 - (CMCPROC) procedura obsługi CMC  
664 - (CMCINI) procedura inicjalizacji CMC (wektor i wpięcie VBL)  
67D-6E6 - WOLNE (69 bajtów)  
6E7 - flaga dla TIMER2  
6E8-6FF - ikony maski O2 i skafandrów  


* **PM256 - początek PMG**  
PM256+0 - ilość ludzi/sprzętu  
PM256+1-PM256+99 - szczegóły ludzi/sprzętu (maksymalnie 33 jednostki)  

    Dla każdej jednostki istnieje 3-bajtowy rekord:  
    ID | LOK | Stan  

* **PM256+100 (PMPL) - początek danych planety**  
PMPL+0 - COLPF0 (708)  
PMPL+1 - COLPF2 (710)  
PMPL+2 - COLPF2 (711)  
PMPL+3 - tło - COLPF1/COLBAK (709,712)  
PMPL+4 - COLPM0/1  
PMPL+5 - grawitacja  
PMPL+6 - atmosfera  
PMPL+7 - klimat  
PMPL+8 - geologia  
PMPL+9 - zasoby lokalne  
PMPL+10 - PMPL+57 - dane 24 pól planety

* **PM256+160-PMPL+281 - stałe parametry sprzętu/ludzi, terenu**  

* **PM256+283-PMPL+386 - display lista trybu 7 dla postępu ładowania listingu planet (DL=PM256+283)**  

* **PM256+1024 - początek danych fontów**  




### 2. Stałe

* Parametry ludzi i sprzętu

| ID | Nazwa       | Pochwycenie | Walka | Waga | Nośność | Szybkość |
|----|-------------|-----------|-----------|-----------|-----------|-----------|
| 1  | DOW         | 3         | 3         | 5         | 5         | 8         |
| 2  | LEK         | 3         | 2         | 6         | 5         | 6         |
| 3  | NAW         | 3         | 2         | 6         | 6         | 7         |
| 4  | INŻ         | 3         | 2         | 6         | 6         | 9         |
| 5  | ZWI         | 3         | 2         | 7         | 6         | 6         |
| 6  | NAU         | 4         | 2         | 6         | 5         | 6         |
| 7  | ŻOŁ         | 4         | 3         | 7         | 7         | 8         |
| 8  | SPECBOT     | 7         | 6         | 9         | 3         | 7         |
| 9  | REKONBOT    | 4         | 4         | 9         | 3         | 5         |
| 10 | TRANSBOT    | 1         | 2         | 9         | 9         | 5         |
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
| 0  | Równina     |
| 1  | Roślinność  |
| 2  | Góry        |
| 3  | Budowle     |
| 4  | Lawa        |
| 5  | Woda        |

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

* Geologia  

| Nr | Geologia       |
|----|--------------|
| 0  | Nieaktywna    |
| 1  | Aktywna  |


### 3. Procedury  

* Główny program

| Wiersz | Nazwa         |Wejście|Wyjście|Opis|
|--------|---------------|-------|-------|----|
| 1200   | INITGAME      |
| 1300   | GETNAME       |
| 1310   | CHAT          |
| 1330   | PRINTSLOW     |
| 1340   | INITPMG       |
| 1360   | OFFPMG        |
| 1400   | MISSPROTTAB   |
| 1450   | GETNOSN       |
| 1480   | GETNOSNTOT    |
| 1600   | BUILDOBJ      |
| 1630   | GETWAGA       |
| 1650   | GETWAGATOT    |
| 1670   | PRINTPROTSTAT |
| 1690   | MISSPROT      |
| 1900   | PRINTPROTROW  |
| 1960   | PRINTEMPTYCOL |
| 1980   | PRINTPROTCOL  |
| 2030   | PRINTCSR      |
| 2040   | CLRCSR        |
| 2050   | PRINTPROTROWS |
| 2070   | PROTSCROLLUP  |
| 2090   | PROTSCROLLDOWN|
| 2120   | PROTDET       |
| 2160   | GETWALKA      |
| 2180   | GETSZYBK      |
| 2210   | PLSCREEN      |
| 2250   | MAPSPRITES    |
| 2310   | PLTIME        |
| 2350   | CALCTIME      |
| 2400   | CALCHUM       |
| 2430   | RESCONT       |
| 2760   | TIMEON        |
| 2850   | WHERETO       |
| 3040   | ISPRESENT     |
| 3110   | REVIEW        |
| 3400   | PLREP         |
| 3600   | HUM0          |
| 3950   | STATE         |
| 4020   | GETSLOW       |
| 5000   | PLANET        |
| 5700   | INITPLANETS   |
| 5900   | STARSCREEN    |
| 6100   | STARTIME      |
| 6140   | HEXDIF        |
| 6230   | STARSPRITES   |
| 6300   | STIMEON       |
| 6450   | STREP         |
| 6600   | SNDPIK        |
| 6630   | SNDQ          |
| 6670   | SNDA          |
| 6700   | SNDROGER      |
| 6730   | SNDGSTART     |
| 6900   | DEALDAM       |
| 10000  | GAME          |
| 12210  | ENTERLST      |
| 12255  | SKAFIKO       |
| 20000  | HEXNET        |
| 21001  | EVENT         |


* Kosmos

| Wiersz | Nazwa         | Wejście|Wyjście|Opis|  
|--------|---------------|--------|-------|----|
| 29000   | STARSCREEN      |
|29170|STARTIME|
|29260|STARSPRITES|
|29350|STIMEON|
|29590|STREP|

### 4. Konfiguracja planet

* **planety.lst**

<pre>28900 DATA liczba_na_mapie,liczba_planet_w_puli  
28901 DATA model_ikonki,kolor_ikonki,nieużywany,nieużywany,ścieżka_do_pliku_z_listingiem_planety  
28902 DATA ...  
</pre>

Na przykład:  
<pre>28900 DATA 3,3
28901 DATA 0,0,2,000,D:GNC358.LST  
28902 DATA 1,1,1,000,D:SAHARIA.LST  
28903 DATA 3,0,2,000,D:FRAKT.LST</pre>


Modele ikonek planet:  
|Numer|Kształt|
|----|--------------|
| 0  | mała    |
| 1  | duża  |
| 2  | mała z księżycem   |
| 3  | duża z księżycem     |

|Numer|Kolor|
|----|----|
|0|niebieska|
|1|czerwona|

