# LEGO Harry Potter Collection – Model A

Studentski AI web projekt iz kolegija **Internetska platforma** na diplomskom studiju. Tema projekta je LEGO Harry Potter Collection, a cilj je vježba semantičkog HTML-a, oblikovanja pomoću CSS-a, responzivnog web-dizajna i pristupačnosti.

Projekt je izrađen uz pomoć umjetne inteligencije (ChatGPT/Codex), kroz tri uzastopna zadatka. Izvorni promptovi dokumentirani su na kraju ovog dokumenta.

**Autor:** Ivan Šiprak

## Pokretanje projekta

1. Preuzmi ili kloniraj repozitorij.
2. Otvori [index.html](index.html) u web-pregledniku.
3. Koristi navigaciju za pregled galerije, usporednu tablicu i demonstracijski kontaktni obrazac.

Za lokalni rad dovoljni su web-preglednik i isporučene datoteke. Projekt koristi HTML5 i CSS, bez vanjskih biblioteka, JavaScripta i poslužiteljskih komponenti.

## Funkcionalnosti

- **Početna stranica** s bannerom, naslovnicom kolekcije i opisima dviju igara u responzivnom Grid rasporedu.
- **Galerija** s četiri snimke igre, alternativnim opisima i poveznicama na izvorne slike te usporednom tablicom.
- **Kontakt** s četiri obavezna polja i ugrađenom HTML provjerom unosa.
- **Završna stranica** nakon valjanog unosa u demonstracijski obrazac.
- Zajednički CSS, navigacija pomoću Flexboxa, tamna pozadina sa zlatnim naglascima, prilagodljive slike i vidljiv fokus tipkovnice.

Kontaktni obrazac koristi `method="get"` i `action="hvala.html"`. Polja nemaju atribut `name`, stoga se unesene vrijednosti ne prosljeđuju u URL. Podaci se ne šalju kao poruka niti spremaju u bazu podataka. Za vježbu se koriste izmišljeni podaci.

## Struktura projekta

```text
Model_A/
├── README.md
├── index.html
├── galerija.html
├── kontakt.html
├── hvala.html
├── style.css
├── slike/
│   ├── banner.webp
│   ├── naslov-igre.png
│   ├── favicon.svg
│   ├── favicon.png
│   ├── prizor-1.webp
│   ├── prizor-2.webp
│   ├── prizor-3.webp
│   └── prizor-4.webp
└── docs/
    └── screenshots/
        ├── index-{390,768,1440}.png
        ├── galerija-{390,768,1440}.png
        ├── kontakt-{390,768,1440}.png
        └── hvala-{390,768,1440}.png
```

Oznaka širina u vitičastim zagradama predstavlja tri zasebne PNG datoteke za svaku stranicu.

## Rezultati testiranja

Završna provjera provedena je u Google Chromeu (verzija 159.0.8154.113) s emuliranim širinama prikaza od 390, 768 i 1440 CSS piksela. Sve četiri stranice učitane su u pregledniku, provjerene automatski i vizualno pregledane na snimkama cijelih stranica. Dodatno su strukturno provjereni HTML elementi, relativne putanje i poveznice.

### Responzivnost

| Širina prikaza | Početna – broj stupaca igara | Galerija – broj stupaca | Sve slike učitane | Horizontalno pomicanje stranice |
|---:|:---:|:---:|:---:|:---:|
| 390 px | 1 | 1 | Da | Nema |
| 768 px | 2 | 2 | Da | Nema |
| 1440 px | 2 | 2 | Da | Nema |

Kod svakog prikaza izmjereni omjer stranica bannera iznosio je približno 2,030, što odgovara izvornom omjeru slike od 1667 × 821 px. Tablica galerije stane unutar raspoložive širine na sva tri prikaza.

### Funkcionalne i strukturne provjere

