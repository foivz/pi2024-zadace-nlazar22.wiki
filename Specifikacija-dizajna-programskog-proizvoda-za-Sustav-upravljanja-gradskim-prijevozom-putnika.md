# Specifikacija dizajna programskog proizvoda za Sustav upravljanja gradskim prijevozom putnika
## Opis slučajeva korištenja
![UC_1](https://github.com/foivz/pi2024-zadace-nlazar22/assets/162150015/363b8abd-8f73-4fc1-9aaf-c62e3343a37e)

Postoje mnoge funkcije koje sadrži CityLink, a najbitnije su:

Kreiranje korisničkog računa - Ukoliko korisnik prvi puta koristi CityLink, odabire opciju Registracije, odnosno kreiranja korisničkog računa te unosi podatke s kojima se ubuduće želi prijavljivati, a ako ima već ima postojeći korisnički račun, odabire prijavu te se prijavljuje s već postojećim korisničkim podacima.

Davanje povratnih informacija - Korisnik ima mogućnost davanja povratnih informacija o zadovoljstvu korištenja gradskog prijevoza.

Izrada izvještaja o povratnim informacijama - Zaposlenik generira izvještaj o povratnim informacijama korisnika što im je ključno za praćenje zadovoljstva korisnika, identifikaciju problema i poboljšanje kvalitete usluge.

Analiza najfrekventnijih stanica - Koristeći podatke o broju putnika koji je posjetio određenu autobusnu stanicu u određenom vremenu, određuje se koja je najposjećenija autobusna stanica.

Analiza točnosti i kašnjenja polazaka i dolazaka vozila - Na temelju izvještaja o točnosti i kašnjenju polazaka i dolazaka vozila, moguće je lakše regulirati raspored vožnji te smanjiti potencijalna kašnjenja. 

Ažuriranje informacija o vremenskim rasporedima autobusnih linija - Zaposlenik ima mogućnost promjene dolazaka i polazaka vozila, kao i dodavanje ili brisanje određenih linija

## Specifikacija slučaja korištenja _Ažuriranje informacija o vremenskim rasporedima autobusnih linija_
### Detaljna specifikacija _Ažuriranje informacija o vremenskim rasporedima autobusnih linija_
Naziv|Opis
-------------|----
Naziv| Ažuriranje informacija o vremenskim rasporedima autobusnih linija
Kratki opis| Zaposlenik ima mogućnost promjene dolazaka i polazaka vozila, kao i dodavanje ili brisanje određenih linija.
Sudionici| Zaposlenik
Okidači| Zaposlenik pristupa funkciji ažuriranja informacija o vremenskim rasporedima.
Preduvjet| Zaposlenik je prijavljen u sustav. <br> Definirane autobusne linije.
Stanje sustava nakon uspješnog izvršenja| Sve nove informacije o vremenskim rasporedima autobusnih linija bit će vidljive korisnicima CityLink-a.
Iznimke| Unos netočnih ili nesmislenih vremenskih promjena. <br>Dodavanje nepostojećih linija.
Stanje sustava nakon pojave iznimke| Zaposlenik će biti obaviješten o nelogičnosti promjene ili dodavanja autobusne linije.
Standardni proces| (1) Zaposlenik se prijavljuje u sustav. <br> (2) Zaposlenik pregledava trenutne informacije autobusnih linija. <br> (3) Zaposlenik odabire linije za ažuriranje. <br> (4) Zaposlenik ažurira vremenske informacije. <br> (5) Zaposlenik dodaje nove linije. <br> (6) Zaposlenik provjerava promjene. <br> (7) Zaposlenik sprema promjene. <br> (8) Sustav obavještava korisnika o promjenama.
Alternativni procesi| (1-4) Kao i standardni proces. <br>(5) Zaposlenik briše postojeće linije. <br> (6-7) Kao i standardni proces. <br> (8) Sustav javlja poruku zaposleniku o pogrešnom ažuriranju informacija.
### Skice ekrana uključenih u _Ažuriranje informacija o vremenskim rasporedima autobusnih linija_
![Ažuriranje informacija o vremenskim rasporedima1](https://github.com/foivz/pi2024-zadace-nlazar22/assets/162150015/6384ed83-274c-4c1f-8319-aa6ecb0f812a)

### Dijagram slijeda _Ažuriranje informacija o vremenskim rasporedima autobusnih linija_
![dijagram slijeda azuriranje informacija o vremenskim rasporedima autobusnih linija](https://github.com/foivz/pi2024-zadace-nlazar22/assets/162150015/024b2913-5e9f-473f-bb47-956b2659a110)

### Dijagram aktivnosti _Ažuriranje informacija o vremenskim rasporedima autobusnih linija_
![dijagram aktivnosti azuriranje informacija o vremenskim rasporedima autobusnih linija](https://github.com/foivz/pi2024-zadace-nlazar22/assets/162150015/4ac5a3c9-2b8d-465f-9e42-3a2f74d273da)

### Dijagram klasa _Ažuriranje informacija o vremenskim rasporedima autobusnih linija_
Klasa Zaposlenik sastoji se od atributa zaposlenik_id(int), ime(string) i prezime(string) te omogućuje zaposleniku pregled autobusnih linija te uređivanje autobusnih linija. Klasa AutobusnaLinija sastoji se od linija_id(int), mjesto_polaska, mjesto_dolaska, vrijeme_poslaska i vrijeme_dolaska te autobusna stanica, sve su stringovi. Omogućuje zaposleniku da postavi autobusnu liniju. Klasa BazaPodataka omogućuje administratoru upravljanje bazom podataka. Barem jedan zaposlenik može pregledavati i uređivati autobusnu liniju te minimalno jedna autobusna linija mora postojati kako bi baza podataka postojala. <br><br>
![dijagram klasa Ažuriranje vremenskog rasporeda_1](https://github.com/foivz/pi2024-zadace-nlazar22/assets/162150015/d633b2c9-8734-4fd3-b74f-dcadd6189ef0)



***

## Specifikacija slučaja korištenja _Izrada izvještaja o povratnim informacijama_
### Detaljna specifikacija _Izrada izvještaja o povratnim informacijama_
Naziv|Opis
-------------|----
Naziv| Izrada izvještaja o povratnim informacijama
Kratki opis| Zaposlenik generira izvještaj o povratnim informacijama korisnika što im je ključno za praćenje zadovoljstva korisnika, identifikaciju problema i poboljšanje kvalitete usluge.
Sudionici| Zaposlenik
Okidači| Zaposlenik pristupa funkciji izrade izvještaja o povratnim informacijama.
Preduvjet| Zaposlenik je prijavljen u sustav. <br> Postojeće povratne informacije korisnika.
Stanje sustava nakon uspješnog izvršenja| Generiran je izvještaj o povratnim informacijama korisnika.
Iznimke| Ne postoji ni jedna povratna informacija za vremensko razdoblje za koje želimo izraditi izvještaj.
Stanje sustava nakon pojave iznimke| Izvještaj o povratnim informacijama korisnika neće se generirati.
Standardni proces| (1) Zaposlenik se prijavljuje u sustav. <br> (2) Zaposlenik odabire parametre za izvještaj (vremenski raspon, vrstu povratne informacije(komentar, ocjena)). <br> (3) Sustav provjerava postoje li povratne informacije s određenim parametrima te ih prema njima filtrira. <br> (4) Zaposlenik prikuplja sve relevantne povratne informacije od korisnika. <br> (5) Zaposlenik analizira prikupljene podatke kako bi identificirao ključne teme, uzorke i probleme koji se pojavljuju u povratnim informacijama. <br> (6) Zaposlenik generira izvještaj na temelju parametara, prikazujući ključne informacije o zadovoljstvu korisnika te prijedlozima za poboljšanje (ako postoje).
Alternativni procesi| (1-2) Kao i standardni proces. <br> (3) Sustav obavještava zaposlenika da ne postoje povratne informacije s određenim parametrima. <br> (4-6) Kao i standardni proces.
### Skice ekrana uključenih u _Izrada izvještaja o povratnim informacijama_
![Skica Generiranje izvještaja](https://github.com/foivz/pi2024-zadace-nlazar22/assets/162150015/2fcc7d58-5d00-4b28-a65d-03f6ca10bcce)
### Dijagram slijeda _Izrada izvještaja o povratnim informacijama_
![dijagram slijeda izvjestaj o povratnim informacijama](https://github.com/foivz/pi2024-zadace-nlazar22/assets/162150015/a5ebc6fa-49ae-4ca8-89c9-b20196bd73b3)
### Dijagram aktivnosti _Izrada izvještaja o povratnim informacijama_
![Activity Diagram1](https://github.com/foivz/pi2024-zadace-nlazar22/assets/162150015/ffd310b8-081f-4864-ad7e-cd11a27c9d9d)
### Dijagram klasa _Izrada izvještaja o povratnim informacijama_
Klasa Korisnik sastoji se od korisnik_id(int) te ime i prezime koji su string. Omogućuje korisniku da unosi povratne informacije. Klasa Zaposlenik se sastoji od zaposlenik_id(int), ime i prezime koji su također i ovdje string. Omogućuje zaposleniku da dohvati povratne informacije koje unese korisnik na temelju ID-a informacije. Povratna informacija sastoji se od inf_id(int), komentar(string), ocjena(float) i datum(string) te omogućuje zaposleniku da vidi sve povratne informacije. Klasa BazaPodataka omogućuje korisniku upravljanje bazom podataka. IzvjestajPovratneInformacije ima atribut datum_generiranja(string) te omogućuje zaposleniku da generira izvještaj. Jedan korisnik može unositi više povratnih informacija te zaposlenik dohvaća informacije od barem jednog korisnika ako postoje. Isto tako, mora postojati barem jedna povratna informacija ili jedan generirani izvještaj kako bi baza podataka mogla postojati.<br><br>
![Dijagram klasa Izrada izvještaja_1](https://github.com/foivz/pi2024-zadace-nlazar22/assets/162150015/69da5ed0-cf35-454f-a9d5-6a02812fad26)

## Kompletan dijagram klasa
![dijagram klasa kompletan](https://github.com/foivz/pi2024-zadace-nlazar22/assets/162150015/9ae3390b-487d-4652-b885-6c06ef488f41)

## Kompletan model podataka (ERA dijagram)
![ERA model](https://github.com/foivz/pi2024-zadace-nlazar22/assets/162150015/f607dd39-ffba-4979-991a-0cbbb66d54eb)
