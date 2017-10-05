SVEUČILIŠTE U ZAGREBU
FAKULTET ORGANIZACIJE I INFORMATIKE
V A R A Ž D I N
Stjepan Musa
SUSTAV ZA UPRAVLJANJE BAZAMA PODATAKA ORACLE 12C
ZAVRŠNI RAD
Varaždin, 2017.
SVEUČILIŠTE U ZAGREBU
FAKULTET ORGANIZACIJE I INFORMATIKE
V A R A Ž D I N
Stjepan Musa
Matični broj: 39130/10-I
Studij: Informacijski sustavi
SUSTAV ZA UPRAVLJANJE BAZAMA PODATAKA ORACLE 12C
ZAVRŠNI RAD
Mentor: Izv. prof. dr. sc. Kornelije Rabuzin
Varaždin, rujan 2017.
I
Sadržaj:
1. Uvod ...................................................................................................................................... 2
2. Povijesni razvoj sustava Oracle ............................................................................................. 3
3. Preuzimanje i instalacija sustava Oracle 12c ......................................................................... 5
3.1. Instalacija sustava Oracle 12c ........................................................................................ 5
3.2. Instalacija Oracle klijent paketa na Apache server ....................................................... 11
4. Sustav za upravljanje bazom podataka Oracle 12c ............................................................. 13
4.1. Container Database i Pluggable Databases .................................................................. 13
4.2. Oracle Enterprise Manager Database Express 12c ....................................................... 15
4.2.1. Kreiranje korisnika i uloge u EM Express 12c ...................................................... 16
4.3. Sigurnost sustava Oracle 12c ........................................................................................ 18
4.3.1. Oracle Key Vault ................................................................................................... 19
4.3.2. Oracle Audit Vault i vatrozid baze podataka ........................................................ 20
5. Primjer baze podataka i aplikacije ....................................................................................... 22
5.1. ERA dijagram ............................................................................................................... 23
5.2. Spajanje PHP aplikacije i Oracle baze podataka .......................................................... 25
5.3. Upiti i trigeri nad bazom ............................................................................................... 26
5.4. Primjer umetanja podataka u tablicu pomoću Oracle SQL Developera ....................... 28
6. Zaključak ............................................................................................................................. 32
7. Popis slika ............................................................................................................................ 33
8. Literatura ............................................................................................................................. 34
2
1. Uvod
Baze podataka se koriste u mnogim aplikacijama, pogotovo kada je riječ o internet stranicama, a sve su rjeĎe aplikacije koje nemaju neki oblik baze podataka. Tako je motivacija pri odabiru teme za završni rad bila upoznavanje sa novim sustavom za upravljanje bazom podataka, Oracle 12c, te pomoću tog sustava načiniti bazu koja će pohranjivati podatke za internet aplikaciju. U ovom radu biti će prikazani principi korištenja sustava, izrada baze podataka te prikaz korištenja baze podataka na konkretnom primjeru. Razlog odabira Oracle-a je intenzivno razvijanje sustava. Oracle, u prosjeku, izdaje novi sustav svake 2-4 godine i najrašireniji je sustav za upravljanje bazom podataka. Oracle je prvi komercijalno dostupan sustav za upravljanje relacijskim bazama podataka, odnosno sustav za upravljanje bazama podataka koji je baziran na relacijskom modelu.
Rad je podjeljen na osam poglavlja. Prvo poglavlje je uvod i u njemu je opisan osnovni cilj i motivacija za odabir ove teme završnog rada te su navedena poglavlja koja rad sadrži. Nakon uvoda slijedi nekoliko informacija o samoj povijesti Oracle-a, prvog komercijalnog sustava za upravljanje relacijskom bazom podataka.
Treće poglavlje opisuje kako instalirati sustav Oracle 12c na računalo te kako instalirati klijent paket na lokalni Apache server. Četvrto poglavlje opisuje sustav Oracle 12c, kako se koristi EM Express te nešto o sigurnosti sustava.
U petom poglavlju je prikazan primjer baze podataka i nešto vezano o aplikaciji. Prikazani su dijagrami koji opisuju bazu i aplikaciju, opisane su PHP skripte koje se koriste pri spajanju baze i aplikacije, opisani su izdvojeni upiti i unos podataka u bazu pomoću SQL Developera. Šesto poglavlje je zaključak u kojem su opisane prednosti i nedostaci korištenja sustava te odreĎeni problemi koji su nastajali tokom izrade završnoga rada.
Poglavlje šest prikazuje popis slika koje su izraĎene ili preuzete sa navedenih web stranica, te prikaz stranica na kojima se nalaze iste. Na samom kraju u osmom poglavlju je prikazana lista literature korištene pri izradi ovog rada od knjiga do službenih Oracle web stranica, te je naveden datum kada su informacije na tim stranicama bile dostupne.
3
2. Povijesni razvoj sustava Oracle
Oracle ima četrdeset godina staru povijest i svakim danom sve više napreduje, kako postaje ključan element u svakodnevnom poslovanju. U ovom poglavlju ćemo ukratko spomenuti povijest kojom se razvijao sustav, od prve verzije pa sve do aktualne verzije sustava Oracle 12c. U kolovozu 1977. godine Larry Ellison, Bob Miner, Ed Oates i Bruce Scott osnivaju Oracle. Oracle je prvotno bio nazvan po tadašnjem projektu na kojem su radili „Project Oracle“ za CIA, a tvrtka koja je razvijala sustav zvala se Systems Development Labs koja 1978. mijenja ime u Relational Software Inc. Project Oracle, prva verzija sustava, nikada nije službeno puštena u javnost. Slijedno tome, prva službena verzija Oracle-a bila je Oracle 2 koja je javnosti predstavljena 1979. godine. Zanimljiva je činjenica da je ova verzija ujedno i prvi sustav koji je koristio SQL te da je nisu htjeli nazvati prvom komercijalnom verzijom Oracle-a 1, kako ne bi ostvarili negativan izgled na tržištu. Prvi korisnici novog sustava bili su CIA i Američko ratno zrakoplovstvo. Godine 1982. opet dolazi do promjene imena tvrtke iz RSI-a u Oracle System Corporation kako bi se ime podudaralo sa nazivom baze podataka. Nakon prve komercijalne verzije, uslijedila je Oracle verzija 3 koja je razvijena u C programskom jeziku 1983. godine. Ova verzija imala je i nove mogućnosti spajanja podataka, što je povećalo optimizaciju Oracle-a. Unatoč napretku, Oracle već 1984. godine, zbog velike potražnje, izdaje verziju Oracle 4. Nova verzija omogućuje uvoz i izvoz izvješća, što omogućuje izradu izvješća na osnovu upita. UvoĎenjem inačice 5 u 1985. Oracle obraća pozornost na sve veće korištenje interneta u poslovnim sustavima. Pa je tako verzija 5 imala sposobnost povezivanja klijenata preko mreže do poslužitelja baze podataka. Godine 1986. Oracle pokreće inačicu 5.1, povećava sigurnost te mogućnost nadgledanja kada tko pristupa bazi podataka. Oracle inačica 6 je predstavljena 1988. godine te sa njom dolazi mnoštvo novih značajki, uključujući podršku za sustave velike brzine OLTP, mogućnost sigurnosne kopije za vrijeme rada sustava i zaključavanje samo retka ili redaka koji se trenutno koriste, a ne cijele tablice. Godina 1992. bila je velik skok za Oracle, tvrtka je najavila inačicu 7 koja je rezultat četverogodišnjeg teškog rada i dvije godine testiranja prije puštanja na tržište. Verzija donosi niz novih značajki i mogućnosti u područjima kao što su sigurnost, administracija, razvoj i performanse. U ovoj verziji stvorene su uloge kako bi se korisnicima i privilegijama olakšalo održavanje sigurnosti. Oracle verzija 8 pokrenuta je 1997. godine, osmišljena je za rad sa Oracle mrežnim računalom te je podržavala Javu, HTML i OLTP. Samo godinu dana kasnije Oracle je objavio Oracle 8i prvu bazu podataka za podršku web tehnologija, kao što je
4
Java i HTTP. Oracle Real Application Cluster dolazi s Oracle 9i bazom podataka 2001. godine. Ova verzija pruža softver za grupiranje u Oracle bazi podataka te podržava izvorni XML. Zbog brzog povećavanja broja podataka u bazi, Oracle razvija posebnu tehnologiju koja kompresijom smanjuje veličinu tablica za 3-10 puta. Nakon samo dvije godine, 2003.godine, Oracle pokreće verziju 10g. Centri podataka, dolaskom nove verzije, mogu djeliti hardverske resurse, čime se smanjuju troškovi. Oracle 10g je prva inačica sustava koja podržava 64-bitni operacijski sustav Linux te podržava poslužitelje koji uvelike smanjuju troškove infrastrukture kao što su UNIX iWindows poslužitelji, koji imaju visoku dostupnost. UvoĎenjem 10g Express Verzije u 2005. godini, Oracle je malim tvrtkama i tvrtkama koje su tek u nastanku pružio održivu opciju za integriranje Oracla na radno mjesto bez troškova. Oracle 11g predstavljena 2007. godine je verzija koja je uvela najviše novih značajki koje su omogućile administratorima i programerima da se brzo prilagode promjenama poslovnih zahtjeva, a ključevi prilagodbe su pojednostavljenje informacijske infrastrukture te korištenje automatizacije gdje god je to moguće. Godine 2013. Oracle objavljuje Oracle 12c bazu podataka koja klijentima pruža učinkovito korištenje svojih IT resursa, uz nastavak smanjenja troškova i poboljšanje razine usluga korisnicima. Sa datumom pisanja ovog rada (kolovoz. 2017.) Oracle je izdao ukupno 12 verzija sustava za upravljanje bazom podataka od kojih je aktualna verzija Oracle 12c Relese 1 (12.1) o kojoj je pisan ovaj rad.
5
3. Preuzimanje i instalacija sustava Oracle 12c
Kako biste mogli isprobati mogućnosti ovog sustava, potrebno ga je prethodno preuzeti na računalo te instalirati. Sustav je preuzet sa službene Oracle stranice1 za preuzimanje u svibnju 2017. godine, kao verzija Oracle Database 12c (12.1.0.1.0) za Microsoft Windows (x64). Odabirom željene verzije mora se prihvatiti ugovor o licenci Oracle Technology Network 2 (OTC), u kojem je jasno definiran svaki pojam koji se spominje u ugovoru te u kojem je, meĎu ostalim, navedeno i da Oracle ima vlasnička prava nad sustavom te da se sustav ne smije mijenjati i preprodavati. Nakon prihvaćanja ugovora o licenci i prijavljivanja na stranicu započinje preuzimanje ZIP datoteke koja nakon raspakiranja zauzima 5,76 GB.
3.1. Instalacija sustava Oracle 12c
Instalacija se vrši jednostavnom pohranom instalacijske ZIP datoteke te, nakon raspakiranja na računalo, pokretanjem instalacijskog čarobnjaka setup.exe. U slučaju da već postoji instalirana neka prethodna verzija ovog sustava, moguće je obaviti nadogradnju istoga na Oracle 12c. Instalacija je podjeljena na devet koraka i kao takva nije zahtjevna za instaliranje.
Prvi korak je konfiguracija sigurnosnih ažuriranja, upisivanje email adrese. Upisivanje nije obavezno, ali ukoliko se upiše email, na isti će dolaziti informacije vezane za moguće probleme za sigurnost sustava. (prikazano Slika 1.)
1Službena stranica za preuzimanje Oracle 12c http://www.oracle.com/technetwork/database/enterprise-edition/downloads/database12c-win64-download-2297732.html preuzeto 16.05.2017.
2OTC http://www.oracle.com/technetwork/licenses/standard-license-152015.html preuzeto 16.05.2017.
6
Slika 1. Konfiguracija sigurnosnih ažuriranja
Sljedeći prozor nam daje na odabir instalacijske opcije u kojima je ponuĎeno:
 Kreiranje i konfiguracija baze podataka
 Instalacija sustava za upravljanje bazom podataka bez kreiranja baze podataka
 Ažuriranje postojeće baze podataka
