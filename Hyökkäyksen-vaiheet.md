* Valmistautuminen
  * Maalialueen tiedustelu OSINT, mahdollisuuksien (hyökkäysvektorien) tunnistaminen ja luettelointi
    * tietojen etsiminen google, dnsdumpster, shodan, hankintailmoitukset, rekrytointi-ilmoitukset
    * Toteutetaan passiivisen kyberin keinoin, voidaan tukea "ei-kyber" tiedustelulla, social engineering
  * Perustetaan operaatioyksikkö: tarvittava osaaminen ja välineet, rekryäminen ja hankinnat
* Siirtyminen kohdealueelle, operaation perustaminen  (viikkoja, kuukausia)
  * Tarvittavan infrastruktuurin rakentaminen
    * kohdetta simuloiva testiympäristö
    * hyökkäyskoneiden asentaminen, hyökkäysverkon laatiminen, hyppypalvelimien hankinta
    * asejärjestelmän rakentaminen
  * Tunnistettujen hyökkäysvektoreiden tiedustelu, palveluiden tunnistaminen ja luettelointi
    * skannaukset, nmap
* Tunkeuma maalisysteemiin, kohdeverkkoon (viikkoja - kriittinen vaihe)
  * Tunnistettujen palveluiden tiedustelu, haavoittuvuuksien tunnistaminen ja luettelointi
    * nmap skriptit, www haavoittuvuusskannaukset, erilaiset enumerointityökalut
  * Haavoittuvuuksien hyväksikäyttö, exploit ohjelmointi ja/tai konfigurointi
    * metasploitable, edb, omat ohjelmistotuotanto
  * "ei-kyber" tuki tarvittaessa esimerkiksi fyysisen yhteyden rakentaminen maaliverkkoon
* Jalansija maalisysteemissä, kohdeverkossa (päiviä)
  * Persistenssi eli pysyvä komentokanava
    * ajastukset & käynnitykset, erillinen komentokanavaohjelma
  * Piiloutuminen suojaajalta
    * kotiinsoitto kerran vuorokaudessa tai harvemmin
* Eteneminen maaliin (päiviä, viikkoja)
  * Privesc, oikeuksien laajentaminen tarpeen mukaan
  * Lateraali sekä horisontaali (ylös ja alas) verkossa eteneminen tarpeen mukaan
* Vaikuttaminen maaliin (alle sekunti tai pitkäkestoinen vaikuttaminen)
  * kohteena maalijärjestelmän komponentin tiedostot, prosessit tai tietoliikenne
  * Vaikutuksen toteaminen, voidaan suorittaa myös kyberin ulkopuolelta eli esimerkiksi todetaan sähköjen katkenneen
  * Rintamavastuun vaihto, mikäli kyseessä on tukeva operaatio eli esimerkiksi haltuunotettu drone luovutetaan pilotille ohjattavaksi
* V1: Vetäytyminen (tunteja)
  * Jälkien peittäminen ja mahdollisesti harhaanjohtaminen
    * lokien, tiedostojen poistaminen ja muuntelu
* "Uinuminen"
  * Persistenssin säilyttäminen
  * Jatkotiedustelu
* V2: Kohteen haltuunotto
  * Kohteen koventaminen takaisinoton estämiseksi