# Model_B – LEGO Harry Potter Collection

Neslužbeni studentski web-projekt izrađen u okviru kolegija **Internetska platforma**. Cilj projekta je primjena semantičkog HTML5, CSS3, responzivnog oblikovanja i pristupačnog demonstracijskog obrasca.

Projekt je izrađen uz pomoć umjetne inteligencije (ChatGPT/Codex), kroz tri uzastopna zadatka. Izvorni promptovi dokumentirani su na kraju ovog dokumenta.
Promptovi za Modela B izrađeni su prethodnim detaljnim analizama referentne web stranice ovog zadatka s ciljem testiranja detalja izvedbe.

**Autor:** Ivan Šiprak

## Struktura projekta

```text
Model_B/
├── README.md
├── lego-harry-potter/
│   ├── index.html
│   ├── galerija.html
│   ├── kontakt.html
│   ├── hvala.html
│   ├── style.css
│   └── slike/
│       ├── favicon.svg
│       ├── favicon.png
│       ├── banner.webp
│       ├── naslov-igre.png
│       ├── prizor-1.webp
│       ├── prizor-2.webp
│       ├── prizor-3.webp
│       └── prizor-4.webp
└── docs/
    └── snimke-zaslona/
        └── 12 PNG snimki zaslona (4 stranice × 3 širine)
```

## Pokretanje projekta

1. Preuzmi repozitorij.
2. U direktoriju `lego-harry-potter` otvori datoteku [index.html](lego-harry-potter/index.html) u web-pregledniku.
3. Koristi navigaciju za pristup galeriji i kontaktnom obrascu.

Projekt je statički i koristi lokalne, relativne putanje. Za rad je dovoljan web-preglednik s podrškom za HTML5 i CSS3.

## Stranice projekta

| Datoteka | Sadržaj |
|---|---|
| [index.html](lego-harry-potter/index.html) | Početna stranica s bannerom, prikazom dviju igara i pretpregledom galerije. |
| [galerija.html](lego-harry-potter/galerija.html) | Četiri snimke iz igre, poveznice na izvorne slike i usporedna tablica. |
| [kontakt.html](lego-harry-potter/kontakt.html) | Demonstracijski obrazac za prijedlog teme i promotivni poster. |
| [hvala.html](lego-harry-potter/hvala.html) | Završna demonstracijska stranica nakon validacije obrasca. |
| [style.css](lego-harry-potter/style.css) | Zajednička tipografija, paleta boja, rasporedi, komponente i responzivni stilovi. |

## Faze izrade

| Faza | Zadatak | Rezultat |
|---|---|---|
| Prompt 1 | Semantička HTML5 struktura početne stranice | `index.html` i lokalne slikovne datoteke |
| Prompt 2 | Vizualno oblikovanje i responzivnost | `style.css` i minimalna prilagodba oznake logotipa u HTML-u |
| Prompt 3 | Galerija, tablica, kontaktni obrazac i završna stranica | `galerija.html`, `kontakt.html`, `hvala.html` i dopunjeni `style.css` |

## Tehnologije i primijenjeni koncepti

- HTML5 i semantički elementi `header`, `nav`, `main`, `section`, `article`, `figure`, `figcaption` i `footer`.
- CSS3 varijable za boje, širine i razmake.
- Flexbox za vodoravne i vertikalne rasporede navigacije, poveznica i podnožja.
- CSS Grid za sadržajne stupce, kartice igara, galeriju i kontaktnu stranicu.
- Prilagodljiva tipografija pomoću `clamp()` i media queries na 1000, 760 i 560 px.
- Ljepljivo zaglavlje, vidljiv fokus tipkovnice, poveznica za preskakanje na glavni sadržaj i podrška za `prefers-reduced-motion`.
- Ugrađena HTML validacija obrasca.

Vizualni identitet čine tamna pozadina, zlatni naglasci, serifni naslovi i sans-serifni osnovni tekst. Banner zadržava izvorni omjer i prikazuje se u cijelosti pomoću svojstva `object-fit: contain`.

## Demonstracijski kontaktni obrazac

Obrazac koristi `action="hvala.html"` i `method="get"`. Preglednik provjerava obavezne podatke, format e-mail adrese i minimalnu duljinu ideje. Ime, e-mail i tekst ideje nemaju atribut `name`, pa se njihove vrijednosti ne pojavljuju u URL-u. Nenosobni odabiri teme, dijela kolekcije i demonstracijske dodatne opcije mogu se pojaviti kao parametri.

Obrazac je namijenjen nastavnoj demonstraciji. Poruka se stvarno ne šalje niti sprema u bazu podataka. Za testiranje koriste se izmišljeni podaci.

## Rezultati testiranja

### Okruženje i metoda

Testovi su provedeni lokalno u Google Chromeu u pozadinskom načinu rada. Sve četiri stranice učitane su pri širinama preglednika 1440, 768 i 390 px, ukupno **12 prikaza**. Programski su provjereni DOM struktura, lokalne putanje, učitavanje slika, širina dokumenta, raspored stupaca i fokus tipkovnice. Snimke svih prikaza pregledane su vizualno. U funkcionalnom testu obrasca korišteni su izmišljeni podaci, stvarni unos putem preglednika i ugrađena HTML validacija.

### Završna provjera

