# Specifikaciju dizajna programskog proizvoda za Sustav upravljanja gradskim prijevozom putnika
## Opis slučajeva korištenja
![UC](https://github.com/foivz/pi2024-zadace-nlazar22/assets/162150015/fbb5c29e-1b6f-4024-850f-4f9c3c617121)

Postoje mnoge funkcije koje sadrži CityLink, a najbitnije su:

Kreiranje korisničkog računa - Ukoliko korisnik prvi puta koristi CityLink, odabire opciju Registracije, odnosno kreiranja korisničkog računa te unosi podatke s kojima se ubuduće želi prijavljivati, a ako ima već ima postojeći korisnički račun, odabire prijavu te se prijavljuje s već postojećim korisničkim podacima.

Davanje povratnih informacija - Korisnik ima mogućnost davanja povratnih informacija o zadovoljstvu korištenja gradskog prijevoza.

Izrada izvještaja o povratnim informacijama - Administrator generira izvještaj o povratnim informacijama korisnika što im je ključno za praćenje zadovoljstva korisnika, identifikaciju problema i poboljšanje kvalitete usluge.

Analiza najfrekventnijih stanica - Koristeći podatke o broju putnika koji je posjetio određenu autobusnu stanicu u određenom vremenu, određuje se koja je najposjećenija autobusna stanica.

Analiza točnosti i kašnjenja polazaka i dolazaka vozila - Na temelju izvještaja o točnosti i kašnjenju polazaka i dolazaka vozila, moguće je lakše regulirati raspored vožnji te smanjiti potencijalna kašnjenja. 

Ažuriranje informacija o vremenskim rasporedima autobusnih linija - Administrator ima mogućnost promjene dolazaka i polazaka vozila, kao i dodavanje ili brisanje određenih linija

## Specifikacija slučaja korištenja Ažuriranje informacija o vremenskim rasporedima autobusnih linija
### Detaljna specifikacija Ažuriranje informacija o vremenskim rasporedima autobusnih linija
Naziv|Opis
-------------|----
Naziv| Ažuriranje informacija o vremenskim rasporedima autobusnih linija
Kratki opis| Administrator ima mogućnost promjene dolazaka i polazaka vozila, kao i dodavanje ili brisanje određenih linija.
Sudionici| Administrator
Okidači| Administrator pristupa funkciji ažuriranja informacija o vremenskim rasporedima.
Preduvjet| Administrator je prijavljen u sustav. <br> Definirane autobusne linije.
Stanje sustava nakon uspješnog izvršenja| Sve nove informacije o vremenskim rasporedima autobusnih linija bit će vidljive korisnicima CityLink-a.
Iznimke| Unos netočnih ili nesmislenih vremenskih promjena. <br>Dodavanje nepostojećih linija.
Stanje sustava nakon pojave iznimke| Administrator će biti obaviješten o nelogičnosti promjene ili dodavanja autobusne linije.
Standardni proces| (1) Administrator se prijavljuje u sustav. <br> (2) Administrator pregledava trenutne informacije autobusnih linija. <br> (3) Administrator odabire linije za ažuriranje. <br> (4) Administrator ažurira vremenske informacije. <br> (5) Administrator dodaje nove linije. <br> (6) Administrator provjerava promjene. <br> (7) Administrator sprema promjene. <br> (8) Sustav obavještava korisnika o promjenama.
Alternativni procesi| (1-4) Kao i standardni proces. <br>(5) Administrator briše postojeće linije. <br> (6-7) Kao i standardni proces. <br> (8) Sustav javlja poruku administratoru o pogrešnom ažuriranju informacija.
### Skice ekrana uključenih u Ažuriranje informacija o vremenskim rasporedima
![Ažuriranje informacija o vremenskim rasporedima1](https://github.com/foivz/pi2024-zadace-nlazar22/assets/162150015/6384ed83-274c-4c1f-8319-aa6ecb0f812a)

### Dijagram slijeda Ažuriranje informacija o vremenskim rasporedima autobusnih linija
![Sequence Diagram1](https://github.com/foivz/pi2024-zadace-nlazar22/assets/162150015/e1662846-49a4-46c7-b404-7b2866480f6b)

### Dijagram aktivnosti Ažuriranje informacija o vremenskim rasporedima autobusnih linija
### Dijagram klasa Ažuriranje informacija o vremenskim rasporedima autobusnih linija
## Specifikacija slučaja korištenja Izrada izvještaja o povratnim informacijama
### Detaljna specifikacija Izrada izvještaja o povratnim informacijama
Naziv|Opis
-------------|----
Naziv| Izrada izvještaja o povratnim informacijama
Kratki opis| Administrator generira izvještaj o povratnim informacijama korisnika što im je ključno za praćenje zadovoljstva korisnika, identifikaciju problema i poboljšanje kvalitete usluge.
Sudionici| Administrator
Okidači| Administrator pristupa funkciji izrade izvještaja o povratnim informacijama.
Preduvjet| Administrator je prijavljen u sustav. <br> Postojeće povratne informacije korisnika.
Stanje sustava nakon uspješnog izvršenja| Generiran je izvještaj o povratnim informacijama korisnika.
Iznimke| Ne postoji ni jedna povratna informacija za vremensko razdoblje za koje želimo izraditi izvještaj.
Stanje sustava nakon pojave iznimke| Izvještaj o povratnim informacijama korisnika neće se generirati.
Standardni proces| (1) Administrator se prijavljuje u sustav. <br> (2) Administrator odabire parametre za izvještaj (vremenski raspon, vrstu povratne informacije(komentar, ocjena)). <br> (3) Sustav provjerava postoje li povratne informacije s određenim parametrima te ih prema njima filtrira. <br> (4) Administrator prikuplja sve relevantne povratne informacije od korisnika. <br> (5) Administrator analizira prikupljene podatke kako bi identificirao ključne teme, uzorke i probleme koji se pojavljuju u povratnim informacijama. <br> (6) Administrator generira izvještaj na temelju parametara, prikazujući ključne informacije o zadovoljstvu korisnika te prijedlozima za poboljšanje (ako postoje).
Alternativni procesi| (1-2) Kao i standardni proces. <br> (3) Sustav obavještava administratora da ne postoje povratne informacije s određenim parametrima. <br> (4-6) Kao i standardni proces.
### Skice ekrana uključenih u Izrada izvještaja o povratnim informacijama
![Generiranje izvještaja](https://github.com/foivz/pi2024-zadace-nlazar22/assets/162150015/21f1fae0-e66c-4836-8858-ae84d744a6f0)
### Dijagram slijeda Izrada izvještaja o povratnim informacijama
### Dijagram aktivnosti Izrada izvještaja o povratnim informacijama
### Dijagram klasa Izrada izvještaja o povratnim informacijama
## Kompletan dijagram klasa
## Kompletan model podataka (ERA dijagram)
