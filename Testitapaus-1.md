### Testitapaus ID  : TT01
  * Testitapauksen suunnittelija: Valtteri Stenholm
  * Testitapauksen hyväksyjä: Valtteri Stenholm
  * Luontipvm : 29.03.2017

### Päivityshistoria
* versio 0.1 - 29.03.2017 - Valtteri Stenholm - testitapaus luotu

### Testitapauksen kuvaus
Testataan, että omat tiedot muuttuu jos niitä vaihtaa ASIO:ssa.

### Lähde testille
Lähteenä on [Ominaisuus 3 (Kirjautuminen ASIO tunnuksilla](Ominaisuus-3)

### Alkutilanne (Pre-state): 
 * Palveluun on kirjauduttu ainakin kerran, jotta tiedot ASIO:sta on tallentunut palveluun.

### Testiaskeleet (Test Steps)
 1. Kirjaudutaan sivulle
 2. Katsotaan tiedot
 3. Kirjaudutaan ASIO:on
 4. Vaihdetaan tietoja ASIO:ssa
 5. Katsotaan onko tiedot muuttuneet opinnäytetyöpalvelussa

### Testin lopputilanne (End-State)
Tiedot ovat muuttuneet kuten pitäisikin.

### Testin "tuomio"/tulos (Pass/Fail Criteria):


# PASS 