| Kriterij | Status | Nalaz |
|---|---|---|
| Jedan `h1`, UTF-8, `lang="hr"` i viewport na svim stranicama | Zadovoljen | Provjerena sva četiri HTML dokumenta. |
| Navigacija i unutarnje poveznice | Zadovoljen | Provjerene lokalne ciljane datoteke i identifikatori; otvorena poveznica na galeriju i izvornu sliku. |
| Cjelovit prikaz bannera | Zadovoljen | Očuvan izvorni omjer na svim trima širinama. |
| Četiri snimke galerije s opisima i većim prikazom | Zadovoljen | Provjereni redoslijed, alternativni opisi i poveznice na slikovne datoteke. |
| Tablica s naslovom, zaglavljima i dva podatkovna retka | Zadovoljen | Provjereni elementi `caption`, `th` i atributi `scope`. |
| Čitljiv prikaz na 390, 768 i 1440 px | Zadovoljen | Svih 12 prikaza bez horizontalnog pomicanja cijele stranice. |
| Pristupačnost poveznica, gumba i polja tipkovnicom | Zadovoljen | Prolazak tipkom Tab i vidljiv fokus. Radio grupa provjerena tipkom sa strelicom. |
| Prazan obrazac | Zadovoljen | Preglednik je zaustavio potvrdu obrasca. |
| Neispravan e-mail | Zadovoljen | Preglednik je zaustavio potvrdu zbog neispravnog formata. |
| Prekratka ideja | Zadovoljen | Unos kraći od 10 znakova zaustavljen je ugrađenom validacijom. |
| Međusobno isključive radio opcije | Zadovoljen | Nakon promjene odabira označena je točno jedna opcija. |
| Valjan unos otvara završnu stranicu | Zadovoljen | Otvorena je datoteka `hvala.html`. |
| Ime, e-mail i tekst ideje nisu u URL-u | Zadovoljen | U URL-u su se pojavili samo nenosobni parametri `tema`, `kolekcija` i `prati-projekte`. |
| Demonstracijske napomene | Zadovoljen | Završna stranica jasno navodi da poruka nije poslana niti spremljena. |
| Početna stranica radi nakon završne dopune CSS-a | Zadovoljen | Ponovno testirana na svim trima širinama. |
| Zajednička CSS datoteka | Zadovoljen | Sve četiri stranice učitavaju `style.css`. |
| Autorstvo, izvori slika i AI napomena | Zadovoljen | Provjereni na svim četirima stranicama. |
| Struktura web-projekta | Zadovoljen | Svih pet osnovnih datoteka i osam slikovnih datoteka na predviđenim mjestima. |
| Usporedba s referentnim slikama izgleda | Potrebna ručna provjera | Referentne slike nisu bile priložene uz promptove. |

### Rezultati responzivnosti

Zabilježena širina sadržajnog područja preglednika (bez okomite klizne trake) iznosila je 1425, 753 odnosno 375 px. Širina dokumenta odgovarala joj je na svim stranicama, čime je potvrđeno da cijela stranica nema neželjeno horizontalno pomicanje. Na mobilnom prikazu usporedne tablice omogućeno je pomicanje unutar njezina spremnika.

| Širina preglednika | Početna | Galerija | Kontakt | Završna |
|---|---|---|---|---|
| 1440 px | Dva stupca | Dva stupca | Dva stupca | Čitljiv prikaz |
| 768 px | Dva stupca | Dva stupca | Dva stupca | Čitljiv prikaz |
| 390 px | Jedan stupac | Jedan stupac | Jedan stupac | Čitljiv prikaz |

### Snimke zaslona

Snimke prikazuju završnu verziju projekta u pregledniku. Klik na pojedinu sliku otvara cjelovitu snimku u izvornoj razlučivosti.

#### Početna stranica

| Računalo (1440 px) | Tablet (768 px) | Mobilni uređaj (390 px) |
|---|---|---|
| [![Početna stranica – 1440 px](docs/snimke-zaslona/index-1440.png)](docs/snimke-zaslona/index-1440.png) | [![Početna stranica – 768 px](docs/snimke-zaslona/index-768.png)](docs/snimke-zaslona/index-768.png) | [![Početna stranica – 390 px](docs/snimke-zaslona/index-390.png)](docs/snimke-zaslona/index-390.png) |

#### Galerija

| Računalo (1440 px) | Tablet (768 px) | Mobilni uređaj (390 px) |
|---|---|---|
| [![Galerija – 1440 px](docs/snimke-zaslona/galerija-1440.png)](docs/snimke-zaslona/galerija-1440.png) | [![Galerija – 768 px](docs/snimke-zaslona/galerija-768.png)](docs/snimke-zaslona/galerija-768.png) | [![Galerija – 390 px](docs/snimke-zaslona/galerija-390.png)](docs/snimke-zaslona/galerija-390.png) |

#### Kontakt

| Računalo (1440 px) | Tablet (768 px) | Mobilni uređaj (390 px) |
|---|---|---|
| [![Kontakt – 1440 px](docs/snimke-zaslona/kontakt-1440.png)](docs/snimke-zaslona/kontakt-1440.png) | [![Kontakt – 768 px](docs/snimke-zaslona/kontakt-768.png)](docs/snimke-zaslona/kontakt-768.png) | [![Kontakt – 390 px](docs/snimke-zaslona/kontakt-390.png)](docs/snimke-zaslona/kontakt-390.png) |

#### Završna stranica

| Računalo (1440 px) | Tablet (768 px) | Mobilni uređaj (390 px) |
|---|---|---|
| [![Završna stranica – 1440 px](docs/snimke-zaslona/hvala-1440.png)](docs/snimke-zaslona/hvala-1440.png) | [![Završna stranica – 768 px](docs/snimke-zaslona/hvala-768.png)](docs/snimke-zaslona/hvala-768.png) | [![Završna stranica – 390 px](docs/snimke-zaslona/hvala-390.png)](docs/snimke-zaslona/hvala-390.png) |

## Izvori slikovnih materijala i napomene

