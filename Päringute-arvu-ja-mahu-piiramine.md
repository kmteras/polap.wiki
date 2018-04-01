# Esialgne
### Google PageSpeed
Mobile Optimization: 95/100  
Desktop Optimization: 76/100
#### Soovitus  
Enable compression  

---
### WebSiteOptimization

Object type | Size (bytes) | Download @ 56K (seconds) | Download @ T1 (seconds)
-- | -- | -- | --
HTML: | 3898 | 0.98 | 0.22
HTML Images: | 22022 | 4.59 | 0.32
CSS Images: | 0 | 0.00 | 0.00
Total Images: | 22022 | 4.59 | 0.32
Javascript: | 255369 | 51.29 | 1.75
CSS: | 141278 | 28.76 | 1.35
Multimedia: | 0 | 0.00 | 0.00
Other: | 0 | 0.00 | 0.00

Connection Rate | Download Time
-- | --
14.4K | 328.91 seconds
28.8K | 165.16 seconds
33.6K | 141.76 seconds
56K | 85.62 seconds
ISDN 128K | 27.19 seconds
T1 1.44Mbps | 3.64 seconds

#### Soovitus  
Consider compressing your textual content (XHTML, JavaScript, etc.) with mod_gzip or similar products.

---
### Pingdon
#### Soovitus 
The following cacheable resources have a short freshness lifetime. Specify an expiration at least one week in the future for the following resources:
https://fonts.googleapis.com/icon?family=Material+Icons

# Pärastine 
### Google PageSpeed
Mobile Optimization: 100/100  
Desktop Optimization: 100/100

---
### WebSiteOptimization

Object type | Size (bytes) | Download @ 56K (seconds) | Download @ T1 (seconds)
-- | -- | -- | --
HTML: | 1417 | 0.48 | 0.21
HTML Images: | 22022 | 4.59 | 0.32
CSS Images: | 0 | 0.00 | 0.00
Total Images: | 22022 | 4.59 | 0.32
Javascript: | 70424 | 14.44 | 0.77
CSS: | 21732 | 4.93 | 0.72
Multimedia: | 0 | 0.00 | 0.00
Other: | 0 | 0.00 | 0.00

Connection Rate | Download Time
-- | --
14.4K | 90.99 seconds
28.8K | 46.20 seconds
33.6K | 39.80 seconds
56K | 24.44 seconds
ISDN 128K | 8.46 seconds
T1 1.44Mbps | 2.01 seconds


#### Soovitus  

SCRIPT_SIZE - Warning! The total size of external your scripts is 70424 bytes, which is over 20K. Consider optimizing your JavaScript for size, combining them, and using HTTP compression where appropriate for any scripts placed in the HEAD of your documents. You can substitute CSS menus for JavaScript-based menus to minimize or even eliminate the use of JavaScript.  

CSS_SIZE - Warning! The total size of your external CSS is 21732 bytes, which is over 20K. Consider optimizing your CSS for size by eliminating whitespace, using shorthand notation, and combining multiple CSS files where appropriate. By using labeled container cells and descendant selectors you can target chunks of HTML content efficiently without the need to embed extra claases and styles.  

---
### Pingdon
#### Soovitus 
The following cacheable resources have a short freshness lifetime. Specify an expiration at least one week in the future for the following resources:
https://fonts.googleapis.com/icon?family=Material+Icons

# Kokkuvõte
### Google PageSpeed  
Mobile Optimization: 95/100 -> 100/100  
Desktop Optimization: 76/100 -> 100/100  
Peale _compression_'i sisselülitamist andis Google PageSpeed maksimaalse punktisumma ja selle poolest ei ole enam midagi teha allalaadimiskiiruse suurendamiseks.

### WebSiteOptimization

Object type | Size (bytes) (esialgne) | Size (bytes) (pärastine) | Download @ 56K (seconds) (esialgne) | Download @ 56K (seconds) (pärastine) | Download @ T1 (seconds) (esialgne)  | Download @ T1 (seconds) (pärastine)
-- | -- | -- | -- | -- | -- | --
HTML: | 3898 | 1417 | 0.98 | 0.48 | 0.22  | 0.21
HTML Images: | 22022 | 22022 | 4.59 | 4.59 | 0.32  | 0.32
CSS Images: | 0 | 0 | 0.00 | 0.00 | 0.00 | 0.00
Total Images: | 22022 | 22022 | 4.59 | 4.59 | 0.32  | 0.32
Javascript: | 255369 | 70424 | 51.29 | 14.44 | 1.75  | 0.77
CSS: | 141278 | 21732 | 28.76 | 4.93 | 1.35 | 0.72
Multimedia: | 0 | 0 | 0.00 | 0.00 | 0.00 | 0.00
Other: | 0 | 0 | 0.00 | 0.00 | 0.00 | 0.00

Connection Rate | Download Time (esialgne) | Download Time (pärastine)
-- | -- | -- 
14.4K | 328.91 seconds | 90.99 seconds
28.8K | 165.16 seconds | 46.20 seconds
33.6K | 141.76 seconds | 39.80 seconds
56K | 85.62 seconds | 24.44 seconds
ISDN 128K | 27.19 seconds | 8.46 seconds
T1 1.44Mbps | 3.64 seconds | 2.01 seconds

_Compression_'i sisselülitamine vähendas Javascript failide suurust 3,6 korda ja CSS failid suurust 6,5 korda. Selle tulemusel vähenesid ka allalaadimiskiirused 1,8-3,6 korda. WebSiteOptimizaton hoiatas, et Javascripti failide ja CSS failide suurused on liiga suured. Kuna tegemist on Materialize ja jQuery Javascript ja CSS failidega, siis nende suurust vähendama ei hakanud. On küll võimalik eemaldada need osad, mida ei kasutada, aga see tähendab, et tulevikus tuleb need uuesti lisada, kui neid vaja oleks ja veebilehe tiheda arenduse käigus oleks see liiga suur ajakulu. Seda võib rakendada siis, kui veebileht on hakanud valmis saama ja uuendusi tuleb välja harvem.  

### Pingdon
Pingdon soovitas suurendada material design fontide faili eluiga. See tuli üllatusena, kuna seda faili me ise ei jaga ja see tuleb Google'i serveritest. Lehte külastades on näha, et cache-control max-age on pandud 86400 sekundi peale ehk 24h. Fonti enda max-age on 31536000 ja otsustasime seetõttu jätta selle faili nii nagu on, kuna tegemist ei ole suure failiga.

### Kokkuvõte
Kõige suurema muudatuse tõi endaga kaasa kokkupakkimise sisselülitamine. CSS ja Javascript failide suuruste suuma on väga suur, aga see on liideste kasutamise tagajärg, millest nii kergesti lahti ei saa. Tulevikus on veel võimalik seadistada _cache_'imist, mis kiirendaks külaliste korduvate külastuste veebilehe laadimist.