| Kriterij | Rezultat | Način provjere |
|---|---|---|
| Jedan `h1`, UTF-8, `lang="hr"` i viewport na svakoj stranici | Zadovoljen | Strukturna provjera četiri dokumenta |
| Navigacija i unutarnje poveznice | Zadovoljen | Provjera putanja i otvaranje sekcije O igri u Chromeu |
| Banner prikazuje cijelu sliku | Zadovoljen | Mjerenje omjera i vizualni pregled |
| Četiri snimke igre s opisima i većim prikazom | Zadovoljen | Pregled slika i otvaranje svih četiriju poveznica |
| Tablica s naslovom, zaglavljima i dva podatkovna retka | Zadovoljen | Strukturna i vizualna provjera |
| Čitljivost na 390, 768 i 1440 px | Zadovoljen | Učitavanje dvanaest kombinacija stranice i širine, vizualni pregled |
| Pristup svim poveznicama, poljima i gumbu tipkovnicom | Zadovoljen | Tab na 390 px, provjerena vidljiva oznaka fokusa |
| Prazan obrazac zaustavlja potvrdu | Zadovoljen | Pokušaj potvrde u Chromeu |
| Neispravna e-mail adresa zaustavlja potvrdu | Zadovoljen | Unos neispravnog formata e-mail adrese |
| Valjan unos otvara `hvala.html` | Zadovoljen | Potvrda obrasca s izmišljenim podacima |
| Vrijednosti iz obrasca nisu uključene u URL | Zadovoljen | Provjera URL-a nakon potvrde |
| Nema tvrdnje o stvarnom slanju ili spremanju poruke | Zadovoljen | Pregled sadržaja kontakta i završne stranice |
| Povratak sa završne na početnu stranicu | Zadovoljen | Testirana poveznica |
| Početna stranica radi nakon završne dopune CSS-a | Zadovoljen | Ponovno učitavanje i provjera sadržaja |
| Sve relativne putanje do datoteka i slika | Zadovoljen | Strukturna provjera i učitavanje slika |
| Autorstvo, napomena o uporabi AI-ja i mjesta za izvore slika | Zadovoljen | Provjera sadržaja svih stranica |
| Potpuni podaci o izvorima slika | Potrebna ručna provjera | Nedostaju točni izvori bannera, naslovnice i favicona |
| Struktura direktorija | Zadovoljen | Provjera datoteka i slikovnih resursa |

Tipkovnička provjera obuhvatila je četiri interaktivna elementa na početnoj stranici, devet u galeriji, devet na stranici kontakta i pet na završnoj stranici.

### Snimke zaslona kao dokaz responzivnosti

Snimke su nastale tijekom stvarnog završnog testiranja u Chromeu. Svaka poveznica otvara izvorni PNG cijele stranice.

#### Početna stranica

| 390 px – mobilni | 768 px – tablet | 1440 px – računalo |
|:---:|:---:|:---:|
| [![Početna na 390 px](docs/screenshots/index-390.png)](docs/screenshots/index-390.png) | [![Početna na 768 px](docs/screenshots/index-768.png)](docs/screenshots/index-768.png) | [![Početna na 1440 px](docs/screenshots/index-1440.png)](docs/screenshots/index-1440.png) |

#### Galerija

| 390 px – mobilni | 768 px – tablet | 1440 px – računalo |
|:---:|:---:|:---:|
| [![Galerija na 390 px](docs/screenshots/galerija-390.png)](docs/screenshots/galerija-390.png) | [![Galerija na 768 px](docs/screenshots/galerija-768.png)](docs/screenshots/galerija-768.png) | [![Galerija na 1440 px](docs/screenshots/galerija-1440.png)](docs/screenshots/galerija-1440.png) |

#### Kontaktni obrazac

| 390 px – mobilni | 768 px – tablet | 1440 px – računalo |
|:---:|:---:|:---:|
| [![Kontakt na 390 px](docs/screenshots/kontakt-390.png)](docs/screenshots/kontakt-390.png) | [![Kontakt na 768 px](docs/screenshots/kontakt-768.png)](docs/screenshots/kontakt-768.png) | [![Kontakt na 1440 px](docs/screenshots/kontakt-1440.png)](docs/screenshots/kontakt-1440.png) |

#### Završna stranica

| 390 px – mobilni | 768 px – tablet | 1440 px – računalo |
|:---:|:---:|:---:|
| [![Zahvala na 390 px](docs/screenshots/hvala-390.png)](docs/screenshots/hvala-390.png) | [![Zahvala na 768 px](docs/screenshots/hvala-768.png)](docs/screenshots/hvala-768.png) | [![Zahvala na 1440 px](docs/screenshots/hvala-1440.png)](docs/screenshots/hvala-1440.png) |

