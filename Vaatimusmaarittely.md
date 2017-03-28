# Vaatimusmäärittely

## Sisällysluettelo

* [Johdatus](https://github.com/valsten/TTOS0100/wiki/Vaatimusmaarittely#johdatus)
* [Asiakastarina](https://github.com/valsten/TTOS0100/wiki/Vaatimusmaarittely#asiakastarina)
* [Sidosryhmät ja Profiilikuvaukset](https://github.com/valsten/TTOS0100/wiki/Vaatimusmaarittely#sidosryhm%C3%A4t-stakeholders-ja-profiilikuvaukset-profile-descriptions)
* [Sidosryhmäkuva](https://github.com/valsten/TTOS0100/wiki/Vaatimusmaarittely#sidosryhm%C3%A4kuva-stakeholder-map)
* [Asiakaspolku](https://github.com/valsten/TTOS0100/wiki/Vaatimusmaarittely#asiakaspolku-customer-journey)
* [Touchpoint](https://github.com/valsten/TTOS0100/wiki/Vaatimusmaarittely#touchpoint)
* [Use Case](https://github.com/valsten/TTOS0100/wiki/Vaatimusmaarittely#use-case)
* [Palvelu MockUp](https://github.com/valsten/TTOS0100/wiki/Vaatimusmaarittely#palvelu-mockup-prototyyppi)
* [Tärkeimmät ominaisuudet](https://github.com/valsten/TTOS0100/wiki/Vaatimusmaarittely#t%C3%A4rkeimm%C3%A4t-tunnistetut-ominaisuudet-features)
* [Yleiset toiminnalliset vaatimukset](https://github.com/valsten/TTOS0100/wiki/Vaatimusmaarittely#palveluun-liittyv%C3%A4t-toiminnalliset-vaatimukset-functional-requirements)
* [Testitapaukset](https://github.com/valsten/TTOS0100/wiki/Vaatimusmaarittely#testitapaukset)

## Johdatus


### Palvelukuvaus

Opinnäytetyön arviointiohjelma, jotta opinnäytetöitä ei tarvitsisi enää pallotella papereina, ja ne olisi kaikki yhdessä paikassa.

### Vaatimusmäärittelytyön tilaaja

Tilaajana toimi Karo Saharinen

### Vaatimusmäärittelyn toimittaja

Toimittajana toimi JAMK:in opiskelija Valtteri Stenholm

## Asiakastarina

Opiskelija lataa oman opinnäytetyönsä ohjelmaan. Opettajaohjaajat näkevät opinnäytetyön ohjelmassa ja kommentoivat mielipiteensä tms. siihen. Kommentit latautuvat ohjelmaan ja opiskelija muokkaa opinnäytetyötään niiden mukaan. Kun opettajaohjaajat ja opiskelija ovat sitä mieltä, että työ on valmis niin opettajat "julkaisevat" sen, jolloin tilaaja, vertaisopiskelija ja opettajaohjaajat arvioivat sen. Kun kaikki arviot on tehty, julkaistaan ne opiskelijalle nähtäväksi. 

## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)

* [Profiili 1](Asiakasprofiili-1)
* [Profiili 2](Asiakasprofiili-2)
* [Profiili 3](Asiakasprofiili-3)
* [Profiili 4](Asiakasprofiili-4)
* [Profiili 5](Asiakasprofiili-5)
* [Profiili 6](Asiakasprofiili-6)

**1. Opettajaohjaaja & 2. Opettajaohjaaja**

Opettajaohjaajat tarkastavat opiskelijan opinnäytetyön ennen lopullisen version lähettämistä. He myös auttavat opiskelijaa opinnäyteyön tekemisessä.

**Opiskelija**

Tekee opinnäytetyön.

**Vertaisopiskelija**

Antaa arvosanan toisen opiskelijan opinnäytetyöstä.

**Tilaaja**

Tilaa opinnäytetyön ja antaa valmiista työstä arvosanan.

**Pahis**

Ulkopuolinen tekijä joka mahdollisesti yrittää hajoittaa/käyttää ohjelmaa hyväkseen.


## Sidosryhmäkuva (Stakeholder map)

![](https://i.imgur.com/LM7Luia.png)

## Asiakaspolku (Customer Journey)

### [Ohjaajan asiakaspolku](Ohjaajan-asiakaspolku)
### [Opiskelijan asiakaspolku](Opiskelijan-asiakaspolku)

----------
### Yleinen asiakaspolku:

![](http://i.imgur.com/BFOstLl.png)

## Touchpoint

![](http://i.imgur.com/ucQc9ux.png)

## Palvelu MockUp-prototyyppi
[Linkki prototyyppiin](https://www.fluidui.com/editor/live/preview/p_BGapK15eTDtpignCrbJbHBbAf5GmRHTU.1490727579580)


## Use Case

### Opinnäytetyön pallottelu

![](http://i.imgur.com/H6qhilq.png)


### Opinnäytetyön arvointi

![](http://i.imgur.com/IstKKIP.png)



## Tärkeimmät tunnistetut ominaisuudet (Features)


| Ominaisuus |
| :-: |
| [Kielenvaihto](https://github.com/valsten/TTOS0100/wiki/Ominaisuus-1) |
| [Arviointi ilman kirjautumista](https://github.com/valsten/TTOS0100/wiki/Ominaisuus-2) |
| [Kirjautuminen ASIO tunnuksilla](https://github.com/valsten/TTOS0100/wiki/Ominaisuus-3) |



## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)

| Id | Vaatimus|
|:-:|:-:|
| TV001 | Järjestelmä ilmoittaa kun uusi versio opinnäytetyöstä palautetaan|
| TV002 | Järjestelmä ilmoittaa kun arvio on valmis |
| TV003 | Järjestelmää ei voi käyttää ilman tunnistautumista |
| TV004 | Järjestelmän kieltä pitää pystyä muuttamaan |
| TV005 | Arvioinnin voi jättää kesken ja jatkaa myöhemmin |
| TV006 | Arvioinnin voi tehdä ilman kirjaututumista |
| TV007 | Opinnäytetyön arvioijia pitää pystyä vaihtamaan |
| TV008 | Opinnäytetyö pitää pystyä poistamaan kokonaan |
| TV009 | Opinnäytetyön vanhoja versioita pitää pystyä käyttämään |
| TV010 | Järjestelmä ilmoittaa kun työn voi arvoida |

### Tietoturva?

| Id | Vaatimus|
|:-:|:-:|
|ETV001TT| Pitää käyttää salattua yhteyttä (HTTPS) |
|ETV002TT| Mahdollisuus kaksivaiheiseen tunnistautumiseen (suositellaan) |
|ETV003TT| Omien tietojen muutto vain JAMK:in verkon kautta |
|ETV004TT| Lopullisen version palautus vain JAMK:in verkon kautta |

### Suorituskyky?

| Id | Vaatimus|
|:-:|:-:|
|ETV001SK| Pitää toimia myös vanhemmilla tietokoneilla |

### Luotettavuus?
| Id | Vaatimus|
|:-:|:-:|
|ETV001L| Palvelun tulee ottaa backuppeja säännöllisin väliajoin. |

## Testitapaukset

* [Testitapaus 1 (Tietojen muuto ASIO:ssa)](https://github.com/valsten/TTOS0100/wiki/Testitapaus-1)
* [Testitapaus 2 (Arvointi koodilla)](https://github.com/valsten/TTOS0100/wiki/Testitapaus-2)
* [Testitapaus 3 (Koodilla arvoinnin jättäminen kesken)](https://github.com/valsten/TTOS0100/wiki/Testitapaus-3)
* [Testitapaus 4 (Kielenvaihto)](https://github.com/valsten/TTOS0100/wiki/Testitapaus-4)
* [Testitapaus 5 (Ilmoituksen lähettäminen)](https://github.com/valsten/TTOS0100/wiki/Testitapaus-5)

