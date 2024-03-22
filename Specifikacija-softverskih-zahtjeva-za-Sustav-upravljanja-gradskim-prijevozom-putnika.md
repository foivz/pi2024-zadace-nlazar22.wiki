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
* Pratit će lokaciju autobusa zbog poboljšanja sigurnosti i logistike putem GPS-a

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
* IP - Internet Protocol
* TCP - Transmission Control Protocol
* TCP/IP - IP protocol suite (IP grupa protokola) 
* NFC - Near Field Communication (Komunikacija bliskog polja)


### Reference
Reference koje se koriste u dokumentu: 
1. AP Varaždin - https://www.ap.hr/
2. GPS - http://www.gps.gov/
3. GDPR - https://gdpr-info.eu/
4. SRS standard - IEEE Std 830-1998
5. NFC - https://www.techtarget.com/searchmobilecomputing/definition/Near-Field-Communication
6. API - https://www.here.com/docs/bundle/public-transit-api-developer-guide/page/README.html

### Struktura dokumenta
U ostatku dokumenta govorit će se o Općenitom opisu CityLinka, konkretno o perspektivi proizvoda, funkciji proizvoda, karakteristici korisnika, ograničenju, pretpostavci i ovisnosti te nekim ostalim aspektima problemske domene i budućeg softverskog rješenja. Isto tako, naglasak će biti na funkcionalnim zahtjevima te dinamici njihove realizacije i nefunkcionalnim zahtjevima, konkretno, izgledu softvera, upotrebljivosti softvera, performansi softvera, izvođenju softvera i okruženja te sigurnosti i privatnosti. Na samom kraju dolaze skice zaslona, vizualizirane značajke vezano uz interakciju između krajnjeg korisnika i softverskog rješenja.

## OPĆENITI OPIS
### Perspektiva proizvoda
Softversko rješenje "CityLink" predstavlja integrirani sustav upravljanja gradskim prijevozom putnika, koje će u potpunosti zamijeniti trenutni papirnati sustav. Ovo softversko rješenje nije potpuno neovisno, već će biti povezano s nekoliko povezanih sustava i vanjskih resursa radi efikasnog funkcioniranja. U kontekstu većeg sustava, "CityLink" će biti srž digitalne transformacije poslovanja tvrtke za gradski prijevoz AP Varaždin. On će biti integriran s unutarnjim sustavima tvrtke, poput sustava za evidenciju radnog vremena, upravljanje flotom vozila i financijskog sustava za evidenciju prihoda od prodaje karata. Osim toga, "CityLink" će se integrirati s vanjskim sustavima kao što su GPS servisi za praćenje lokacije autobusa u stvarnom vremenu, online bankarstvo za kupnju karata te platforme za korisničku podršku i povratne informacije od putnika. Kao dio većeg sustava, "CityLink" će morati uskladiti svoje zahtjeve s cjelokupnim sustavom tvrtke za gradski prijevoz. To uključuje osiguranje kompatibilnosti s postojećom IT infrastrukturom, usklađivanje sa sigurnosnim standardima tvrtke te osiguranje interoperabilnosti s drugim softverskim rješenjima koja se koriste unutar tvrtke. Uz to, "CityLink" će koristiti vanjske resurse poput DBMS-a za pohranu i upravljanje podacima, operacijskih sustava za osnovno izvršavanje aplikacije te web servisa i API-ja za komunikaciju s vanjskim sustavima. Za praćenje lokacije autobusa u stvarnom vremenu, "CityLink" će se oslanjati na GPS sustave, dok će za online transakcije koristiti sigurne komunikacijske protokole kao što su TCP/IP. Interakcija s hardverom uključuje NFC tehnologiju za mobilno plaćanje karata putem pametnih telefona korisnika.