- Banner potječe iz dostavljenog promotivnog materijala.
- Snimke igre potječu iz dostavljenih slikovnih datoteka, uz [službenu stranicu WB Games](https://warnerbrosgames.com/game/LEGO-harry-potter-collection) kao navedeni izvor.
- LEGO i Harry Potter pripadaju svojim nositeljima prava.
- Stranica je neslužbeni studentski projekt izrađen uz pomoć AI-ja.

## Izvorni promptovi

U nastavku su sva tri inicijalna prompta korištena za izradu projekta. Sačuvani su u cijelosti kao povijesna dokumentacija postupka izrade, uključujući tada navedene lokalne putanje i zahtjeve.

<details>
<summary>Prompt 1 – Izrada HTML strukture</summary>

````text
# Izrada HTML strukture web-stranice LEGO Harry Potter Collection

## 1. Kontekst i cilj projekta

Izradi početnu stranicu web-projekta LEGO Harry Potter Collection prema priloženoj slici referentnog izgleda.

Riječ je o neslužbenom studentskom projektu za vježbu HTML-a i CSS-a u okviru kolegija Internetska platforma.

U ovoj fazi zadatak je izraditi semantički ispravnu HTML5 strukturu početne stranice, bez vizualnog oblikovanja pomoću CSS-a.

## 2. Radni direktorij i datoteke

U trenutačnom radnom direktoriju izradi poddirektorij `lego-harry-potter`.

Konačna struktura projekta nakon svih triju faza treba biti:

```text
lego-harry-potter/
├── index.html
├── galerija.html
├── kontakt.html
├── hvala.html
├── style.css
└── slike/
    ├── favicon.svg
    ├── favicon.png
    ├── banner.webp
    ├── naslov-igre.png
    ├── prizor-1.webp
    ├── prizor-2.webp
    ├── prizor-3.webp
    └── prizor-4.webp
```

Kopiraj navedene slike u poddirektorij `slike` novog projekta. Nemoj mijenjati izvorne datoteke, njihove nazive, formate ili sadržaj.

U ovoj fazi izradi samo `index.html` i pripremi direktorij sa slikama. Ostale datoteke bit će izrađene u sljedećim fazama.

Nemoj koristiti postojeći HTML ili CSS referentne stranice kao gotovo rješenje. Koristi priloženu sliku ciljnog izgleda i zahtjeve navedene u ovom promptu.

## 3. Tehnički zahtjevi

Koristi:

- semantički HTML5;
- hrvatski jezik;
- relativne putanje do lokalnih datoteka;
- preglednu strukturu i dosljedno uvlačenje kôda.

HTML dokument mora sadržavati:

- deklaraciju `<!DOCTYPE html>`;
- atribut `lang="hr"`;
- kodiranje UTF-8;
- viewport;
- meta opis stranice;
- meta podatak o autoru s vrijednošću `IME_PREZIME_STUDENTA`;
- naslov dokumenta „Početna | LEGO Harry Potter”;
- favicon u SVG i PNG formatu;
- poveznicu na buduću vanjsku datoteku `style.css`.

Nemoj izrađivati CSS, JavaScript, inline stilove ni element `style`.

## 4. Zaglavlje i navigacija

Na vrhu stranice izradi semantičko zaglavlje pomoću elementa `header`.

Zaglavlje treba sadržavati tri cjeline:

- tekstualni logotip na lijevoj strani;
- glavnu navigaciju u središnjem dijelu;
- oznaku „Studentski projekt” na desnoj strani.

Tekstualni logotip treba imati dva retka:

- LEGO HARRY POTTER
- COLLECTION

Logotip treba biti poveznica na početnu stranicu.

Glavna navigacija mora sadržavati poveznice:

- Početna – `index.html`
- O igri – `index.html#kolekcija`
- Galerija – `galerija.html`
- Kontakt – `kontakt.html`

Koristi element `nav` i neuređenu listu.

Označi početnu stranicu atributom `aria-current="page"`.

Dodaj pristupačnu poveznicu „Preskoči na sadržaj” koja vodi na glavni sadržaj s identifikatorom `sadrzaj`.

## 5. Glavni sadržaj

Glavni sadržaj organiziraj pomoću elementa `main` i sljedećih pet sadržajnih cjelina.

### 5.1. Promotivni banner

Neposredno nakon zaglavlja i navigacije prikaži sliku:

`slike/banner.webp`

Banner treba biti unutar glavnog sadržaja, a ne unutar zaglavlja.

Koristi elemente `figure`, `img` i odgovarajući `figcaption`.

Banner prikazuje promotivni vizual kolekcije s Harryjem, Hermionom i Ronom.

Izvorne dimenzije slike su 1667 × 821 px.

Pripremi HTML strukturu tako da se poslije pomoću CSS-a može prikazati cijela slika bez obrezivanja likova ili logotipa.

### 5.2. Uvodna sekcija

Izradi uvodnu sekciju predviđenu za raspored u dva stupca.

Lijevi stupac:

- manja oznaka „LEGO Harry Potter Collection”;
- glavni naslov `h1`: „Sedam godina. Jedna čarolija.”;
- drugi dio naslova semantički istakni elementom `em`.

Desni stupac:

- uvodni odlomak o Harryju, Hermioni, Ronu i istraživanju čarobnjačkog svijeta LEGO kockica;
- poveznica „Upoznaj kolekciju” na `#kolekcija`;
- poveznica „Službena stranica igre” na službenu stranicu izdavača.

Službena poveznica:
https://warnerbrosgames.com/game/LEGO-harry-potter-collection

### 5.3. Sekcija O igri

Izradi sekciju s identifikatorom `kolekcija`.

Sadržaj sekcije:

- manja oznaka „O kolekciji”;
- naslov `h2`: „Dva poglavlja. Isti čarobnjački svijet.”;
- kratak opis kolekcije koja objedinjuje dvije LEGO Harry Potter igre.

Ispod naslova izradi dva sadržajna elementa `article`, predviđena za prikaz jedan pored drugoga.

Prvi prikaz igre:

- slika `slike/prizor-4.webp`, koja prikazuje LEGO likove na metlama iznad igrališta;
- oznaka „Years 1–4”;
- naslov `h3`: „Prvi koraci u Hogwartsu”;
- kratak opis prve četiri godine Harryjeve priče;
- poveznica „Istraži prizore” na `galerija.html#prizori`.

Drugi prikaz igre:

- slika `slike/prizor-1.webp`, koja prikazuje dvoboj Harryja i Voldemorta među ruševinama;
- oznaka „Years 5–7”;
- naslov `h3`: „Priča se nastavlja”;
- kratak opis kasnijih godina i završetka pustolovine;
- poveznica „Usporedi igre” na `galerija.html#usporedba`.

U oba prikaza slika treba biti prije tekstualnog sadržaja.

### 5.4. Pretpregled galerije

Izradi sekciju koja sadržava:

- manju oznaku „Prizori iz igre”;
- naslov `h2`: „Svijet koji vrijedi istražiti.”;
- poveznicu „Otvori cijelu galeriju” na `galerija.html`.

Ispod naslova prikaži dvije slike pomoću elemenata `figure` i `figcaption`.

Prvi prizor:

- `slike/prizor-2.webp`;
- kategorija „Istraživanje”;
- naslov „Tajne ispod dvorca”;
- opis prizora s velikom zelenom LEGO zmijom u podzemnoj kamenoj dvorani.

Drugi prizor:

- `slike/prizor-3.webp`;
- kategorija „Svijet igre”;
- naslov „Neobična mjesta”;
- opis prizora s neobičnom građevinom i zmajevima na nebu.

Obje slike moraju biti poveznice na odgovarajuće izvorne slikovne datoteke radi otvaranja većeg prikaza.

Sve četiri snimke igre imaju dimenzije 1200 × 678 px.

### 5.5. Poziv na aktivnost

Prije podnožja izradi zasebnu sekciju koja sadržava:

- manju oznaku „Tvoja ideja”;
- naslov `h2`: „Koji bi prizor ti odabrao?”;
- tekst „Predloži temu za sljedeću studentsku stranicu.”;
- poveznicu „Predloži temu” na `kontakt.html`.

HTML strukturu pripremi za naknadno oblikovanje teksta na lijevoj i gumba na desnoj strani.

## 6. Podnožje

Izradi zajedničko podnožje pomoću elementa `footer`.

Gornji dio podnožja treba sadržavati:

- poveznicu „LEGO Harry Potter” na početnu stranicu;
- tekst „Čarobnjački svijet. Ispričan kockicama.”;
- poveznice Galerija, Kontakt i WB Games.

Donji dio podnožja treba sadržavati:

- © IME_PREZIME_STUDENTA;
- napomenu da je stranica izrađena uz pomoć AI-ja;
- napomenu „Neslužbeni studentski projekt iz HTML-a i CSS-a.”;
- izvor bannera: dostavljeni promotivni materijal;
- izvor snimki igre: službena stranica WB Games;
- napomenu da LEGO i Harry Potter pripadaju svojim nositeljima prava.

Koristi isti placeholder `IME_PREZIME_STUDENTA` u svim dijelovima dokumenta u kojima se navodi autor.

## 7. Pristupačnost i kvaliteta HTML-a

Osiguraj:

- točno jedan `h1`;
- logičnu hijerarhiju naslova;
- smislen alternativni opis svake sadržajne slike;
- jedinstvene identifikatore;
- pristupačne nazive navigacijskih područja;
- mogućnost korištenja poveznica tipkovnicom;
- sigurnosni atribut `rel="noopener"` na poveznicama koje se otvaraju u novoj kartici.

## 8. Provjera

Prije završetka provjeri:

- postojanje svih potrebnih metapodataka;
- semantičku ispravnost HTML strukture;
- postojanje točno jednog `h1`;
- ispravnost relativnih putanja do slika;
- točan raspored i redoslijed slika;
- ispravnost poveznice na sekciju `#kolekcija`;
- ispravnost poveznice za preskakanje na glavni sadržaj;
- postojanje autorstva, izvora slika i napomene o uporabi AI-ja.

Poveznice na galeriju i kontakt predvidi odmah, ali napomeni da će postati potpuno funkcionalne nakon izrade preostalih stranica.

## 9. Očekivani rezultat

Izradi i spremi cjelovitu datoteku `lego-harry-potter/index.html`.

Nemoj u ovoj fazi izrađivati CSS ni dodatne HTML stranice.

Prikaži cjelovit HTML kôd, ukratko objasni strukturu dokumenta, korištene semantičke elemente i rezultate provjere.

Navedi sve eventualne neispunjene zahtjeve. Nemoj tvrditi da je provedeno testiranje koje stvarno nije izvršeno.
````

</details>

<details>
<summary>Prompt 2 – Vizualno oblikovanje</summary>

````text
# Vizualno oblikovanje web-stranice LEGO Harry Potter Collection

## 1. Kontekst i cilj

Nastavi rad na postojećem projektu `lego-harry-potter`.

Koristi prethodno izrađenu datoteku `index.html`, postojeće slikovne datoteke i priloženu sliku referentnog izgleda.

Izradi vanjsku CSS datoteku `style.css` koja će početnu stranicu oblikovati prema ciljnom prikazu.

Cilj je primijeniti CSS za oblikovanje teksta, boja, razmaka, navigacije, slika, rasporeda elemenata i responzivnosti.

Nemoj koristiti gotovi CSS referentne stranice.

## 2. Tehnička ograničenja

Koristi isključivo CSS3.

Nemoj koristiti:

- JavaScript;
- Bootstrap;
- Tailwind;
- vanjske CSS biblioteke;
- vanjske fontove;
- inline stilove.

Analiziraj postojeću HTML strukturu i prilagodi CSS selektore klasama i identifikatorima u dokumentu.

Zadrži postojeći sadržaj, poveznice i semantičku strukturu.

Ako je izmjena HTML-a nužna, obrazloži razlog i predloži minimalnu izmjenu. Nemoj neprimjetno mijenjati sadržaj prethodno izrađene stranice.

## 3. Vizualni identitet

Koristi tamnu, elegantnu paletu boja sa zlatnim naglascima.

Definiraj CSS varijable za sljedeće vrijednosti:

- glavna pozadina: `#0b0d19`;
- pozadina sadržajnih sekcija: `#121624`;
- svjetlija površina: `#1a2031`;
- zlatni naglasci: `#e3c181`;
- osnovni tekst: `#f5f0e7`;
- sekundarni tekst: `#b8bdcb`;
- obrubi: `#30364a`;
- vidljivi fokus: `#bba3ff`.

Za osnovni tekst koristi Arial ili Helvetica, a za naslove Georgia ili Times New Roman.

Naslovi trebaju biti velikog formata, normalne debljine i elegantnog serifnog izgleda.

Istaknuti dio glavnog naslova prikaži zlatnom bojom i kurzivom.

Manje nadnaslove oblikuj velikim tiskanim slovima, zlatnom bojom i povećanim razmakom između slova.

Koristi `clamp()` za prilagodljive veličine glavnih naslova.

Osnovna veličina teksta neka bude približno 16 px, s proredom oko 1,7.

## 4. Opći raspored stranice

Ukloni zadane vanjske margine elementa `body`.

Primijeni `box-sizing: border-box`.

Glavni sadržaj organiziraj u centrirani spremnik maksimalne širine približno 1180 px.

Na većim zaslonima ostavi bočne margine od približno 32 px, a na mobilnim uređajima približno 18 px.

Za glavne sadržajne sekcije koristi vertikalne razmake od približno 80 px na računalu i 48 px na mobilnim uređajima.

Vizualni rezultat treba djelovati prozračno, pregledno i dosljedno.

## 5. Zaglavlje i navigacija

Oblikuj zajedničko zaglavlje kao tamnu vodoravnu traku s tankim donjim obrubom.

Koristi Flexbox za raspored:

- tekstualni logotip lijevo;
- navigacija u središnjem dijelu;
- oznaka „Studentski projekt” desno.

Visina zaglavlja na računalu treba biti približno 92 px.

Zaglavlje treba ostati vidljivo pri vertikalnom pomicanju stranice pomoću svojstva `position: sticky`.

Tekstualni logotip prikaži u dva retka:

- gornji redak svijetle boje i serifnog fonta;
- donji redak manjim slovima, zlatnom bojom i povećanim razmakom između slova.

Navigacijske poveznice rasporedi vodoravno.

Aktivnu poveznicu označi zlatnom bojom i donjim obrubom.

Dodaj odgovarajuća stanja `hover` i `focus-visible`.

Na manjim zaslonima navigacija se mora moći prelomiti bez horizontalnog pomicanja i bez JavaScripta.

## 6. Promotivni banner

Banner treba biti smješten neposredno ispod zaglavlja.

Za razliku od ostalog sadržaja, maksimalna širina bannera treba biti približno 1440 px.

Slika mora:

- zauzimati cijelu raspoloživu širinu;
- zadržati izvorni omjer 1667 : 821;
- imati automatsku visinu;
- biti prikazana u cijelosti;
- ostaviti vidljivima sve likove i logotip.

Koristi `object-fit: contain` gdje je potrebno.

Nemoj koristiti `object-fit: cover` za banner, fiksnu visinu koja obrezuje sliku ili sliku kao pozadinu ako bi time bio izgubljen dio vizuala.

## 7. Uvodna sekcija

Koristi CSS Grid za raspored u dva približno jednaka stupca.

Lijevo prikaži nadnaslov i glavni naslov velikog formata.

Desno prikaži uvodni odlomak i dvije poveznice:

- „Upoznaj kolekciju” oblikuj kao zlatni gumb;
- „Službena stranica igre” oblikuj kao tekstualnu poveznicu.

Za akcijske poveznice koristi Flexbox.

Na mobilnim uređajima prikaži sadržaj u jednom stupcu, redoslijedom naslov, opis i poveznice.

## 8. Sekcija O igri

Sekcija treba imati nešto svjetliju tamnu pozadinu i tanke gornje i donje obrube.

Naslov sekcije i uvodni opis rasporedi jedan pored drugoga na većim zaslonima.

Dva prikaza igara organiziraj pomoću CSS Grida u dva jednaka stupca, s razmakom približno 30 px.

Svaka kartica igre treba imati:

- tamnu pozadinu;
- tanki obrub;
- sliku na vrhu;
- omjer slike 1200 : 678;
- tekstualni sadržaj ispod slike;
- unutarnje razmake približno 30 px;
- zlatni nadnaslov;
- serifni naslov;
- sekundarni tekst svjetlije sive boje;
- istaknutu tekstualnu poveznicu.

Slike u karticama trebaju imati dosljedan omjer stranica i ne smiju biti deformirane.

Na uskim zaslonima kartice prikaži jednu ispod druge.

## 9. Pretpregled galerije

Koristi CSS Grid za prikaz dviju slika u jednakim stupcima.

Ispod svake slike prikaži:

- kategoriju zlatne boje;
- naslov prizora;
- kratak opis sekundarnom bojom teksta.

Slike trebaju imati omjer 1200 : 678 i blago zaobljene kutove.

Pri prelasku pokazivačem možeš primijeniti diskretno povećanje slike unutar njezina spremnika.

Osiguraj da je poveznica na cijelu galeriju jasno vidljiva.

## 10. Poziv na aktivnost

Sekciju „Koji bi prizor ti odabrao?” oblikuj kao široku izdvojenu sadržajnu traku.

Koristi diskretan tamnoljubičasti gradijent između boja `#202035` i `#302843`.

Dodaj tanke zlatnosmeđe obrube.

Pomoću Flexboxa rasporedi tekstualni sadržaj lijevo, a zlatni gumb „Predloži temu” desno.

Na mobilnim uređajima elementi trebaju biti jedan ispod drugoga.

## 11. Podnožje

Podnožje oblikuj tamnijom pozadinom `#080a12`.

Gornji dio organiziraj pomoću Flexboxa:

- naziv projekta i kratki opis lijevo;
- poveznice desno.

Donji dio odvoji tankim vodoravnim obrubom.

Autorske podatke, izvore slika i napomene oblikuj manjim, ali čitljivim tekstom.

Placeholder imena i prezimena autora istakni zlatnom bojom.

## 12. Responzivnost

Koristi CSS media queries i fleksibilne rasporede.

Predložene prijelomne širine:

- 1000 px – smanjenje razmaka i skrivanje sekundarne oznake „Studentski projekt”;
- 760 px – zaglavlje, uvod i poziv na aktivnost prelaze u vertikalni raspored;
- 560 px – kartice igara i galerija prelaze u jedan stupac.

Obavezno prilagodi i provjeri prikaz na širinama:

- 1440 px;
- 768 px;
- 390 px.

Na 1440 px stranica treba imati širok centrirani sadržaj i raspored u dva stupca gdje je predviđeno.

Na 768 px zadrži odgovarajući raspored u dva stupca ako sadržaj ostaje čitljiv.

Na 390 px sadržaj treba biti organiziran u jedan stupac, bez neželjenog horizontalnog pomicanja.

## 13. Pristupačnost

Osiguraj:

- dovoljan kontrast teksta i pozadine;
- vidljiv fokus poveznica i gumba;
- funkcionalnu poveznicu za preskakanje na glavni sadržaj;
- razmak između elemenata dovoljan za korištenje dodirnim zaslonom;
- pravilno vizualno skrivanje pomoćnog teksta bez uklanjanja njegove dostupnosti čitačima zaslona;
- prikaz svih unutarnjih odredišta ispod ljepljivog zaglavlja.

Poštuj postavku korisnika `prefers-reduced-motion` tako da se nepotrebne animacije i glatko pomicanje mogu isključiti.

## 14. Provjera

Prije završetka provjeri:

- jesu li CSS selektori usklađeni s postojećim HTML dokumentom;
- je li vanjska CSS datoteka pravilno povezana;
- prikazuje li se banner u cijelosti;
- je li primijenjen Flexbox;
- je li primijenjen CSS Grid;
- jesu li slike proporcionalne;
- je li aktivna navigacijska poveznica vidljiva;
- je li fokus tipkovnice jasno označen;
- postoji li horizontalno pomicanje stranice;
- je li prikaz čitljiv na 390, 768 i 1440 px;
- odgovara li rezultat priloženom ciljnom prikazu.

Ako imaš mogućnost, pokreni stranicu u pregledniku i stvarno provjeri sve tri širine.

## 15. Očekivani rezultat

Spremi cjelovitu datoteku `lego-harry-potter/style.css`.

Prikaži cjelovit CSS kôd i ukratko obrazloži:

- organizaciju CSS pravila;
- odabir boja i tipografije;
- primjenu Flexboxa;
- primjenu CSS Grida;
- responzivnost;
- pristupačnost;
- način očuvanja cjelovitog prikaza bannera.

Navedi eventualne izmjene HTML-a i razlog njihove primjene.

Nemoj tvrditi da je provjera u pregledniku provedena ako nije stvarno izvršena.
````

</details>

<details>
<summary>Prompt 3 – Galerija, kontaktni obrazac i demonstracijska završna stranica</summary>

````text
# Izrada galerije, kontaktnog obrasca i demonstracijske završne stranice

## 1. Kontekst i cilj

Nastavi rad na postojećem projektu `lego-harry-potter`, koristeći prethodno izrađene datoteke `index.html` i `style.css`, postojeće slikovne datoteke i priložene slike referentnog izgleda.

Izradi:

- `galerija.html`;
- `kontakt.html`;
- `hvala.html`.

Dopuni postojeću datoteku `style.css` pravilima potrebnim za oblikovanje novih stranica.

Cilj je proširiti web-stranicu galerijom, semantički ispravnom tablicom i pristupačnim demonstracijskim HTML obrascem.

Koristi isključivo HTML5 i CSS3, bez JavaScripta, vanjskih biblioteka, poslužiteljskih skripti i baza podataka.

## 2. Zajednička struktura stranica

Sve nove stranice moraju koristiti isti dizajn kao početna stranica.

Zadrži:

- tekstualni logotip;
- zajedničko zaglavlje;
- glavnu navigaciju;
- oznaku studentskog projekta;
- poveznicu za preskakanje na glavni sadržaj;
- zajedničku datoteku `style.css`;
- favicon u SVG i PNG formatu;
- postojeće podnožje;
- autorstvo s placeholderom `IME_PREZIME_STUDENTA`;
- napomenu o uporabi AI-ja;
- izvore slika;
- napomenu o neslužbenom studentskom projektu.

Svaka stranica mora imati točno jedan `h1`, odgovarajući naslov dokumenta, UTF-8, `lang="hr"` i viewport.

Na svakoj stranici pravilno označi aktivnu navigacijsku poveznicu.

Navigacija mora voditi na:

- Početna – `index.html`;
- O igri – `index.html#kolekcija`;
- Galerija – `galerija.html`;
- Kontakt – `kontakt.html`.

Veliki promotivni banner `banner.webp` prikazuje se samo na početnoj stranici. Nemoj ga ponavljati na ostalim stranicama.

## 3. Galerija – galerija.html

### 3.1. Uvod u galeriju

Ispod zajedničkog zaglavlja izradi uvodni dio galerije.

Sadržaj:

- manja oznaka „Galerija”;
- naslov `h1`: „Čarolija je u detaljima.”;
- drugi dio naslova istakni zlatnom bojom i kurzivom;
- kratak uvodni odlomak koji korisnika upućuje da odabere jednu od četiri slike za prikaz u većoj veličini.

Uvodni dio treba biti lijevo poravnat.

### 3.2. Prikaz slika

Izradi sekciju s identifikatorom `prizori`.

Koristi CSS Grid za raspored četiri slike u dva stupca i dva retka na većim zaslonima.

Obavezno zadrži sljedeći redoslijed slika:

Prvi redak, lijevo:

- datoteka `slike/prizor-4.webp`;
- kategorija „Let i pustolovina”;
- naslov „Iznad igrališta”;
- opis LEGO likova na metlama iznad igrališta.

Prvi redak, desno:

- datoteka `slike/prizor-2.webp`;
- kategorija „Istraživanje”;
- naslov „Tajne ispod dvorca”;
- opis velike zelene LEGO zmije u podzemnoj kamenoj dvorani.

Drugi redak, lijevo:

- datoteka `slike/prizor-3.webp`;
- kategorija „Svijet igre”;
- naslov „Neobična mjesta”;
- opis neobične građevine i zmajeva na nebu.

Drugi redak, desno:

- datoteka `slike/prizor-1.webp`;
- kategorija „Akcija”;
- naslov „Dvoboj čarolijama”;
- opis Harryja i Voldemorta u dvoboju među ruševinama.

Za svaki prizor koristi:

- `figure`;
- `img`;
- smislen atribut `alt`;
- `figcaption`;
- kategoriju;
- naslov;
- kratak opis.

Slike trebaju imati dosljedan omjer 1200 : 678.

Svaka slika mora biti HTML poveznica na pripadajuću izvornu slikovnu datoteku, radi otvaranja većeg prikaza.

Veći prikaz ostvari standardnom HTML poveznicom, bez JavaScripta ili vanjskih biblioteka.

Ispod galerije navedi izvor svih četiriju snimki:

https://warnerbrosgames.com/game/LEGO-harry-potter-collection

### 3.3. Usporedna tablica

Ispod galerije izradi sekciju s identifikatorom `usporedba`.

Sadržaj:

- manja oznaka „Kolekcija na jednom mjestu”;
- naslov `h2`: „Koji dio priče istražuješ?”.

Izradi HTML tablicu s naslovom:

„Igre uključene u LEGO Harry Potter Collection”

Tablica mora sadržavati sljedeće podatke:

| Igra | Razdoblje priče | Dio kolekcije |
|---|---|---|
| LEGO Harry Potter: Years 1–4 | 1.–4. godina | Da |
| LEGO Harry Potter: Years 5–7 | 5.–7. godina | Da |

Koristi `table`, `caption`, `thead`, `tbody`, `tr`, `th` i `td`.

Pravilno primijeni `scope="col"` za nazive stupaca i `scope="row"` za nazive igara.

Tablica mora imati točno dva podatkovna retka.

Zaglavlje tablice oblikuj tamnom svjetlijom pozadinom i zlatnim tekstom.

Dodaj tanke obrube između redaka i dovoljne unutarnje razmake.

Na mobilnim uređajima osiguraj čitljivost tablice. Ako je potrebno, dopusti horizontalno pomicanje samo unutar spremnika tablice, a ne cijele stranice.

## 4. Kontakt – kontakt.html

### 4.1. Raspored stranice

Glavni sadržaj kontaktne stranice organiziraj pomoću CSS Grida u dva približno jednaka stupca.

Lijevi stupac treba sadržavati uvod, promotivni poster i napomenu o demonstracijskom obrascu.

Desni stupac treba sadržavati obrazac.

Na mobilnom uređaju elemente rasporedi jedan ispod drugoga.

### 4.2. Lijevi stupac

Prikaži:

- manju oznaku „Kontakt”;
- glavni naslov `h1`: „Tvoja sljedeća čarolija.”;
- drugi dio naslova istakni zlatnom bojom i kurzivom;
- kratak tekst kojim pozivaš korisnika da predloži temu i opiše ideju za vlastitu web-stranicu.

Ispod uvodnog teksta izradi blok koji sadržava postojeću sliku:

`slike/naslov-igre.png`

Izvorne dimenzije postera su 213 × 320 px.

Poster prikaži u širini približno 145 px, uz očuvanje omjera stranica.

Pored postera prikaži tekst:

„Hogwarts, čarolije ili nova galerija? Dobra stranica počinje jasnom idejom.”

Ispod postera i pratećeg teksta dodaj napomenu:

„Demonstracijski obrazac za nastavu. Podaci se ne šalju kao poruka niti spremaju u bazu podataka. Koristi izmišljene podatke.”

### 4.3. Desni stupac – obrazac

Izradi obrazac s naslovom „Predloži temu”.

Obrazac oblikuj kao izdvojenu tamnu karticu s tankim obrubom i unutarnjim razmakom približno 34 px.

Koristi sljedeće elemente obrasca, navedenim redoslijedom.

1. Ime

- oznaka „Ime (obavezno)”;
- tekstualno polje `type="text"`;
- obavezan unos;
- maksimalno 60 znakova;
- odgovarajući atribut `autocomplete`.

2. E-mail

- oznaka „E-mail (obavezno)”;
- polje `type="email"`;
- obavezan unos;
- ugrađena HTML provjera formata e-mail adrese.

3. Tema stranice

Koristi element `select` s opcijama:

- Odaberi temu;
- Hogwarts;
- Čarolije;
- Likovi;
- Galerija.

Polje nije obavezno.

4. Koji dio kolekcije biraš?

Koristi `fieldset` i `legend`.

Izradi dvije međusobno isključive opcije pomoću elemenata `input type="radio"`:

- Years 1–4;
- Years 5–7.

Obje opcije trebaju imati isti atribut `name`, kako bi činile jednu grupu.

Prva opcija treba biti unaprijed odabrana.

5. Tvoja ideja

- oznaka „Tvoja ideja (obavezno)”;
- element `textarea`;
- obavezan unos;
- najmanje 10 znakova;
- najviše 1000 znakova;
- približno pet redaka za unos;
- placeholder „Moja stranica prikazivala bi…”.

6. Dodatna opcija

Izradi neobavezni `input type="checkbox"` s oznakom:

„Želim pratiti nove studentske projekte (demo).”

Ova opcija služi isključivo demonstraciji HTML elementa i ne predstavlja stvarnu prijavu.

7. Gumb

Izradi zlatni gumb tipa `submit` s tekstom „Provjeri obrazac”.

Ispod gumba prikaži napomenu:

„Preglednik provjerava unos. Slijedi demonstracijska završna stranica.”

### 4.4. Funkcionalnost obrasca

Koristi:

- `action="hvala.html"`;
- `method="get"`;
- ugrađenu HTML validaciju;
- standardne HTML elemente obrasca.

Obrazac mora spriječiti:

- potvrdu praznog obrasca;
- potvrdu obrasca s neispravno oblikovanom e-mail adresom;
- unos ideje kraće od zadanog minimuma.

Valjan unos treba otvoriti `hvala.html`.

Nemoj koristiti JavaScript, atribut `novalidate`, vanjske servise, baze podataka ni poslužiteljske skripte.

Budući da se radi o demonstracijskom obrascu, nemoj dodavati atribute `name` poljima koja sadržavaju ime, e-mail ili tekst poruke, kako njihove vrijednosti ne bi bile uključene u URL.

Radio gumbi trebaju zadržati zajednički atribut `name` potreban za ispravan rad grupe. Njihova nenosobna vrijednost može se pojaviti kao parametar URL-a.

Nemoj tvrditi da obrazac stvarno šalje ili sprema poruke.

### 4.5. Pristupačnost obrasca

Svako polje treba imati vidljivu oznaku.

Pravilno poveži oznake i polja atributima `for` i `id`, odnosno omatanjem polja elementom `label`.

Obavezna polja označi vizualno i atributom `required`.

Osiguraj logičan redoslijed navigacije tipkovnicom i jasno vidljiva stanja fokusa.

Placeholder ne smije zamijeniti vidljivu oznaku polja.

## 5. Demonstracijska završna stranica – hvala.html

Izradi završnu stranicu s istim zaglavljem, navigacijom, podnožjem i vizualnim identitetom kao ostale stranice.

Sadržaj treba uključivati:

- manju oznaku „Demonstracija obrasca”;
- naslov `h1`: „Hvala na tvojoj ideji!”;
- objašnjenje da je stranica predviđena za prikaz nakon HTML provjere obrasca;
- jasnu napomenu da poruka nije stvarno poslana niti spremljena;
- poveznicu „Povratak na početnu” na `index.html`;
- poveznicu za povratak na kontaktni obrazac.

Nemoj prikazivati tvrdnje poput „Vaša poruka je uspješno poslana” ili „Kontaktirat ćemo vas uskoro”.

Stranica je statična i ne treba stvarno obrađivati unesene podatke.

## 6. Dopuna CSS datoteke

Dopuni postojeći `style.css` pravilima potrebnim za oblikovanje novih stranica.

Zadrži postojeće CSS varijable, paletu boja, tipografiju, razmake i zajedničke komponente.

Dodaj stilove za:

- uvodne naslove podstranica;
- galeriju u dva stupca;
- opise slika;
- izvor slika;
- tablicu i njezina zaglavlja;
- raspored kontaktne stranice;
- promotivni poster;
- demonstracijsku napomenu;
- karticu obrasca;
- oznake i polja za unos;
- padajući izbornik;
- radio gumbe i checkbox;
- textarea;
- završnu demonstracijsku stranicu.

Polja obrasca trebaju imati tamnu pozadinu, svijetli tekst, vidljive obrube i dovoljne unutarnje razmake.

Koristi zlatnu boju za radio gumbe, checkbox i naglaske.

Na širinama manjim od približno 760 px kontaktna stranica treba prijeći u jedan stupac.

Na širinama manjim od približno 560 px galerija treba prijeći u jedan stupac.

Pazi da nova CSS pravila ne naruše izgled početne stranice.

Nemoj nepotrebno duplicirati postojeća CSS pravila ili koristiti `!important`.

## 7. Završne provjere

Nakon izrade svih datoteka provjeri cjelokupan projekt prema sljedećim kriterijima:

- [ ] Sve stranice imaju jedan `h1`, UTF-8, `lang="hr"` i viewport.
- [ ] Navigacija i unutarnje poveznice vode na ispravna mjesta.
- [ ] Banner prikazuje cijelu sliku, uključujući likove i logotip.
- [ ] U galeriji su četiri službene snimke s opisima i većim prikazom.
- [ ] Tablica ima `caption`, zaglavlja i dva retka o igrama.
- [ ] Sve stranice čitljive su na 390, 768 i 1440 px.
- [ ] Tipkovnicom se može doći do svih poveznica, gumba i polja.
- [ ] Prazan obrazac zaustavljen je provjerom preglednika.
- [ ] Neispravan e-mail zaustavljen je provjerom preglednika.
- [ ] Prekratak unos ideje zaustavljen je provjerom preglednika.
- [ ] Radio gumbi omogućuju izbor samo jedne opcije.
- [ ] Valjan unos otvara demonstracijsku završnu stranicu.
- [ ] Ime, e-mail i tekst poruke ne pojavljuju se u URL-u.
- [ ] Nema tvrdnje o stvarnom slanju ili spremanju poruke.
- [ ] Početna stranica radi i nakon zadnje dopune CSS-a.
- [ ] Sve stranice koriste zajedničku CSS datoteku.
- [ ] Autorstvo, izvori slika i napomena o uporabi AI-ja nalaze se na svim stranicama.
- [ ] Konačna struktura projekta odgovara zadanoj strukturi direktorija.

Ako je moguće, stvarno pokreni projekt u pregledniku i izvrši funkcionalne i vizualne provjere.

Za testiranje kontaktnog obrasca koristi isključivo izmišljene podatke.

## 8. Očekivani rezultat

Datoteke izradi i spremi sljedećim redoslijedom:

1. `galerija.html`
2. `kontakt.html`
3. `hvala.html`
4. `style.css` – cjelovita ažurirana verzija.

Vrati jednu cjelovitu datoteku po odgovoru. Nakon svake datoteke pričekaj zahtjev za nastavak.

Nemoj vraćati nepotpune isječke kôda ili izostavljati prethodno izrađene CSS stilove.

Nakon posljednje datoteke provedi završnu provjeru cijelog projekta.

Za svaki kriterij navedi jedan od statusa:

- Zadovoljen
- Nije zadovoljen
- Potrebna ručna provjera

Ukratko obrazloži primijenjene HTML elemente, funkcionalnost obrasca, dopune CSS-a i eventualna odstupanja od ciljnog prikaza.

Nemoj označiti kriterij zadovoljenim ako potrebna provjera nije stvarno provedena.
````

</details>

