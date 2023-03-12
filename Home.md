Dijelovi predloška su napravljeni po uzoru na  IEEE 830-1998 dokument u svrhe kolegija Programsko inžinjerstvo na Fakultetu organizacije i informatike! 

# Korisnički zahtjevi za softver Evaluation Manager

|2. | Općeniti opis | |          
|-| -| -
|2.1 | Perspektive proizvoda |Evaluation Manager predstavlja zamjenu za stari sustav(tablični kalkulator) praćenja kontinuiranog praćenja studenata FOI-a. Softver Evaluation Manager predstavlja lokalno bazirano programsko rješenje koje koristi centraliziranu bazu podataka koju koristi krajnji korisnik na svom osobnom računalu, tj. podatci su dijeljeni samo između nastavnika. Softver neće biti povezan s nikakvim sustavom koji nije dio Evaluation Managera, ali je predviđen uvoz podataka sa sustava ISVU-a. Nije predviđeno te nema potrebe za korištenjem vanjskih hardvera i drugih komunikacijskih tehnologija tj. servera upravo zbog toga što se izvodi kod krajnjeg korisnika i nije sam po sebi računalno zahtjevan.| 
|2.2 | Funkcije proizvoda |Evaluation Manager će u sklopu softvera omogućiti korisnicima ograničavanje pristupa evidenciji te definiranje modela praćenja kolegija, tj. nastavnik ima mogućnost pravovremeno donijeti izmjene u slučaju promjene unutar kontinuiranog praćenja. Također nastavnik može unijeti studente te evidentirati ostvarene bodove studenta. Softver će sam dati prijedlog ocjene kontinuiranog praćenja te je nastavnik u mogućnosti donijeti drugačiju odluku i ostaviti napomenu u slučaju toga. Te na kraju semestra program nudi ispis rezultata. |

# Funkcionalni zahtjevi za softver Evaluation Manager

| Identifikator | 1 |
| -| -
| Zahtjev | Kreiranje sustava login-a u aplikaciju|
| Obrazloženje | Sustav je potrebno osigurati od pokušaja ulaza neželjenih korisnika te u svrhe zaštite podataka prema GDPR-u. Također u svrhe bilježenja promjena koje nastavnici rade unutar aplikacije|
| Način provjere | Svaki kolegij ima svoju lozinku te je potrebno unijeti login od tog kolegija te login od nastavnika koji ulazi u aplikaciju. Potrebno je testirati ulazak svakog nastavnika u njihov kolegij |
| Prioriteti [1-5] | 1 |
| Izvor/Porijeklo | Model praćenja APP - Korisnički zahtjevi |

| Identifikator | 2 |
| -| -
| Zahtjev | Kreiranje načina prikaza podataka pojedinog studenta u kolegiju |
| Obrazloženje | Ako je nastavniku potrebno izdvojiti nekog studenta na kolegiju, potrebno je kreirati brzi pristup tim podatcima kako bi imao pristup njegovim/njezinim podatcima na kolegiju |
| Način provjere | Pokušaj pregleda podataka 5 studenata/studentica na zadanom kolegiju |
| Prioriteti [1-5] | 2 |
| Izvor/Porijeklo | Model praćenja APP - Korisnički zahtjevi |

| Identifikator | 3 |
| -| -
| Zahtjev | Mogućnost unosa rezultata kolokvija pojedinog studenta |
| Obrazloženje | Kako bi student prošao kontinuiranim praćenjem potrebno je omogućiti unos rezultata kolokvija kada se stisne na pojedini profil studenta|
| Način provjere | Unos više rezultata od različitih studenata|
| Prioriteti [1-5] | 2 |
| Izvor/Porijeklo | Model praćenja APP - Korisnički zahtjevi |

| Identifikator | 4 |
| -| -
| Zahtjev | Kreiranje izvještaja po različitim kriterijama|
| Obrazloženje | Kreiranje izvještaja uz pomoć "Create report" forme koja se nalazi u padajućem izborniku Početne stranice. Izvještaj grupira studente po kriterijima koje odaberemo(ocjena, rezultat 1.kol., rezultat 2.kol...) |
| Način provjere | Kreiranje više različitih izvještaja na temelju više kriterija|
| Prioriteti [1-5] | 4 |
| Izvor/Porijeklo | Model praćenja APP - Korisnički zahtjevi |

| Identifikator | 5 |
| -| -
| Zahtjev | Prikaz statističkih podataka kolegija |
| Obrazloženje | Način uvida nastavniku u njihov kolegij kroz statistike, nastavnik ima uvid u prosječnu ocjenu i medijan kolegija kroz tekuću nastavnu godinu te tako i u prošle akademske godine. Vidi se razlika u rezultatima kroz kolokvije te nastavnik može vijdeti da li je normalna raspodjela rezultata na kolokviju|
| Način provjere | Unos podataka i provjera statistike |
| Prioriteti [1-5] | 3 |
| Izvor/Porijeklo | Model praćenja APP - Korisnički zahtjevi |

| Identifikator | 6 |
| -| -
| Zahtjev | Definiranje modela praćenja unutar softvera|
| Obrazloženje | Kroz programski kod definirat uvjete potpisa i prolaza studenata te na koji način se može ostvariti ocjena na kontinuiranom praćenju|
| Način provjere | Testiranje s različitim brojem bodova i provjera da li kod obuhvaća sve uvjete|
| Prioriteti [1-5] | 1 |
| Izvor/Porijeklo | Model praćenja APP - Korisnički zahtjevi |


| Identifikator | 7 |
| -| -
| Zahtjev | Grupni unos ocjena studenata |
| Obrazloženje | Radi efikasnosti omogućiti označavanje svih studenata koji su ostvarili određenu ocjenu ili broj bodova na kolokviju kako nastavnici nebi gubili vrijeme na sitnicama|
| Način provjere | Pokušaj grupnog unosa s različitim brojem studenata(od 5 do 300) |
| Prioriteti [1-5] | 2 |
| Izvor/Porijeklo | Model praćenja APP - Korisnički zahtjevi |

| Identifikator | 8 |
| -| -
| Zahtjev |  Prikaz detaljnih rezultata kontinuiranog praćenja|
| Obrazloženje | Zbog potreba unosa ocjene i provedbe ispitnog roka, potrebno je na kraju akademske godine i semestra, potrebno je nastavniku ispisati sve studente koji su položili preko kontinuiranog praćenja |
| Način provjere | "Mock test" u kojem će se unijeti lažni podatcii i provjerit vraća li sustav dobre rezultate|
| Prioriteti [1-5] | 2 |
| Izvor/Porijeklo | Model praćenja APP - Korisnički zahtjevi |



| Identifikator | 9 |
| -| -
| Zahtjev | Povezati Evaluation Manager s sa sustavom FOInastava|
| Obrazloženje | Kako bi pri promjeni modela praćenja kolegija ili pri ažuriranju bodovne skale, isti kolegij bio ažuriran i na sustavu FOI nastava tako da studenti budu pravovremeno obavješteni bez potrebe mijenjanja na više platformi|
| Način provjere | Kada softver izađe pokušat napravit promjene i provjerit jesu li se odrazile|
| Prioriteti [1-5] | 5 |
| Izvor/Porijeklo | Model praćenja APP - Korisnički zahtjevi |