Odabrana je prva točka u kojoj će kreirati bazu podataka i instalirati sustav na računalo. (prikazano Slika 2.)
7
Slika 2. Instalacijske opcije
Nakon instalacijskih opcija, slijedi odabir sistemske klase, a na odabir imamo ponuĎeno:
 Klasa za stolno računalo
 Server klasa
Odabirom prve klase za stolno računalo ili laptop dobivamo bazu podatak koja je prilagoĎena za lokalni server na samom ureĎaju tako da su dopuštene minimalene konfiguracije. Server klasa služi za instalaciju sustava na server te omogućava napredne konfiguracije. Vidljivo na slici, odabrana je prva točka. (prikazano Slika 3.)
8
Slika 3. Sistem klase
Korak 4 nam služi da odaberemo sa kojeg korisničkog računa će se pokretati Oracle, pa tako možemo odabrati da
 Koristi virtualni račun
 Koristi postojeći Windows račun
 Kreiranje novog Windows računa
 Koristi Windows ugraĎeni račun.
Preporučeni odabir je virtualni račun te je i odabran vidljivo na slici. (prikazano Slika 4.)
9
Slika 4. Odabir računa
Sljedeći korak je instalacijska konfiguracija, a najvažniji dio instalacije je odreĎivanje gdje će se pohraniti i instalirati Oracle sustav te na kojoj lokaciji će biti pohranjena baza podataka. Skup znakova je automatski postavljen na Uncode(AL32UTF8) te je izdanje baze podataka postavljeno na Enterprise Edition (6.0GB). Nakon što smo postavili gore navedeno ili nismo morali ni mijenjati lokacije jer nam odgovaraju automatski popunjeni podaci, moramo unijeti ime baze te zaporku koja mora sadržavati minimalno 8 znakova, jedno veliko i jedno malo slovo. (prikazano Slika 5.)
10
Slika 5. Instal konfiguracija
Nakon konfiguracije ide provjera postoje li minimalni uvjeti za instalaciju sustava i mogućnost instaliranja konfiguracijskih zahtjeva. Sljedeći korak, sažetak instalacije, (prikazano Slika 6.) prikazuje globalne postavke sustava poput odabrane lokacije, koliko će sustav zauzeti memorije na ureĎaju, koliko je prostora preostalo na disku, itd. Prikazuje i podatke vezane za bazu podataka poput lokacije, memorije koju zauzima baza (1582 MB), itd. Nakon što je pregledan sažeti prikaz i, ukoliko nema promjena, klikom na gumb Install prelazi se na instalaciju sustava. Instalacijski korak traje ovisno o ureĎaju, oko 30 minuta, a prilikom instalacije imamo prikazane dijelove instalacijskog koraka koji se trenutno izvršava, tako je podjeljen na:
 Pripremu
 Kopiranje podataka
 Postavljanje
 Postavljanje Oracle baze
 Oracle konfiguracija baze podataka
