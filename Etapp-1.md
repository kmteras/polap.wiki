| Ülesanne | Etapp | Punktid |
| --- | --- | --- |
| Rakenduse koodirepositooriumi üles seadmine | 1. | 1p |
| Prototüüp | 1. | 3p |
| Projektiplaan | 1. | 5p |
| Rakenduse ülesseadmine testkeskkonda | 2. | 6p | 
| Andmete salvestamine andmebaasi | 3. | 1,4p |
| Andmebaasi andmete esitamine (sh. JOIN lause) | 3. | 1,4p |
| Agregeeritud andmete esitamine | 3. | 1,4p |
| AJAX kasutamine | 4. | 4.8p |
| Külastajate statistika kogumine | 5. | 10.8p |

Projekteeritud punktid: 34.8p
  
## Andmete salvestamine andmebaasi
[link](https://github.com/Teras23/poll_application/blob/01c19ab15f1ed0dd70e18148e56de8f49ba70f82/src/main/java/com/eucolus/poll/Repositories/RequestOSRepository.java#L23)  
Kutsutakse välja iga requesti puhul veebiserverisse, kui sellist OS juba lisatud ei ole.

## Andmete esitamine andmebaasist
[link](https://github.com/Teras23/poll_application/blob/01c19ab15f1ed0dd70e18148e56de8f49ba70f82/src/main/java/com/eucolus/poll/Repositories/RequestRepository.java#L24)  

## Andmebaasi andmete esitamine 
[link](https://github.com/Teras23/poll_application/blob/01c19ab15f1ed0dd70e18148e56de8f49ba70f82/src/main/java/com/eucolus/poll/Repositories/RequestRepository.java#L24)  

## AJAX kasutamine
[link](https://github.com/Teras23/poll_application/blob/master/src/main/resources/static/js/statistics.js)  
Graafikud luuakse javascriptis andmete järgi, mis saadakse kätte eraldi päringuga.

## Külastajate statistika kogumine
[link](http://eucolus.com/statistics)  
Iga päringuga salvestatakse, päringu aeg, ip, browseri tüüp, operatsioonisüsteemi tüüp ja kuhu päring tehti.