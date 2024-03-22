# Specifikacija softverskih zahtjeva za Sustav upravljanja gradskim prijevozom putnika

## UVOD
### Svrha
Svrha ovog Softverskog zahtjeva za specifikaciju (SRS) dokumenta je osigurati jasan i detaljan opis potreba i zahtjeva za digitalizacijom poslovnih procesa vezanih uz gradski prijevoz putnika. Dokument je namijenjen svim relevantnim dionicima u tvrtki za prijevoz putnika, uključujući upravu, menadžment, razvojni tim i ostale zaposlenike koji će sudjelovati u implementaciji ili korištenju novog digitalnog sustava te putnicima gradskog prijevoza uz poštivanje GDPR-a. Cilj je korištenje papirnatih dokumenata zamijeniti s digitalnim sustavom koji omogućuje brži, efikasniji i precizniji rad. Digitalizacija će omogućiti zaposlenicima da jednostavno definiraju i upravljaju vozilima, stanicama, linijama i voznim redom, te da prate lokaciju autobusa u stvarnom vremenu radi poboljšane sigurnosti i logistike. SRS dokument će služiti kao temelj za razvoj softverskog rješenja koje će zadovoljiti potrebe tvrtke za prijevoz putnika. Uključivat će detaljan opis zahtjeva, funkcionalnosti i tehničkih specifikacija potrebnih za razvoj aplikacije koja će podržavati digitalizaciju poslovanja i unaprijediti kvalitetu usluge gradskog prijevoza.

### Opseg
Softversko rješenje se bavi digitalizacijom poslovnih procesa tvrtke koja se bavi gradskim prijevozom putnika, kao i poboljšanjem kvalitete usluge prijevoza za krajnje korisnike. S obzirom na to da se trenutno poslovanje vodi "na papiru", digitalizacija će omogućiti zaposlenicima tvrtke da definiraju i upravljaju vozilima, stanicama, linijama i voznom tablicom. Dodatno, softver će omogućiti praćenje lokacije autobusa u stvarnom vremenu, kao i generiranje strukturiranih izvješća o voznom parku, stanicama, linijama i voznom redu. Naziv softverskog rješenja koje će se koristiti u ostatku dokumenta je "CityLink". CityLink predstavlja potpuno novo softversko rješenje, dizajnirano kako bi zamijenilo tradicionalni papirnati sustav upravljanja gradskim prijevozom. Ovo rješenje će u potpunosti transformirati način na koji tvrtka upravlja svojim poslovanjem i pruža usluge krajnjim korisnicima.

<br>Što će "CityLink" raditi:
* Prikazivat će raspored vožnje po linijama, vrijeme polaska i dolaska sa svake stanice
* Statistički će izračunati broj putnika koji koriste određenu liniju bit će dostupa
* Prikazivat će cijene karata za različite linije ili relacije koje će biti dostupne za kupnju putem online bankarstva ili slično
* Ažurirat će informacije o vremenskim rasporedima vožnji od strane administratora
* Izrađivat će izvještaje o rasporedu vožnje za sve autobusne linije, što uključuje vrijeme polaska, dolaska i trajanje putovanja
* Izrađivat će izvještaje o pritužbama i povratnim informacijama kako bi tvrtka pratila zadovoljstvo putnika te identificirala prostor za poboljšanje
* Analizirat će najfrekventnije stanice, tj. statističke podatke za one stanice koje putnici najviše koriste
* Analizirat će točnost polazaka autobusa s različitih stanica te prosječna kašnjenja istih

<br>Što "CityLink" neće raditi:
* Pružati personalizirane preporuke za korisnika 
* Imati funkcionalnosti za sigurnosno nadziranje vozila ili putnika
* Automatski kreirati nove linije ili rute

Dobrobiti i unaprjeđenja koja očekujemo da će softversko rješenje donijeti su povećana efikasnost i točnost u vođenju poslovnih procesa, Poboljšana usluga za krajnje korisnike putem bolje organizacije i praćenja vozila, 
smanjenje administrativnih troškova i vremena itd.

