# Detekcia podvodných transakcií

Projekt prepája strojové učenie s analýzou pracovnej záťaže vyšetrovateľov. Na dátach s 1,85 milióna transakcií som skúmala, koľko transakcií musí dvojčlenný tím denne preveriť, aby zachytil aspoň 75 % celkovej sumy podvodných transakcií.

## Postup riešenia

- Preskúmala som transakčné vzorce a nevyváženosť dát: podvodné transakcie tvorili iba 0,52 % záznamov.
- Vytvorila som nové vstupné premenné vrátane hodiny transakcie, dňa v týždni, veku klienta a vzdialenosti medzi klientom a obchodníkom.
- Vytvorila a porovnala som modely Decision Tree a Random Forest s časovým rozdelením dát: rok 2019 na trénovanie, január až jún 2020 na validáciu a júl až december 2020 na testovanie.
- Na validačných dátach som vybrala prahové hodnoty na vytváranie upozornení a vyhodnotila zachytenú podvodnú sumu, precision a pracovnú záťaž tímu v čase.

## Výsledky

Random Forest dosiahol na validačných dátach F1 skóre 0,851 pre podvodné transakcie, zatiaľ čo Decision Tree dosiahol 0,795.

Výsledky Random Forest na testovacích dátach pri vybraných prahových hodnotách:

| Prah | Podiel zachytenej podvodnej sumy | Priemer upozornení denne pre tím | Precision |
|---|---:|---:|---:|
| 0,72 | 75,01 % | 7,30 | 97,02 % |
| 0,54 | 84,56 % | 8,50 | 93,41 % |
| 0,41 | 89,13 % | 9,39 | 89,35 % |

Precision vyjadruje podiel skutočných podvodov medzi označenými transakciami.

Pri prahu 0,72 model splnil celkový cieľ 75 % pri priemernej záťaži 3,65 prípadu na vyšetrovateľa za kalendárny deň. Maximum pre celý tím bolo 28 upozornení za deň. V štyroch zo šiestich testovacích mesiacov však zachytený podiel klesol pod 75 %, čo poukazuje na potrebu priebežného sledovania výkonu modelu.