Nakon što su svi koraci uspješno izvršeni, dolazi završna poruka koja obavještava da je instalacija uspješno završena te ispisuje poruku sa linkom za pristup Oracle Enterprise Manager Database Express (EM Express): https://localhost:5500/em.
11
Slika 6. Sažetak instalacije
3.2. Instalacija Oracle klijent paketa na Apache server
Kao što je u uvodu navedeno, za pokretanje aplikacije koja se spaja na lokalnu bazu podataka koristi se lokalni Apache server koji se pokreće preko XAMPP control panela v3.2.2. Nakon instalacije sustava i kreiranja baze podataka na računalo, potrebno je instalirati klijent paket za Oracle 12c na server kako bi mogli pristupiti i koristiti podatke iz baze sa Hypertext Preprocessor (PHP) programskim jezikom. Prvi korak bi bio provjeriti, pomoću naredbenog retka (eng. command prompt), postoji li baza na računalu. U comand promtu pokrećemo SQL*Plus3 interaktivni alat naredbenog retka koji se koriste za slanje SQL i PL / SQL upita u Oracle bazu podataka i kao takav se instalira sa svakom Oracle bazom podataka. Nakon pokretanja i unosa korisničkog imena, zaporke unosimo select ora_database_name from dual; upit koji će ispisati ime baze podataka. Kako je odgovor na upit ZRAD znamo da je baza kreirana. (prikazano Slika 7.)
3SQL*Plus https://docs.oracle.com/cd/B19306_01/server.102/b14357/qstart.htm preuzeto 23.08.2017.
12
Slika 7. SQLPlus
Klijent paket je preuzet sa službene Oracle stanice4, nakon prihvaćanja ugovora o licenci OTC i preuzimanja ZIP datoteke instantclient-basic-nt-12.2.0.1.0 istu treba raspakirati na onaj disk na kojem je instaliran sustav Oracle 12c. Nakon što je paket postavljen u odgovarajući direktorij, treba pronaći php.ini datoteku na XAMPP panelu, a adresa ini datoteke je C:\xampp\php\php.ini. Nakon otvaranja php.ini datoteke u nekom editoru, i ukoliko ne postoji ekstenzija php_oci8_12c.dll, u dokumentu dodajemo je tako što prekopiramo tekst extension=php_oci8_12c.dll u datoteku i instalacija Oracle 12c klijent paketa je završena.
4Službena stranica Oracle-klijent paket http://www.oracle.com/technetwork/topics/winsoft-085727.html preuzeto07.07.2017.
13
4. Sustav za upravljanje bazom podataka Oracle 12c
Oracle je najviše raširen sustav za upravljanje bazom podataka i pokriva najveći dio tržišta. Razlozi za to su duga tradicija i podržanost od većine operacijskih sustava. Oracle baza podataka omogućava pohranu, ažuriranje i efikasno dohvaćanje podataka, sa visokim stupnjem pouzdanosti i dobrim performansama. Najnovija generacija Oracle 12c (12.2) omogućuje pristup najbržoj i najpouzdanijoj tehnologiji preko hibridnoga Cloud-a. TakoĎer uključuje razne inovacije koje korisnicima olakšavaju transformaciju u Claud uz očuvanje svojih ulaganja u Oracle tehnologije.
4.1. Container Database i Pluggable Databases Spremnik baza podataka (eng. Container Database – CDB) je Oracle baza podataka koja minimizira potrebu za više baza podataka tako da ih konsolidira u jednu bazu podataka sa više priključnih baza podataka (eng.Pluggable Databases - PDB). U biti spremnik je skup shema, shema objekata i neshematskih objekata koji pripadaju PDB. Svaki CDB se sastoji od točno jednog korijena (eng. root) i točno jednog sjemena (eng. seed) PDB-a, te nijednog ili više PBD-ova kreiranih od korisnika. Ako izvršimo upit „select con_id, dbid, name from v$pdbs;“ ispisati će namse svi PDB-ovi, što se vidi na slici 8.
Korijen pohranjuje od Oracla priložene metapodatke, kao što je izvorni kod za PL/SQL. Pohranjuje i podatke od uobičajenog korisnika, korisnik koji je poznat svakom spremniku naziva CDB$ROOT. PDB sjeme je predložak koji se isporučuje sa sustavom, koji CDB može koristiti za stvaranje novih PDB-ova. Sjeme ima naziv PDB$SEED te se ne mogu dodavati ili mijenjati objekti u njemu. PDB je od korisnika kreiran entitet, koji se sastoji od korisnikovih podataka i koda koji je potreban za odreĎeni skup značajki. Na primjer, PDB može podržavati odreĎene aplikacije kao što je prikazano u primjeru kasnije. Ovisno o potrebama korisnika pdb se kreira naredbom :
CREATE PLUGGABLE DATABASE ORCLPDB ADMIN USER dba1 IDENTIFIED BY password
14
Slika 8. Prikaz izvršavanje upita nad bazom i sastav CDB-a na primjeru Postoji mogućnost kloniranja postojećeg PDB-a korištenjem naredbe CREATE PLUGGABLE DATABASE. Klonirati se može PDB ili ne–CDB (eng. non–CDB) tj. za klona izvor podataka može biti iz ne –CDB-a, kreirani klon se dodaje u CDB. Izvor može biti lokalni PDB ili u nekom udaljenom CDB-u.
U nastavku je prikazana slika 9. koja prikazuje CDB sa četiri spremnika korijenom, sjemenom i dva PDB-a. Svaki PDB posvećen je jednoj aplikaciji i ima svog administratora, dok CDB ima jednog administratora. Kao što je prikazano svi su povezani na Root pa tako uobičajeni korisnik SYSTEM može upravljati rootom i PDB-ovima. Na fizičkoj razini, ovaj primjer CDB-a ima bazu podataka i datoteke baze podataka, isto kao što ima i ne - CDB. Sljedeća SQL naredba klonira PDB pod nazivom test iz priključenog PDB-a pod nazivom ORCLPDB:
CREATE PLUGGABLE DATABASE test FROM ORCLPDB;
15
Slika 9. Prikaz CDB-a sa dva PDB-a [https://docs.oracle.com/database/121/CNCPT/cdbovrvw.htm#CNCPT89236]
4.2. Oracle Enterprise Manager Database Express 12c
Primarni, za upravljanje bazom podataka, je EM Express5 web alat, koji je ugraĎen unutar Oracle 12c baze podataka za upravljanje administrativnim zadacima nad bazom, kao što su upravljanje sigurnosti korisnika, upravljanje memorijom i pohranom baze. Moguće je pregledati performanse i informacije o bazi podataka. EM Expres je dostupan samo kada je baza podataka otvorena, što znači da se njime ne može pokrenuti baza podataka.
Pokretanje EM Expresa je jednostavno, u nekom od preglednika kopiramo link koji smo dobili od instalacijskog čarobnjaka. Pri kraju instalacije https://localhost:5500/em, kao što vidite, EM Expresa koristi Hyper Text Transfer Protocol Secure6 (HTTPS) port, što znači da je komunikacija izmeĎu preglednika i web stranice šifrirana. U koliko ne znamo broj HTPPS port za multilateralnu kontejner bazu podataka (eng. multitenant container databases – CDBs), dovoljno je u Control Panelu pokrenuti SQL*plus te izvršiti sljedeći SQL:
select dbms_xdb_config.gethttpsport() from dual;.
EM Express se može koristiti za upravljanje CDBs, ne – CDBs i PDBs (eng. Pluggable databases). Prilikom prvog prijavljivanja koristi se SYS ili SYSTEM račun kako bismo kreirali korisnika preko čijeg ćemo računa koristiti sustav, jer nije preporučljivo
5 EM Express http://docs.oracle.com/database/122/ADMQS/getting-started-with-database-administration.htm#GUID-BA75AD46-D22E-4914-A31E-C395CD6A2BBA (poglavlje 3.3) dostupno 30.08.2017.
6HTTPS https://www.instantssl.com/ssl-certificate-products/https.html dostupno 30.08.2017.
16
koristiti system račun u te svrhe. Lozinku za pristup računu smo odabrali kod instalacije sustava (Zr1234567).
Nakon prijave, otvara se naslovna stranica alata koja pruža informacije o okolini i statusu baze podataka, pa tako vidimo koliko dugo je baza pokrenuta, naziv baze, na kojem operacijskom sustavu je pokrenuta baza, je li pokrenut neki backup ili oporavak itd. Odjeljak Incidents prikazuje ako se dogodio neki incident u posljednjih 24 sata. Kada se gibamo pokazivačem po odjeljku Performance, istaknu se detaljne informacije ovisno o području grafa na kojeg smo nanijeli pokazivač. Slično tome, pokazivač nanesen na pohranu podataka (eng. data storage) prikazuje detaljne informacije o pohrani podataka. U odjeljku Resursi, (eng. resources) prikazani su grafovi za memoriju, pohranu podataka, aktivne sesije i Host CPU. U gornjem lijevom kutu nalazi se alatna traka koja prikazuje verziju sustava te opcije Configuration, Storage, Security i Performance. U gornjem desnom kutu nalazi se pomoć (eng. Help) u kojem imamo pristup Oracle Online Dokumentaciji, forumima i tehnološkoj mreži. U nastavku je prikaz korisnika koji koristi sustav te gumb za odjavu sa sustava, ispod gumba za odjavu se nalazi osvježi (eng. refresh) gumb,koji se preporučuje za osvježavanje stranice jer nema istu svrhu kao osvježi gumb od preglednika. (prikazano Slika 10.)
Slika 10. Naslovna stranica
4.2.1. Kreiranje korisnika i uloge u EM Express 12c
U ovom poglavlju je prikazano kako se koristi EM Express za kreiranje novog korisnika i prilagoĎene uloge te kako mu se dodaju prava pristupa sustavu i bazi podataka. Kao primjer kreirani korisnik „C##.PERO“ će razvijati aplikaciju za pristup bazi podataka, pa
17
će tako dobiti privilegiju za C##.APPDEV, CREATE SESSION i EM_EXPRESS_BASIC. PrilagoĎena uloga C##.APPDEV (eng. application developer role) je nova uloga kreirana u EM Expressu posebno za korisnike koji razvijaju aplikaciju za bazu podataka. Kako takvom korisniku nisu potrebna sva prava nad bazom, evo koja su mu dodijeljena u ulogu:
 CREATE PROCEDURE - Omogućuje korisniku stvaranje postupaka u svojoj shemi.
 CREATE SEQUENCE - Omogućuje korisniku stvaranje sekvenci u svojoj shemi.
 CREATE SYNONYM - Omogućuje korisniku izradu sinonima u svojoj shemi.
 CREATE TABLE - Omogućuje korisniku stvaranje tablica u svojoj shemi.
 CREATE TRIGGER - Omogućuje korisniku stvaranje okidača u svojoj shemi.
 CREATE VIEW - Omogućuje korisniku izradu prikaza u svojoj shemi.
Kreiranje uloge je jednostavan proces, u alatnoj traci odaberemo Security > Roles te nam se otvara prozor sa svim ulogama. Klikom na gumb Create Role otvara se čarobnjak u kojeg unosimo ime uloge, kako je prijavljeni korisnik C## tako i ime uloge mora započeti sa C##. Nakon unosa imena odabiremo koja prava želimo dodijeliti ulozi. (prikazano Slika 11.)
Slika 11. Čarobnjak za kreiranje uloge
Kako za ulogu, tako i za kreiranje korisnika postoji čarobnjak klikom na Security > User otvara se prozor korisnika te klikom na Create User pokreće se čarobnjak za kreiranje korisnika. Unosimo naziv korisnika C##.PERO kao što je bio slučaj kod unosa uloge i ovdje naziv mora započinjati sa „C##.“, način ovjere ostavljamo kao lozinku (eng. Password), unosimo lozinku koja mora sadržavati veliko i malo slovo te minimalno jedan broj (Lozinka za C##.PERO: Zrad123), ostale postavke ne mijenjamo. (prikazano Slika 12.) Ako želimo da
18
korisnik mora unijeti novu lozinku nakon što se prvi put prijavi odabrat ćemo Password Expired.
Slika 12. Čarobnjak za kreiranje korisnika
Sljedeći korak je prostor za tablice, kao zadani ostavljamo odabrani USER te kao privremeni isto ostavljamo odabrani TEMP. Dolazimo do zadnjeg koraka odabira privilegija, kao što je već ranije rečeno, odabiremo C##.APPDEV , EM_EXPRESS_BASIC i CREATE SESSION te sa odabirom privilegija kliknemo na OK i završavamo sa kreiranjem novog korisnika. EM_EXPRESS_BASIC7 kao i EM_EXPRESS_ALL uloge kreirane od strane sustava te su potrebne kako bi se kreirani korisnik mogao prijaviti u EM Express. EM_EXPRESS_BASIC uloga omogućuje korisniku da pristupi EM Expressu te da može pregledati stranice, ali ne može raditi promjene nad njima, dok EM_EXPRESS_ALL omogućuje EM_EXPRESS_ALL omogućuje EM_EXPRESS_ALL omogućuje EM_EXPRESS_ALL omogućuje pristup, pregle pristup, pregle davanje te izmjenu podataka davanje te izmjenu podataka davanje te izmjenu podataka davanje te izmjenu podataka . U koliko želimo vidjeti kako izgleda gotovi SQL za kreiranje korisnika klikom na gumb Show SQL prikazat će se potvrda kako bi mogli provjeriti odabrano.
4.3. Sigurnost sustava Oracle 12c
„Oracle 12c pruža višeslojnu zaštitu, uključujući kontrole za procjenu rizika, sprječavanje neovlaštenog otkrivanja podataka, otkrivanje i obavještavanje o aktivnostima
7EM_EXPRESS_BASIC http://docs.oracle.com/database/122/ADMQS/getting-started-with-database-administration.htm#ADMQS12090 (poglavlje 3.7) dostupno 30.08.2017.
19
baze podataka. Oracle 12c koji je sada dostupan u oblaku (eng. Cloud) i na lokalnoj razini, uvodi nove mogućnosti kao što su on-line i off-line šifriranje tabličnog prostora i analizu povlastica baze podataka. U kombinaciji sa Oracle Trezor Ključeva (eng. Oracle Key Vault - OKV), OAV ( eng. Oracle Audit Vault) i vatrozidom baze podataka, Oracle 12c pruža nenadmašne sposobnosti obrane u dubinu te pomaže organizacijama da se bave postojećim i novim zahtjevima sigurnosti i usklaĎenosti.“ 8 Sveobuhvatna slika sigurnosti sustava Oracle 12c prikazana je na slici 13.
Slika 13. Sveobuhvatana obrana u dubinu sustava Oracle 12c
[ http://www.oracle.com/ocom/groups/public/@otn/documents/digitalasset/2183928.png]
4.3.1. Oracle Key Vault
OKV9 korisnicima omogućuje jednostavnu primjenu enkripcije i drugih sigurnosnih rješenja, nudeći robustan, centralni memadžment za enkripciju, Oracle Wallest, Java Keystores i vjerodajnice (povjerljive datoteke). OKV omogućuje korisnicima brzu implementaciju enkripcije i ostalih sigurnosnih rješenja sa centralnim upravljanjem ključeva za enkripciju. Koristi različite Oracle sigurnosne tehnologije kako bi zaštitio ključeve, pa tako koristi Transparentna Enkripcija Podataka (eng. Transparent Data Encryption – TDE), a sve softverske aplikacije sa pojačanom sigurnošću koriste tehnologiju Oracle Linux i Oracle bazu 8Database Security http://www.oracle.com/technetwork/database/security/overview/index.html preuzeto 4.09.2017.
9 Oracle Key Vault http://www.oracle.com/technetwork/database/options/key-management/overview/index.html preuzeto 4.09.2017.
20
podataka za sigurnost, dostupnost i skalabilnost. Oracle Novčanici (eng. Oracle Wallets) i Java Keystores se često ručno distribuiraju preko poslužitelja i poslužiteljskih skupina.
OKV opisuje i pohranjuje sadržaj tih datoteka u glavni repozitorij, dopuštajući krajnjim točkama da nastave sa radom isključivo iz OKV-a koristeći lokalne kopije. Nakon arhiviranja Oracle Wallets i Java Keystores mogu se vratiti na poslužitelja ako su njihove lokalne kopije slučajno izbrisane ili su njihove lozinke zaboravljene. OKV pojednostavljuje dijeljenje Oracle Walleta preko klastera baze podataka kao što su Oracle RAC, Oracle Active Data Guard i Oracle GoldenGate. Sigurno dijeljenje Novčanika olakšava kretanje enkriptiranih podataka koristeći Oracle DataPump i Oracle Transportable Tabelspace. OKV se može koristiti sa Oracle Novčanicima iz svih podržanih izdanja Oracle Middleware i Oracle baze podataka.
Vjerodajnice sadrže SSH ključeve, Kerberos keytab datoteke i slične vjerodajnice su isto široko distribuirane bez prikladnih zaštitnih mehanizama. OKV pohranjuje vjerodajnice za dugoročni oporavak i kao back up. OKV te datoteke jednostavno može oporaviti ako je potrebno ili pruža pristup do njih i dijeli ih preko pouzdanih krajnjih točaka.
Upravljačka konzola se pokreće preko preglednika te olakšava administraciju OKV-a, odreĎivanje krajnjih točaka poslužitelja, sigurno upravljanje ključnim skupinama. Administratorske se uloge mogu podijeliti na ključeve, sustav i funkcije upravljanja revizijom za raspodjelu dužnosti. Korisnici s poslovnim odgovornostima mogu dobiti pristup svojim ključevima i novčanicima radi lakšeg upravljanja. Administratori primaju obavijesti e-poštom o važnim ažuriranjima i aktivnostima sustava, poput približavanja isteka zaporke ili ključa. Aplikacija je jednostavna za instalaciju te dolazi kao unaprijed konfigurirani sustav koji je moguće instalirati na x86 ili x64 operacijski sustav. Oracle Key Vault štiti ključeve i tajne poduzeća, a pojednostavljuje i centralizira upravljanje ključevima, Oracle Novčanikom, Java Keystores i tajnama..
4.3.2. Oracle Audit Vault i vatrozid baze podataka
OAV i pružaju prvu liniju obrane za baze podataka, operacijske sustave i direktorije. Vrlo precizan sustav prati i blokira neovlašteni SQL promet prije nego što dosegne bazu podataka. Podaci o aktivnostima nad bazom podataka prikupljenih na mrežnoj razini se kombiniraju s detaljnim podacima o reviziji za jednostavno izvještavanje i upozoravanje. Koristeći OAV i vatrozid, nadzor i praćenje baze podataka lako se može prilagoditi kako bi se zadovoljili sigurnosni zahtjevi korisnika. Na slici 14. prikazana je povezanost OAV-a i vatrozida baze te koje sve operacijske sustave podržavaju.
21
Slika 14. Povezanost OAV i vatrozida baze podataka [http://www.oracle.com/technetwork/database/database-technologies/audit-vault-and-database-firewall/overview/index.html]
Vatrozid sa velikom točnošću provjerava i pregledava SQl koji ulazi u bazu podataka te ovisno o tome odlučuje da li dopušta, prijavljuje, upozorava, nadomješta ili blokira SQL. Vatrozid podržava i djeli SQL upite na tri skupa: bijela lista, crna lista i lista iznimaka. Bijela lista je jednostavan skup odobreni upita koje vatrozid očekuje da će zaprimiti, ta lista se stvara tijekom vremena ili se razvije u testnom okruženju. Crna lista uključuje upite odreĎenih korisnika, IP adresa ili specifičnih tipova koji nemaju dopuštenje za pristup bazi podataka. Lista iznimki zasnovana na izuzeću pruža dodatnu fleksibilnost kako bi nadjačali pravila bijele ili crne liste. Provedba se može postići na temelju atributa, uključujući SQL kategorije, s obzirom na doba dana, aplikaciju i IP adresu. Ovakva fleksibilnost zajedno sa preciznim filtriranjem i analizom SQL upita omogućuje korisnicima da minimaliziraju lažna upozorenja i prikupljaju samo važne podatke. Sva dogaĎanja u vatrozidu zapisuju se u OAV koji omogućuje izvješćima da obuhvaćaju informacije koje se prate na mreži uz podatke revizije.
22
5. Primjer baze podataka i aplikacije
Primjer baze podataka napravljen je na lokalnoj Oracle 12c bazi podataka. Baza je konstruirana tako da pohranjuje i dostavlja podatke web aplikacije koja se pokreće na lokalnom Apache serveru. Kako bi se prikazalo korištenje baze podataka na nekom realnom primjeru, načinjena je aplikacija za pregled kino projekcija na raznim lokacijama. Aplikacija prepoznaje četiri različita korisnika: neregistrirani, registrirani korisnik, moderator te administrator. Ovisno o tome jeste li prijavljeni na sustav i kako ste se prijavili, imate i mogućnosti pregleda lokacija, pregleda projekcija na odreĎenim lokacijama, rezervaciju projekcija, lajkanje projekcija itd. U koliko se prijavite kao moderator možete dodavati projekcije na lokaciju na kojoj ste moderator te možete prihvaćati ili odbijati rezervacije korisnicima te imate uvid u statistiku lajkova. Administrator može dodatno još dodavati lokacije, dodjeljivati moderatora lokaciji, blokirati korisnika te ima pregled dnevnika. Kao neregistrirani korisnik ne možete rezervirati projekcije ni lajkati, možete pregledati lokacije i projekcije na njima te otvoriti dokumentaciju aplikacije i vidjeti podatke o autoru. Slika 15. prikazuje dijagram slučajeva korištenja (eng. use case diagram).
Slika 15. Dijagram slučajeva korištenja
23
5.1. ERA dijagram
„ERA dijagram je vrsta dijagrama koji se obično crta na samom početku izgradnje baze podataka, a koji omogućuje da se prikažu korisnički zahtjevi, odnosno definira struktura podataka u bazi. Iako postoje razlike u dostupnim alatima za modeliranje (tu se prvenstveno misli na notaciju kod crtanja dijagrama), ERA dijagram (obično) sadrži entitete, atribute i veze. Sam ERA dijagram je predstavio P. Chen 1976. godine. Danas je popularan i dijagram klasa (UML dijagram) koji se razvio iz ERA dijagrama, kao i neke druge tehnike i notacije (IDEF1X, ORM itd.).“10 ERA dijagram prikaz ove baze podataka koja se sastoji od 11 entiteta tj. tablica:
 Clan
 Rezervacije
 Tip korisika
 Projekcije
 Moderator lokacije
 Dnevnik
 Film
 Zanrovi
 Lokacije
 Lajkovi
 Države
Tablica Clan se sastoji od 10 atributa, korisnik popunjava skoro cijelu tablicu Clan prilikom registracije putem aplikacije. Atribute greska_prijava i status korisnik izravno ne popunjava nego se u te atribute upisuju zadane vrijednosti, koje se naknadno mijenjaju, ovisno o tome koliko je puta korisnik pogriješio lozinku prilikom prijave u sustav. Tablica Clan je vanjskim ključem povezana sa tablicom Tip_korisnika koja se sastoji od dva atributa primarnog ključa tablice te naziva tipa korisnika, kako aplikacija prepoznaje 4 tipa korisnika - admin, moderator, registrirani i neregistrirani korisnik. Moderator_lokacije je slabi entitet koji u sebi sadrži jedan primarni ključ te dva vanjska ključa sa kojima je povezan sa tablicama Lokacije i Clan. Svrha ovog entiteta je dodjeljivanje odreĎene lokacije moderatoru, jer jedan moderator može imati više lokacija i lokacija može imati više moderatora. U tablicu Lokacije se upisuje adresa lokacije kao i vanjski ključ koji je povezan sa tablicom Države. U koliko
10Kornelije Rabuzin (2014.) SQL – Napredne teme (str. 95)
24
korisnik rezervira neku projekciju i moderator mu odobri rezervaciju, podaci o vremenu rezervacije, broju zatraženih mjesta za odreĎenu projekciju od kojeg člana će se zapisati u tablicu Rezervacije. Entitet Projekcije osim što u sebi sadrži vrijeme početka i završetka projekcije i maksimalni broj sjedećih mjesta, sadrži i dva vanjska ključa na tablice Lokacije i Film. Tablica Film je vanjskim ključem povezana sa tablicom Zanrovi te sadrži atribute koji opisuju trajanje filma, naziv redatelja i sami naziv filma. Zanrovi je tablica koja sadrži jedinstveni primarni ključ i naziv filma. Tablica Dnevnik pohranjuje sve važnije radnje nad aplikacijom i u tablicu član zapisuje tko je kada napravio odreĎenu akciju npr. Odjava sa sustava, rezervacija projekcije itd. Slika 16. prikazuje ERA dijagram baze podataka.
Slika 16. ERA dijagram
25
5.2. Spajanje PHP aplikacije i Oracle baze podataka
U nastavku je prikazana skripta napisana u PHP programskom jeziku za spajanje PHP web aplikacije na Oracle bazu podataka. Prvo su deklarirane varijable u koje smo pohranili podatke poput korisničkog imena, lozinke te naziva same baze Zrad koja se pokreće na lokalnom serveru. Nakon deklariranja varijabli kreirana je funkcija spojiDB( ) koja koristi naredbu oci_connect( ), funkcija koja je instalirana na Apachi server sa Oracle klijent paketom.
Funkcija prima podatke unešene u varijable te služi za spajanje na bazu. Funkcija spojiDB( ) posjeduje i provjeru, u koliko je došlo do greške prilikom spajanja na bazu, ispisat će poruku „Neuspješno spajanje na bazu“. Sljedeća funkcija iz ove klase je funkcija slectDB( ) koja se koristi u samoj komunikaciji aplikacije i baze podataka. Funkcija zaprima varijablu $upit, varijabla poslana iz neke druge skripte koja u sebi sadrži upit koji joj je potreban te se potom spaja na bazu. Nakon spajanja poziva se oci_parse($conn, $upit) funkcija koja zaprima potvrdu o spajanju na bazu te joj se prosljeĎuje upit. Oci_parse priprema sql tekst pomoću veze na bazu te vraća pripremljenu izjavu koju prepoznaje i može je koristiti oci_bind_by_name(), oci_execute() i ostale funkcije, važno je da sql upit ne završava sa „ ; “ jer će oci_parse javiti grešku. Nakon što funkcija pripremi izjavu te je pohrani u varijablu $rezultat slijedi provjera, u koliko je došlo do greške ispisati će se poruka te mogući razlog zbog kojeg je došlo do greške i mjesto u programskom kodu na kojem je moguća greška. Nakon provjere slijedi već spomenuta funkcija oci_execute( ) koja izvršava izjavu te rezultat tog upita upisuje u varijablu $r a ti podaci se mogu preuzeti putem oci_fetch_array() funkcije. U nastavku se opet provjerava rezultat izvršavanja, odspaja se od baze sa funcion oci_close() te se rezultat vraća aplikaciji u obliku polja podataka.
<?php
class Baza {
const korisnik = "C##";
const lozinka = "12345";
const baza = "localhost/Zrad";
function spojiDB(){
$conn=oci_connect(self::korisnik,self::lozinka,self::baza);
if(!$conn){ echo "Neuspješno spajanje na bazu: ";}
return $conn;
}
26
function selectDB($upit){
$conn = $this->spojiDB();
$rezultat = oci_parse($conn,$upit);
if (!$rezultat) {
$e = oci_error($conn);
trigger_error(htmlentities($e['message']),E_USER_ERROR);}
$r=oci_execute($rezultat);
if (!$r) {
$e = oci_error($rezultat);
print htmlentities($e['message']);
print "\n<pre>\n";
print htmlentities($e['sqltext']);
printf("\n%".($e['offset']+1)."s", "^");
print "\n</pre>\n";}
oci_close($conn);
return $rezultat;}
}
}
5.3. Upiti i trigeri nad bazom
U nastavku su prikazani neki od upita koji se od aplikacije upućuju prema bazi podataka, ovisno o trenutnoj potrebi aplikacije za podacima iz jedne ili više tablica iz baze. Ovaj jednostavni upit broj 1. ispisuje cijeli sadržaj neke tablice ako, na primje,r uzmemo da je to tablica Dnevnik, upit će u varijabli $tablica zaprimiti vrijednost dnevnik i odabrani raspon straničenja koji se upisuje u varijable $limit_start i $limit_kraj. Povratni rezultat upita biti će ispisani svi redovi u zadanom rasponu ovisno o primarnom ključu tablice ID_dnevnik.
 Upit 1. - "SELECT * FROM ".$tablica." where ID_".$tablica." BETWEEN ".$limit_start."and ".$limit_kraj."";
Sljedeći upit koji je izdvojen (upit 2.) koristi RIGHT JOIN kako bi rezultat odgovora baze dao podatke odreĎenih atributa iz tri tablice Projekcije, Filmovi i Lajkovi. Iz tablice Projekcije upit uzima jedinstveni identifikator te početak i kraj projekcije, iz tablice Filmovi se preuzima naziv filma, a iz tablice Lajkovi se preuzima član koji je lajkao te vrijednost lajka. Ovaj upit kao i prethodni ima ograničenje broja redova koji će se ispisati samo što je ovdje korištena naredba ROWNUM umjesto BETWEEN.
27
 Upit 2. - "SELECT projekcije.ID_projekcije, filmovi.naziv, projekcije.od ,projekcije.do, lajkovi.lajk, lajkovi.clan FROM filmovi RIGHT JOIN projekcije ON projekcije.film=filmovi.ID_filmovi RIGHT JOIN lajkovi ON projekcije.ID_projekcije=lajkovi.projekcija where ROWNUM > ".$limit_start."and ROWNUM < ".$limit_kraj."";
Sljedeći upit (upit 3.) ispisuje podatke iz dvije tablice pomoću RIGHT JOIN-a i na sebi ima ograničenje tj. aplikacija pomoću $_SESSION['unos'] uz upit prosljeĎuje i varijablu. Ovisno o tome koju je vrijednost unio korisnik u tražilicu ovisi i rezultat izvršavanja ovog upita. Tako da će upit provjeriti uz pomoć naredbe LIKE i znaka „%“ je li početak ili čitavi atribut lokacija.grad, lokacija.ulica ili drzave.naziv jednak unešenoj vrijednosti.
 Upit 3. - "SELECT lokacija.ID_lokacija, drzave.naziv, lokacija.grad, lokacija.ulica, lokacija.broj from drzave RIGHT JOIN lokacija ON drzave.ID_drzave=lokacija.drzava WHERE lokacija.grad LIKE '".$_SESSION['unos']."%' OR lokacija.ulica LIKE '".$_SESSION['unos']."%' OR drzave.naziv LIKE '".$_SESSION['unos']."%' ";
Upit 4. pomoću LEFT JOIN-a spaja odabrane atribute iz tablice Clan i ulogu iz tablice Tip_korisnika. Nakon spajanja podataka u jednu tablicu, ispis se sortira pomoću naredbe ORDER BY po prvom stupcu, a to je u ovom slučaju clan.ID_clan.
 Upit 4. - SELECT clan.ID_clan, clan.ime, clan.prezime , clan.username, clan.lozinka, clan.email, tip_korisnika.uloga from clan LEFT JOIN tip_korisnika ON clan.tip_korisnika=tip_korisnika.ID_tip_korisnika order by 1";
U nastavku je prikazan okidač auto_ID koji je kreiran u bazi podataka zajedno sa sekvencom UVECAJ_ZA_1_DNEVNIK. Koristi se naredba CREATE OR REPLACE TRIGGER i dodjeljuje mu se gore navedeno ime, okidač će prije unosa u tablicu Dnevnik za svaki redak tablice upisati vrijednost koju dobiva od sekvence UVECAJ_ZA_1_DNEVNIK u stupac ID_DNEVNIK. Za kreiranje sekvence se koristi naredba CREATE SEQUENCE te se deklarira minimalna i maksimalna vrijednost, za koliko će se uvećavati vrijednost i sa kojom vrijednosti započima niz.
28
 Okidač - create or replace TRIGGER auto_ID
BEFORE INSERT ON DNEVNIK
FOR EACH ROW
BEGIN
SELECT UVECAJ_ZA_1_DNEVNIK.nextval
INTO :new.ID_DNEVNIK
FROM dual;
END;
 Sekvenca - CREATE SEQUENCE "C##"."UVECAJ_ZA_1_DNEVNIK" MINVALUE 1 MAXVALUE 9999999999999999999999999999 INCREMENT BY 1 START WITH 1 CACHE 20 NOORDER NOCYCLE NOKEEP NOSCALE GLOBAL ;
5.4. Primjer umetanja podataka u tablicu pomoću Oracle SQL Developera
Cijeli primjer baze podataka je konstruiran pomoću alata SQL Developer verzije 4.2.0.17 preuzete sa službene stranice. U nastavku je prikazano kako je popunjena tablica Clan sa podacima koristeći SQL Developer. Prvo je kreirana .xlsx datoteka koja u sebi sadrži isti broj i redosljed atributa kao i tablica Clan. Atributi su redom ID_clna, Ime, Prezime, Email, Username, Lozinka, Datum_rodjenja, Spol, Status, Greska_prijave i Tip_podataka, na slici 17. je prikazana popunjena excel datoteka.
Slika 17. Popunjena excel datoteka spreman za insert
29
Nakon što je tablica popunjena i spremljena u direktorij, započinjemo insert tablice Clan, tako da desnim klikom miša na tablicu Clan odaberemo Import Data... koji pokreće čarobnjak Data Import Wizard od 5 koraka. Prvi korak je pregled podataka, što zahtjeva odabir datoteke koju zelimo uvesti, te nakon odabira postoje mogućnosti poput postavljanja formata, preskakanja redova, ograničavanja maksimalnog broja ispisa. (prikazano Slika 18.)
Slika 18. Data Import Wizard – pregled podataka
U drugom koraku se odabire metoda uvoza, imamo na izbor izmeĎu insert i insert script metode, postoji mogućnost izmjene tablice u koju želimo unijeti podatke te ograničenje na minimalni broj upisanih redova. Korak tri nam služi da odaberemo stupce koje želimo uvesti iz xlsx datoteke, u našem slučaju su to svi stupci te nakon odabira u doĎe odvojenom odjeljku se prikazuju svi odabrani stupci sa podacima. (prikazano Slika 19.)
30
Slika 19. Data Import Wizard – odabir stupaca
Nakon odabira stupaca slijedi definiranje, sa lijeve strane se ispisuje prvi red iz excel tablice te se, atribut po atribut, dodaje atributima iz tablice Clan. Kada odaberemo jedan atribut u posebnom odjeljku, ispišu se svi podaci iz stupca u kojem se nalazi, te nakon što ga dodijelimo, možemo mijenjati tip podatka, veličinu ili razmjer. (prikazano Slika 20.) Nakon što je sve definirano, insert je završen te slijedi sažetak i kraj. Uspješan insert potvrĎuje poruka na ekranu.
31
Slika 20. Data Import Wizard – definiranje stupaca
32
6. Zaključak
Ovo poglavlje sažima rezultate rada, analiza prepreka na koje sam nailazio tokom rada sa sustavom. Oracle 12c je sustav koji se razvija već četiri desetljeća i svaka inačica od dosadašnjih 12 donosila je nešto novo.Tijekom uzastopnih izdanja Oracle baze podataka, Oracle nastavlja olakšavati nastojanja klijenata da standardiziraju, konsolidiraju i automatiziraju usluge baze podataka. Više od desetljeća, Oracle je prvi izbor za tisuće korisnika za svoje aplikacije i uvjerio sam se u to. Pristup informacijama o tome kako preuzeti kako kreirati kako koristiti sustav je više nego opširan na službenim stranicama, a i na neslužbenim, kako je sustav naveliko raširen. Oracle je ekonomičan i ima visoki stupanj dostupnosti, ako samo uzmemo u obzir Oracle službene stranice i dostupnost te lako pronalaženje potrebnih informacija. Pozitivnoj strani bi nadodao i EM Express alat koji se otvara preko preglednika i koji je jednostavan za koristiti i dobro služi kod nadzora baze podataka.
Jedine poteškoće sam imao kod instalacije oracle klijent paketa na lokalni Apache server, no kako je Oracle raširen sustav i često se koristi kao baza podataka PHP aplikacijama, lako sam riješio problem. Oracle 12c je kompaktan, jednostavan za koristiti, pristupačan i, prije svega, siguran sustav za upravljanje bazom podataka.
33
7. Popis slika
Slika 1. Konfiguracija sigurnosnih ažuriranja ............................................................................ 6
Slika 2. Instalacijske opcije ........................................................................................................ 7
Slika 3. Sistem klase ................................................................................................................... 8
Slika 4. Odabir računa ................................................................................................................ 9
Slika 5. Instal konfiguracija ..................................................................................................... 10
Slika 6. Sažetak instalacije ....................................................................................................... 11
Slika 7. SQLPlus ...................................................................................................................... 12
Slika 8. Prikaz izvršavanje upita nad bazom i sastav CDB-a na primjeru ............................... 14
Slika 9. Prikaz CDB-a sa dva PDB-a ....................................................................................... 15
Slika 10. Naslovna stranica ...................................................................................................... 16
Slika 12. Čarobnjak za kreiranje korisnika .............................................................................. 18
Slika 13. Sveobuhvatana obrana u dubinu sustava Oracle 12c ................................................ 19
Slika 14. Povezanost OAV i vatrozida baze podataka ............................................................. 21
Slika 16. ERA dijagram ........................................................................................................... 24
Slika 17. Popunjena excel datoteka spreman za insert ............................................................. 28
Slika 18. Data Import Wizard – pregled podataka ................................................................... 29
Slika 19. Data Import Wizard – odabir stupaca ....................................................................... 30
Slika 20. Data Import Wizard – definiranje stupaca ................................................................ 31
34
8. Literatura [1] About Oracle Database http://docs.oracle.com/database/122/ADMQS/introduction.htm#ADMQS0111 dostupno 01.09.2017 [2] Brief History of Oracle Databasehttps http://docs.oracle.com/database/121/CNCPT/intro.htm#CNCPT939 dostupno 01.09.2017. [3] Getting Started With Oracle Enterprise Manager Express http://www.oracle.com/webfolder/technetwork/tutorials/obe/db/12c/r1/2day_dba/12cr1db_ch3emexp/12cr1db_ch3emexp.html dostupno 05.09.2017. [4] Maleković M., Rabuzin K. (2016). Uvod u baze podataka. Varaždin : Fakultet organizacije i informatike [5] Oracle Audit Vault and Database Firewall http://www.oracle.com/technetwork/products/audit-vault/downloads/ds-security-avdf-3370177.pdf dostupno 01.09.2017. [6] Oracle Baza Podataka 12c http://www.oracle.com/technetwork/database/enterprise-edition/overview/index.html dostupno 30.08.2017. [7] Oracle Key Vault http://www.oracle.com/technetwork/database/options/key-management/overview/ds-security-key-vault-2256707.pdf dostupno 01.09.2017. [8] Rabuzin K. (2011). Uvod u SQL. Varaždin : Fakultet organizacije i informatike [9] Rabuzin K. (2014). SQL napredne teme. Varaždin : Fakultet organizacije i informatike [10] Spremnik baze podataka https://docs.oracle.com/database/121/CNCPT/cdbovrvw.htm#CNCPT89236 dostupno 01.09.2017. [11] The History of Oracle http://www.dba-oracle.com/t_history_oracle.htm dostupno 01.09.2017.