### Definicije, akronimi i skraćenice
Kako bi se ovaj dokument mogao ispravno razumjeti, važno je znati što je to gradski prijevoz putnika. Odnosi se na organizirani prijevoz putnika unutar grada te njegovih okolnih područja. Isto tako važno je poznavati pojmove kao što su autobusna linija, autobusna stanica, vozni red te tko su korisnici samog softverskog rješenja. Autobusna linija je ruta kojom se autobus kreće, uključujući autobusne stanice na toj ruti. S druge strane, autobusne stanice su mjesta, odnosno lokacije na kojima putnici ulaze ili izlaze i autobusa. Vozni red je raspored polazaka autobusa na pojedinim linijama. Korisnici softverskog rješenja su zaposlenici tvrtke za prijevoz te putnici gradskog prijevoza.
**CityLink** naziv je za softversko rješenje koje će digitalizirati poslovne procese tvrtke za gradski prijevoz kojim će se ubrzati sav poslovni proces te unaprijediti kvaliteta usluge prijevoza.
<br>Neki od akronima koje je važno poznavati u kontekstu ovog dokumenta su:
* SRS - Software Requirements Specification (Specifikacija softverskih zahtjeva)
* AP - Autobusni prijevoz
* GPS - Global Positioning System (Globalni pozicijski sustav)
* IT - Information Technology (Informatička tehnologija)
* API - Application Programming Interface (Programsko sučelje aplikacije)
* GDPR - General Data Protection Regulation (Opća uredba o zaštiti podataka)
* DBMS - Database Management System (Sustav za upravljanje bazom podataka)

### Reference
Reference koje se koriste u dokumentu: 
1. AP Varaždin - https://www.ap.hr/
2. GPS - http://www.gps.gov/
3. GDPR - https://gdpr-info.eu/
4. SRS standard - IEEE Std 830-1998
5. Dokument opisa problemske domene

### Struktura dokumenta
U ostatku dokumenta govorit će se o Općenitom opisu CityLinka, konkretno o perspektivi proizvoda, funkciji proizvoda, karakteristici korisnika, ograničenju, pretpostavci i ovisnosti te nekim ostalim aspektima problemske domene i budućeg softverskog rješenja. Isto tako, naglasak će biti na funkcionalnim zahtjevima te dinamici njihove realizacije i nefunkcionalnim zahtjevima, konkretno, izgledu softvera, upotrebljivosti softvera, performansi softvera, izvođenju softvera i okruženja te sigurnosti i privatnosti. Na samom kraju dolaze skice zaslona, vizualizirane značajke vezano uz interakciju između krajnjeg korisnika i softverskog rješenja.

## OPĆENITI OPIS
### Perspektiva proizvoda
Softversko rješenje "CityLink" predstavlja integrirani sustav upravljanja gradskim prijevozom putnika, koje će u potpunosti zamijeniti trenutni papirnati sustav. Ovo softversko rješenje potpuno je neovisno. Osim toga, "CityLink" će se integrirati s vanjskim sustavima kao što su GPS servisi za praćenje lokacije autobusa u stvarnom vremenu, online bankarstvo za kupnju karata te platforme za korisničku podršku i povratne informacije od putnika. "CityLink" će morati uskladiti svoje zahtjeve s cjelokupnim sustavom tvrtke za gradski prijevoz. To uključuje osiguranje kompatibilnosti s postojećom IT infrastrukturom, usklađivanje sa sigurnosnim standardima tvrtke i sl. Uz to, "CityLink" će koristiti vanjske resurse poput DBMS-a za pohranu i upravljanje podacima, operacijskih sustava za osnovno izvršavanje aplikacije te web servisa i API-ja za komunikaciju s vanjskim sustavima. 

### Funkcije proizvoda
Glavne funkcije koje "CityLink sadrži:
* Prikaz rasporeda vožnje - korisnici mogu pregledavati raspored vožnje za svaku autobusnu liniju, uključujući vremena polaska i dolaska na svakoj stanici
* Statistike putovanja - korisnici mogu pregledavati statističke podatke o broju putnika koji koriste određenu liniju u određenom vremenskom razdoblju
* Prikaz cijena karata - korisnici mogu vidjeti cijene karata za različite linije ili relacije kako bi se informirali o troškovima putovanja
* Ažuriranje informacija o vremenskim rasporedima - administratori mogu unositi promjene u vremenskim rasporedima vožnje, uključujući promjene u polascima, dolascima ili frekvenciji vožnje na određenoj liniji
* Izrada izvještaja o rasporedu vožnje - korisnici mogu generirati izvještaje o rasporedu vožnje za sve autobusne linije, uključujući informacije o vremenima polaska, dolaska i trajanju putovanja
* Izrada izvještaja o pritužbama i povratnim informacijama - korisnici mogu generirati izvještaje o pritužbama i povratnim informacijama putnika, omogućujući tvrtki da prati zadovoljstvo putnika i identificira područja za poboljšanje
* Analiza najfrekventnijih stanica - sustav prikazuje statističke podatke o najfrekventnijim autobusnim stanicama na temelju broja putnika koji ih koriste
* Analiza točnosti i kašnjenja - sustav pruža statističke podatke o točnosti polazaka autobusa s različitih stanica te o prosječnim kašnjenjima