## Izvori slika i autorstvo

- Banner, naslovnica igre i favicon – postojeće datoteke projekta; točan izvor potrebno je naknadno unijeti.
- Snimke iz igre – [WB Games](https://warnerbrosgames.com/game/LEGO-harry-potter-collection), prema dostavljenom referentnom materijalu.
- Web-projekt je neslužbeni studentski projekt za vježbu HTML-a i CSS-a izrađen uz pomoć umjetne inteligencije.

Prije javne objave potrebno je dopuniti autorsku oznaku i izvor nedokumentiranih slika te provjeriti prava na objavljivanje slikovnih materijala. LEGO i Harry Potter pripadaju svojim nositeljima prava.

## Izvorni promptovi

Slijede sva tri početna zadatka korištena za izradu modela A. Tekst je prikazan u zasebnim blokovima, uz normalizirane prijelome redaka.

<details>
<summary>Zadatak 1 – Izrada HTML strukture početne stranice</summary>

```text
Zadatak 1 – Izrada HTML strukture početne stranice

Ponašaj se kao frontend web-programer i izradi datoteku index.html za web-stranicu LEGO Harry Potter Collection, prema općim uputama projekta i priloženom referentnom prikazu.

1. Struktura HTML dokumenta

Koristi semantički HTML5 i pravilnu hijerarhiju elemenata.

Dokument mora sadržavati:

• <!DOCTYPE html>
• atribut lang="hr"
• deklaraciju UTF-8
• viewport za prilagodbu mobilnim uređajima
• naslov dokumenta
• meta podatak o autoru s vrijednošću IME_PREZIME_STUDENTA
• favicon u SVG i PNG formatu
• poveznicu na buduću vanjsku datoteku style.css

2. Zaglavlje i navigacija

Izradi zaglavlje koristeći element header i postojeću sliku slike/banner.webp.

Navigaciju izradi pomoću elementa nav i neuređene liste poveznica.

Poveznice moraju voditi na:

• Početna – index.html
• O igri – index.html#o-igri
• Galerija – galerija.html
• Kontakt – kontakt.html

Označi trenutačnu stranicu odgovarajućim atributom aria-current="page".

3. Glavni sadržaj

Koristi element main koji sadržava:

• glavni naslov LEGO Harry Potter Collection
• uvodni tekst o kolekciji igara
• postojeću sliku slike/naslov-igre.png, prema referentnom prikazu
• sekciju O igri s identifikatorom o-igri
• prikaz dviju igara:
– LEGO Harry Potter: Years 1–4
– LEGO Harry Potter: Years 5–7

Za prikaz pojedinačnih igara koristi semantičke elemente article, odgovarajuće podnaslove i kratke opise.

Poštuj hijerarhiju naslova h1, h2 i h3.

Svim sadržajnim slikama dodijeli smislen atribut alt.

4. Podnožje

Izradi element footer koji sadržava:

• autorsku oznaku s placeholderom IME_PREZIME_STUDENTA
• napomenu o uporabi umjetne inteligencije pri izradi
• izvore korištenih slika
• napomenu da je riječ o neslužbenom studentskom projektu za vježbu HTML-a i CSS-a

Ako izvori slika nisu dostupni, označi mjesto za njihov naknadni unos.

5. Provjera

Prije završetka provjeri:

• ispravnost osnovne HTML5 strukture
• postoji li točno jedan h1
• ispravnost hijerarhije naslova
• ispravnost relativnih putanja do slika
• ispravnost unutarnje poveznice na sekciju O igri
• postojanje alternativnih opisa slika
• mogućnost pristupa poveznicama tipkovnicom
• pravilno otvaranje i zatvaranje HTML elemenata

Poveznice na galeriju i kontakt predvidi u ovoj fazi, iako će pripadajuće datoteke biti izrađene naknadno.

6. Očekivani rezultat

Vrati jednu cjelovitu datoteku index.html, spremnu za spremanje i otvaranje u pregledniku.

Nemoj izrađivati CSS ni JavaScript. Nemoj koristiti inline stilove ni element style.

Nakon kôda ukratko objasni strukturu dokumenta, odabir semantičkih elemenata i rezultate provjere. Navedi što je potrebno dodatno provjeriti u pregledniku.
```

</details>

<details>
<summary>Zadatak 2 – Oblikovanje web-stranice pomoću CSS-a</summary>

```text
Zadatak 2 – Oblikovanje web-stranice pomoću CSS-a

Ponašaj se kao frontend web-programer specijaliziran za CSS i responzivni web-dizajn.

Na temelju priložene datoteke index.html, općih uputa projekta i slike referentnog izgleda izradi vanjsku CSS datoteku style.css.

Cilj je vizualno oblikovati postojeću HTML strukturu tako da rezultat što vjernije odgovara referentnom prikazu.

1. Vizualni identitet

Primijeni sljedeće smjernice:

• tamna pozadina web-stranice
• zlatni naglasci na naslovima, poveznicama i istaknutim elementima
• svijetla i čitljiva boja osnovnog teksta
• tipografija usklađena s referentnim prikazom
• dosljedni unutarnji i vanjski razmaci
• vizualno usklađeni obrubi i pozadine sadržajnih elemenata

Boje, veličine fontova, razmake i širinu sadržaja odredi prema priloženom prikazu.

Koristi CSS varijable za zajedničke vrijednosti gdje je to opravdano.

2. Zaglavlje i banner

Oblikuj zaglavlje i sliku banner.webp tako da:

• bude prikazana cijela slika
• svi likovi i logotip ostanu vidljivi
• izvorni omjer stranica slike ostane očuvan
• nema deformiranja ili neželjenog obrezivanja slike
• širina slike bude prilagođena raspoloživom prostoru

Nemoj koristiti fiksnu visinu ili način prikaza koji uzrokuje obrezivanje važnih dijelova bannera.

3. Navigacija

Za raspored navigacijskih elemenata koristi CSS Flexbox.

Osiguraj:

• pregledan raspored poveznica
• odgovarajuće razmake
• vizualnu oznaku aktivne stranice
• promjenu izgleda pri prelasku pokazivačem
• vidljivu oznaku fokusa pri navigaciji tipkovnicom
• prilagodbu navigacije manjim zaslonima bez JavaScripta

4. Glavni sadržaj

Oblikuj glavni sadržaj prema referentnom prikazu.

Koristi CSS Grid za raspored prikaza dviju igara.

Na većim zaslonima omogući prikaz igara u dva stupca, a na manjim zaslonima u jednom stupcu, u skladu s raspoloživim prostorom.

Oblikuj naslove, odlomke, slike, sekcije i elemente article.

Osiguraj dosljedan vizualni identitet i odgovarajuću maksimalnu širinu sadržaja.

5. Podnožje

Oblikuj podnožje u skladu s ostatkom stranice.

Zadrži čitljivost autorskih podataka, napomene o uporabi AI-ja, izvora slika i napomene o studentskom projektu.

6. Responzivnost i pristupačnost

Koristi relativne jedinice, fleksibilne širine i CSS media queries gdje su potrebni.

Stranica mora biti prilagođena širinama prikaza:

• 390 px – mobilni uređaj
• 768 px – tablet
• 1440 px – stolno računalo

Osiguraj:

• čitljivost teksta
• dovoljan kontrast teksta i pozadine
• prilagodljive slike
• vidljiv fokus interaktivnih elemenata
• izostanak neželjenog horizontalnog pomicanja
• očuvanje sadržaja pri promjeni širine zaslona

Nemoj uklanjati oznaku fokusa bez odgovarajuće vidljive zamjene.

7. Ograničenja

Zadrži postojeću HTML strukturu, sadržaj i nazive datoteka.

Nemoj koristiti JavaScript, Bootstrap, Tailwind ili druge vanjske biblioteke.

Ako je izmjena HTML-a nužna za ostvarivanje ciljnog prikaza, navedi točan element koji treba izmijeniti, predloženu izmjenu i razlog. Nemoj neprimjetno mijenjati postojeću strukturu.

8. Provjera

Provjeri:

• odgovara li CSS selektorima postojeće HTML datoteke
• prikazuje li banner cijelu sliku
• jesu li Flexbox i Grid pravilno primijenjeni
• je li navigacija prilagođena manjim zaslonima
• postoji li vidljiv fokus poveznica
• postoje li CSS pravila za tražene širine zaslona
• postoje li međusobno proturječna ili nepotrebno ponovljena CSS pravila

Ako imaš mogućnost prikaza stranice u pregledniku, provjeri je na širinama 390, 768 i 1440 px. U suprotnom navedi postupak ručne provjere.

9. Očekivani rezultat

Vrati cjelovitu datoteku style.css, spremnu za uporabu s postojećim dokumentom index.html.

Nakon kôda ukratko obrazloži:

• odabir boja i tipografije
• primjenu Flexboxa i Grida
• način prilagodbe različitim širinama zaslona
• način očuvanja cjelovitog prikaza bannera
• eventualna odstupanja od referentnog prikaza

Nemoj tvrditi da je vizualna provjera provedena ako stranica nije stvarno otvorena u pregledniku.
```

</details>

<details>
<summary>Zadatak 3 – Izrada galerije, kontaktnog obrasca i završne stranice</summary>

```text
Zadatak 3 – Izrada galerije, kontaktnog obrasca i završne stranice

Ponašaj se kao frontend web-programer i proširi postojeći projekt LEGO Harry Potter Collection.

Koristi priložene datoteke index.html i style.css, postojeće slikovne datoteke, opće upute projekta i priložene slike referentnog izgleda.

Izradi sljedeće datoteke:

• galerija.html
• kontakt.html
• hvala.html

Dopuni postojeću datoteku style.css pravilima potrebnim za oblikovanje novih stranica.

1. Zajednička struktura stranica

Na svim stranicama zadrži:

• semantičku HTML5 strukturu
• postojeće zaglavlje i banner
• istu navigaciju
• isti vizualni identitet
• favicon
• metapodatke o autoru
• zajedničku vanjsku CSS datoteku
• postojeće podnožje i napomene

Svaka stranica mora imati jedinstven naslov dokumenta i točno jedan h1.

Na odgovarajućim stranicama označi aktivnu navigacijsku poveznicu.

Poveznica O igri sa svih stranica mora voditi na index.html#o-igri.

2. Galerija – galerija.html

Izradi stranicu galerije prema priloženom referentnom prikazu.

Koristi četiri postojeće snimke igre:

• slike/prizor-1.webp
• slike/prizor-2.webp
• slike/prizor-3.webp
• slike/prizor-4.webp

Za svaku sliku koristi:

• element figure
• element img
• smislen alternativni opis
• element figcaption s kratkim opisom prizora
• poveznicu koja omogućuje otvaranje izvorne slike u većem prikazu

Opise prizora temelji na stvarnom sadržaju slika. Ako sadržaj slike nije moguće pregledati, nemoj izmišljati detalje.

Veći prikaz slike ostvari standardnom HTML poveznicom, bez JavaScripta.

Za raspored galerije koristi CSS Grid i prilagodi broj stupaca širini zaslona.

2.1. Tablični prikaz

Ispod galerije izradi tablicu s usporednim prikazom dviju igara:

• LEGO Harry Potter: Years 1–4
• LEGO Harry Potter: Years 5–7

Tablica mora sadržavati:

• element caption s nazivom tablice
• elemente thead i tbody
• zaglavlja stupaca pomoću elementa th
• odgovarajuće atribute scope
• točno dva podatkovna retka, po jedan za svaku igru

Stupce i podatke uskladi s priloženim referentnim prikazom. Ako nisu vidljivi, koristi naziv igre, obuhvaćene godine i kratak opis.

Tablica mora ostati čitljiva i na mobilnim uređajima.

3. Kontakt – kontakt.html

Izradi stranicu s pristupačnim kontaktnim obrascem prema priloženom referentnom prikazu.

Ako referentni prikaz ne određuje drugačije, obrazac treba sadržavati:

• ime i prezime
• e-mail adresu
• predmet poruke
• sadržaj poruke
• gumb za potvrdu unosa

Koristi odgovarajuće HTML elemente form, label, input, textarea i button.

Svako polje mora imati:

• vidljivu i razumljivu oznaku
• jedinstveni atribut id
• ispravnu povezanost atributa for i id
• odgovarajući tip unosa
• atribut required za obavezna polja

Za e-mail adresu koristi type="email".

Primijeni ugrađenu HTML provjeru unosa tako da:

• prazan obrazac nije moguće potvrditi
• neispravno oblikovana e-mail adresa zaustavlja potvrdu
• valjan unos otvara stranicu hvala.html

Koristi action="hvala.html" i method="get".

Budući da je obrazac isključivo demonstracijski, nemoj dodavati atribute name poljima koja sadržavaju osobne podatke ili tekst poruke. Time se omogućuje HTML provjera bez uključivanja unesenih vrijednosti u URL.

Nemoj koristiti atribut novalidate.

Nemoj koristiti JavaScript, poslužiteljske skripte, baze podataka ili vanjske servise za slanje poruka.

Uz obrazac jasno istakni da je riječ o demonstraciji HTML obrasca te da se uneseni podaci ne šalju kao poruka niti spremaju u bazu podataka. Uputi korisnika da koristi izmišljene podatke.

4. Završna stranica – hvala.html

Izradi demonstracijsku završnu stranicu koja se otvara nakon uspješne HTML provjere obrasca.

Stranica mora sadržavati:

• naslov zahvale
• objašnjenje da je stranica predviđena za prikaz nakon uspješne HTML provjere unosa
• jasnu napomenu da poruka nije stvarno poslana niti spremljena
• poveznicu za povratak na početnu stranicu

Nemoj prikazivati tvrdnje poput „Vaša poruka je uspješno poslana” ili „Kontaktirat ćemo vas uskoro”.

Zadrži zaglavlje, navigaciju, podnožje i dizajn ostalih stranica.

5. Dopuna CSS datoteke

Dopuni postojeći style.css pravilima za:

• responzivnu galeriju
• slike i njihove opise
• tablični prikaz
• kontaktni obrazac
• polja za unos i njihove oznake
• gumbe
• vidljiva stanja fokusa
• demonstracijsku završnu stranicu

Ponovno koristi postojeće CSS varijable, boje, tipografiju i zajedničke stilove.

Izbjegavaj dupliciranje postojećih pravila i nepotrebno korištenje !important.

Koristi dovoljno precizne CSS selektore kako nova pravila ne bi narušila izgled početne stranice.

6. Završna provjera projekta

Provjeri sljedeće kriterije:

• Sve stranice imaju jedan h1, UTF-8, lang="hr" i viewport.
• Navigacija i unutarnje poveznice vode na ispravna mjesta.
• Banner prikazuje cijelu sliku, uključujući likove i logotip.
• U galeriji su četiri priložene službene snimke s opisima i većim prikazom.
• Tablica ima caption, zaglavlja i dva retka o igrama.
• Stranice su čitljive na širinama 390, 768 i 1440 px.
• Tipkovnicom se može doći do svih poveznica, gumba i polja.
• Prazan obrazac zaustavljen je ugrađenom HTML provjerom.
• Neispravna e-mail adresa zaustavljena je ugrađenom HTML provjerom.
• Valjan unos otvara demonstracijsku završnu stranicu.
• Nema tvrdnje o stvarnom slanju ili spremanju poruke.
• Početna stranica radi i nakon zadnje dopune CSS-a.
• Sve relativne putanje do datoteka i slika su ispravne.
• Autorstvo, napomena o uporabi AI-ja i izvori slika zadržani su na svim stranicama.
• Konačna struktura projekta odgovara zadanoj strukturi direktorija.

7. Očekivani rezultat

Datoteke isporuči sljedećim redoslijedom:

1. galerija.html
2. kontakt.html
3. hvala.html
4. style.css – cjelovita ažurirana verzija

Vrati jednu cjelovitu datoteku po odgovoru. Nakon svake datoteke pričekaj zahtjev za nastavak.

Nemoj vraćati samo dijelove kôda niti koristiti oznake kojima se izostavlja postojeći sadržaj.

Nakon posljednje datoteke obrazloži izmjene, primijenjene HTML elemente, funkcionalnost obrasca i rezultate završne provjere.

Za svaki kriterij završne provjere navedi jedan od statusa:

• Zadovoljen
• Nije zadovoljen
• Potrebna ručna provjera

Nemoj označiti kriterij zadovoljenim na temelju pretpostavke ako je za njegovu potvrdu potrebno stvarno testiranje u pregledniku.
```

</details>
