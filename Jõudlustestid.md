# Testimise viis
Testimiseks kastuasime [Load Impact](https://loadimpact.com/) veebiteenust. Testid tehti nii Põhja-Ameerika serveritest kui ka Euroopa serveritest. Testidel oli kuni 50 virtuaalset kasutajat, mis viis minutit iga viie sekundi tagant tegid päringuid. Päringuid tehti avalikele lehtedele [eucolus.com](eucolus.com) ja [eucolus.com/statistics](eucolus.com/statistics). Esimene testis tavalist lehte ja teine rohkem lehe hilisemate GET päringute tegemist.

# Testimine

### Ameerika Ühendriikide server

![us_stress_test](https://raw.githubusercontent.com/Teras23/poll_application/development/docs/us_stress_test.png)

### Euroopa server

![eu_stress_test](https://raw.githubusercontent.com/Teras23/poll_application/development/docs/eu_stress_test.png)

### Serveri andmed

Testimise periood algas kella kümnest, sellele eelnevad andmed ei ole testimisega seotud, kuid neid ei olnud võimalik eemaldada graafikust.

![server_stress_test](https://raw.githubusercontent.com/Teras23/poll_application/development/docs/server_stress_test.png)

# Järeldused
Ameerika Ühendriikide serveri reaktsiooniaeg oli terve testimise perioodi jooksul stabiilselt 1,3s läheduses. Euroopa serverite testide reaktsiooniaeg oli keskmiselt umbes 250ms tõustes maksimaalselt 320ms juurde. Kuna mõlemate testimiste perioodi jooksul reaktsiooniaeg dramaatiliselt ei tõusnud, siis võib järeldada, et serveris _bottleneck_'e ei leidu. Seda on näha ka serveri statistikavaatest, kus protsessori koormus tõusis maksimaalselt 30% peale.