### Karakteristike korisnika
Grupe/uloge korisnika za koje se očekuje da će koristiti softversko rješenje:
1. Administratori:
* Osobe koje su odgovorne za upravljanje "CityLink" sustavom
* Posjeduju napredno tehničko znanje i iskustvo u radu s softverskim sustavima
* Mogu mijenjati vremenske rasporede vožnje, uključujući promjene u polascima, dolascima i frekvenciji vožnje
* Koriste izvještaje o rasporedu vožnje i povratne informacije putnika radi praćenja zadovoljstva korisnika i identificiranja mjesta za poboljšanje

2. Zaposlenici tvrtke za prijevoz:
* Osoblje tvrtke koristi "CityLink" za upravljanje vozilima, stanicama, linijama i voznom tablicom
* Imaju različite razine računalne pismenosti
* Koriste izvještaje o rasporedu vožnje za organizaciju voznog parka, stanica i linija

3. Putnici gradskog prijevoza:
* Koriste "CityLink" za pregled rasporeda vožnje, cijena karata i za davanje povratnih informacija i pritužbi
* Mogu biti različitih dobnih skupina i razina tehničke pismenosti
* Koriste aplikaciju za praćenje vremenskih rasporeda i slanje povratnih informacija putem sustava

4. Vanjski suradnici i partneri:
* Vanjski suradnici, poput dobavljača GPS usluga ili online bankarstva, mogu imati ograničen pristup određenim funkcionalnostima "CityLink" sustava
* Koriste sučelja i API-je za integraciju svojih usluga s "CityLink" sustavom
* Posjeduju napredno tehničko znanje o svojim uslugama i integraciji s drugim sustavima

### Ograničenja
Ograničenja koja utječu na razvoj softverskog rješenja za Sustav upravljanja gradskim prijevozom putnika su:
1. Zakonski i regulativni zahtjevi:
* Usklađenost s GDPR-om i drugim zakonima o zaštiti podataka
* Ograničenja propisana fiskalizacijom i digitalnim plaćanjem karata

2. Tehnička ograničenja:
* Potreba za prilagodbom različitim platformama i uređajima

3. Integracija s postojećim sustavima:
* Kompatibilnost s IT infrastrukturom tvrtke za prijevoz
* Integracija s vanjskim sustavima poput GPS-a i online bankarstva

4. Pouzdanost:
* Potreba za visokom pouzdanošću i stabilnošću sustava

### Pretpostavke i ovisnosti
Postoje pretpostavke i otvorena pitanja čiji naknadni ishodi mogu utjecaji na zahtjeve navedene u ovom dokumentu, a to su:
1. Ovisnost o vanjskim uslugama: Kako "CityLink" koristi vanjske usluge kao što su GPS za praćenje lokacije autobusa i online bankarstvo za prodaju karata, iako računamo na njihovu stabilnost, postoji mogućnost nedostupnosti tih servisa što bi rezultiralo uvođenjem alternativnih strategija i prilagodba u softveru. 
2. Tehnička kompatibilnost: Pretpostavka je da će "CityLink" biti kompatibilan s različitim platformama i uređajima, no kako se nove tehnologije razvijaju te standardi mijenjaju, moguće su promjene u zahtjevima za kompatibilnošću, što bi moglo uzrokovati prilagodbe ili nadogradnje softvera.
3. Promjene u zakonodavstvu: Očekuje se stabilnost trenutnih zakonskih zahtjeva tijekom razvoja i implementacije "CityLinka", no postoji mogućnost da dođe do promjena npr. GDPR-a ili popisa o fiskalizaciji te će biti potrebno softver što prije prilagoditi tome kako bi ostao u skladu s novim zakonima.
4. Integracija s postojećim sustavima: Od samog početka očekuje se integracija "CityLinka" s postojećom IT infrastrukturom tvrtke za prijevoz i vanjskim sustavima, no tijekom implementacije softverskog rješenja može doći do određenih problema ili promjena u tim infrastrukturama što zahtijeva dodatne prilagodbe u integraciji.

### Ostalo
Jedna od funkcionalnosti sustava je da prati broj putnika koji koristi određenu autobusnu liniju, ali još nije osmišljeno kako bi se svakom putniku moglo bilježiti koliko je puta putovao kojom autobusnom linijom te bi mu se na temelju toga mogle pružati personalizirane preporuke na temelju učestalosti korištenja određenih autobusnih linija.

## FUNKCIONALNI ZAHTJEVI

Identifikator|FZ-1
-------------|----
Zahtjev| Prikaz rasporeda vožnje po linijama
Obrazloženje| Korisnici mogu pregledavati raspored vožnje za svaku autobusnu liniju, uključujući vremena polaska i dolaska na svakoj stanici.
Način provjere| 
Prioritet[1-5]| 4
Izvor/porijeklo| Uprava AP-a

***

Identifikator|FZ-2
-------------|----
Zahtjev| Statistika putovanja
Obrazloženje| Korisnici mogu pregledavati statističke podatke o broju putnika koji koriste određenu liniju u određenom vremenskom razdoblju.
Način provjere| 
Prioritet[1-5]| 5
Izvor/porijeklo| Uprava AP-a

***

Identifikator|FZ-3
-------------|----
Zahtjev| Prikaz cijena karata
Obrazloženje| Korisnici mogu vidjeti cijene karata za različite linije ili relacije kako bi se informirali o troškovima putovanja.
Način provjere| 
Prioritet[1-5]| 3
Izvor/porijeklo| Uprava AP-a

***

Identifikator|FZ-4
-------------|----
Zahtjev| Ažuriranje informacija o vremenskim rasporedima
Obrazloženje| Administratori mogu unositi promjene u vremenskim rasporedima vožnje, uključujući promjene u polascima, dolascima ili frekvenciji vožnje na određenoj liniji.
Način provjere| 
Prioritet[1-5]| 2
Izvor/porijeklo| Direktor AP-a

***

Identifikator|FZ-5
-------------|----
Zahtjev| Izrada izvještaja o rasporedu vožnje
Obrazloženje| Korisnici mogu generirati izvještaje o rasporedu vožnje za sve autobusne linije, uključujući informacije o vremenima polaska, dolaska i trajanju putovanja.
Način provjere| 
Prioritet[1-5]| 1
Izvor/porijeklo| Uprava AP-a

***

Identifikator|FZ-6
-------------|----
Zahtjev| Izrada izvještaja o pritužbama i povratnim informacijama
Obrazloženje| Korisnici mogu generirati izvještaje o pritužbama i povratnim informacijama putnika, omogućujući tvrtki da prati zadovoljstvo putnika i identificira područja za poboljšanje.
Način provjere| 
Prioritet[1-5]| 2
Izvor/porijeklo| Uprava AP-a

***

Identifikator|FZ-7
-------------|----
Zahtjev| Analiza najfrekventnijih stanica
Obrazloženje| Sustav prikazuje statističke podatke o najfrekventnijim autobusnim stanicama na temelju broja putnika koji ih koriste.
Način provjere| 
Prioritet[1-5]| 3
Izvor/porijeklo| Uprava AP-a

***

Identifikator|FZ-8
-------------|----
Zahtjev| Analiza točnosti i kašnjenja
Obrazloženje| Sustav pruža statističke podatke o točnosti polazaka autobusa s različitih stanica te o prosječnim kašnjenjima.
Način provjere|
Prioritet[1-5]| 3
Izvor/porijeklo| Uprava AP-a

***


### Dinamika realizacije zahtjeva (engl. Apportioning of requirements)

## NEFUNKCIONALNI ZAHTJEVI
### Izgled softvera
### Upotrebljivost softvera
### Performanse softvera
### Izvođenja softvera i okruženje
### Sigurnost i privatnost
### Ostalo
Ne postoje dodatni nefunkcionalni zahtjevi, već su svi navedeni prije.

## SKICE ZASLONA
