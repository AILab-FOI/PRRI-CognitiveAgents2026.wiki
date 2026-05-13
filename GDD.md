*Sveučilište u Zagrebu*
*Fakultet organizacije i informatike*
*Varaždin*

# THE LAST COMMAND 
PROJEKT IZ KOLEGIJA PLATFORME ZA RAZVOJ RAČUNALNIH IGARA

Članovi tima: Jana Boto, Gabriela Dedić, Krešimir Gudelj, Karlo Senčar, Pavo Špiranec i Dominik Tomašković

Varaždin 2026.

---

## 1.  Sažetak
### 1.1. Koncept igre

Ova igra je narativna sci-fi visual novel avantura koja igraču pruža iskustvo istraživanja, donošenja odluka i postupnog otkrivanja skrivene istine. Igrač preuzima ulogu čovjeka koji se budi kao eksperimentalni subjekt na izvanzemaljskom brodu, bez sjećanja na prethodne događaje i okolnosti koje su dovele do njegove situacije.

Kroz kretanje po različitim dijelovima broda, igrač istražuje prostorije, promatra druge uzorke i komunicira s izvanzemaljcima koji ga proučavaju. Paralelno s time, u njegovoj glavi prisutan je glas naratora koji ga usmjerava i daje upute, ali čija se pouzdanost postupno dovodi u pitanje.

Igra se temelji na sustavu izbora gdje svaka odluka, bilo da se radi o poslušnosti, znatiželji, skepticizmu ili agresiji, utječe na razvoj priče i vodi prema različitim završecima. Kroz ove odluke igrač oblikuje vlastiti pristup situaciji i odnos prema svijetu u kojem se nalazi.

### 1.2. Jedinstvenost

Ova igra se ističe kroz kombinaciju elemenata koji stvaraju jedinstveno iskustvo:

* Nepouzdani narator koji djeluje kao vodič, ali istovremeno manipulira igračevim odlukama i percepcijom stvarnosti
* Filozofski fokus na pitanje prirode života, evolucije i ponašanja – suprotstavljanje ljudske sklonosti nasilju i preživljavanju s pasivnim i analitičkim pristupom izvanzemaljaca
* Sustav varijabli ponašanja (poslušnost, znatiželja, agresija, skepticizam) koji kontinuirano prati igračeve odluke i utječe na tijek igre i završetak
* Neprijeteći izvanzemaljci koji ne razumiju koncepte poput nasilja, skrivanja informacija ili manipulacije, čime stvaraju suptilan osjećaj nelagode
* Grananje priče i višestruki završeci, uključujući i skriveni završetak koji zahtijeva istraživanje i odstupanje od očekivanog ponašanja

Igra ne nudi jasne odgovore, već potiče igrača na razmišljanje i interpretaciju vlastitih odluka i posljedica.

### 1.3. Ciljana publika 

Igra je namijenjena prvenstveno igračima koji vole pričom vođene igre i donošenje odluka koje utječu na razvoj radnje. Posebno će se svidjeti ljubiteljima visual novela i sci-fi tematike, ali i svima koji vole istraživati i postupno otkrivati što se zapravo događa u igri.

Ciljana publika su mlađi i studentski igrači, ali i šira publika koja traži kraće, atmosferično iskustvo bez potrebe za kompleksnim gameplay mehanikama. Igra ne zahtijeva brzo reagiranje ni napredne vještine, već se fokusira na priču, odluke i doživljaj, pa je pristupačna i onima koji inače ne igraju često igre.

Zbog svojih filozofskih elemenata i tematike, igra je posebno namijenjena igračima koji vole razmišljati o priči i aktivno sudjelovati u njenom razumijevanju. Radnja nije potpuno direktno objašnjena, već zahtijeva pažnju, povezivanje informacija i interpretaciju događaja.

Igra će najviše odgovarati igračima koji uživaju u dubljim pričama, moralnim dilemama i analiziranju svojih odluka, a manje onima koji traže brzu akciju ili jednostavnu, jasno definiranu radnju.

## 2.  Igranje
### 2.1. Osnovne mehanike igre 

Threshold je vizualna novela s elementima polu-slobodnog istraživanja. Igrač se kreće kroz brod klikom na interaktivne zone unutar ilustriranih scena, tj. vrata svojevsrnih. Likovi i objekti su klikabilni elementi koji pokreću tranzicije između prostorija ili dijaloge. Dijalog je osnovna mehanika kroz koju igrač dobiva sve informacije, donosi odluke i nesvjesno oblikuje svoju sudbinu. Ne postoje klasični indikatori napretka, jedini vodič je naratorov glas. Igra prati četiri varijable ponašanja u pozadini: znatiželju, skepticizam, popustljivost i agresivnost. Svaki dijalog koji igrač odabere tiho inkrementira jednu ili više tih varijabli, što na kraju određuje kako naratorov završni monolog izgleda. Igrač nikada ne vidi te vrijednosti, cijela mehanika ostaje nevidljiva.

Igra koristi kognitivne agente implementirane kroz Python server koji generira ambijentalni i eksplorativni dijalog u realnom vremenu, dok su ključni narativni momenti preddefinirani tekst koji agent ne može promijeniti.


### 2.2. Progresija igre

Igra je podijeljena u tri glavne faze koje zajedno čine cjelokupno iskustvo i postupno uvode igrača u svijet, mehanike i glavne teme priče.

Prva faza je linearni uvod koji započinje u komori za buđenje. Igrač se budi bez sjećanja i kroz prve interakcije upoznaje osnovne mehanike igre, poput donošenja odluka i interakcije s okolinom. Nakon izlaska iz komore, kreće se kroz hodnik i dolazi do prostora ispred kontrolne sobe. Ova faza služi kao uvod u atmosferu igre, uspostavlja odnos između igrača, naratora i izvanzemaljaca te postavlja ton i glavna pitanja koja će se dalje razvijati.

Druga faza je polu-slobodno istraživanje u kojem igrač može posjetiti tri ključne prostorije: arhivu (Archive), laboratorij (Specimen Bay) i inženjersku sobu (Engineering Bay). U svakoj od njih dobiva dio pristupnog frekvencijskog koda od Kartografa, Analitičara i Inženjera. Redoslijed posjeta je slobodan, ali sve tri prostorije moraju biti posjećene kako bi se omogućio daljnji napredak. Tijekom ove faze igrač donosi odluke koje utječu na razvoj varijabli i kasniji završetak igre.

Treća faza je linearna završnica koja započinje povratkom u prostor ispred kontrolne sobe i otključavanjem vrata pomoću prikupljenog koda. Završetak igre ovisi o dominantnoj varijabli igrača, ali i o tome je li otkriven tajni put kroz inženjerski dio broda koji vodi do jezgre.

Postoji pet mogućih završetaka: četiri u kontrolnoj sobi (Promatrač, Sumnjičavac, Instrument i Borac) te jedan tajni završetak u jezgri broda, koji se dodatno može granati ovisno o igračevim prethodnim odlukama.

### 2.3. Izazovi i nagrade

Klasičnih izazova u smislu prepreka ili neuspjeha nema. Izazov je interpretacijske prirode, dakle igrač mora razumjeti što se zapravo događa bez da mu igra to eksplicitno kaže. Nagrada nije pobjeda nego razumijevanje. Igrač koji pažljivo čita dijalog, vraća se u prostorije koje je već posjetio i pita pitanja koja ne napreduju priču direktno, taj igrač dobiva bogatiji završetak i pristup tajnom putu. Igra nagrađuje znatiželju i skepticizam pasivno, bez ikakvog vizualnog feedbacka. Tri mini-igre ekspresije karaktera u prostoru aliena (test uzoraka, arhivski test, test uzorka) ne ocjenjuju igrača nego ga otkrivaju, zapravo nema točnih odgovora.

### 2.4. Sučelje i korisničko iskustvo

Sučelje je namjerno minimalno kako bi fokus ostao na priči i atmosferi, bez distrakcija. Nema klasičnog HUD-a, vidljivih statistika niti mape, a igrač se oslanja isključivo na vizualne elemente unutar same scene. Navigacija se odvija klikom na interaktivne zone unutar ilustriranih prostorija, čime se potiče osjećaj istraživanja i prirodnog kretanja kroz prostor.

Dijalog je prikazan u formatu visual novele, s portretima likova i tekstom ispod, što omogućuje jasno praćenje komunikacije i emocionalnog tona razgovora. U donjem kutu ekrana nalazi se mali dnevnik naratorovog dijaloga koji igrač može otvoriti kako bi ponovno pregledao prethodne informacije. To je jedini UI element koji nije dio samog svijeta igre, ali je uveden radi lakšeg praćenja priče.

Igra se pokreće kao web aplikacija koristeći Twine engine sa SugarCube 2 formatom, a hostana je na Python/Flask serveru na Debian/Ubuntu operativnom sustavu. Interakcija se odvija putem miša, odnosno odabirom ponuđenih opcija i klikom na elemente unutar scene. Kao potencijalno proširenje planira se uvođenje glasovne interakcije kroz kognitivne agente, čime bi se dodatno povećala uronjenost igrača u iskustvo.

## 3.  PRIČA I OKRUŽENJE
### 3.1. Narativ

Igra prati priču čovjeka koji se budi na izvanzemaljskom brodu bez ikakvih sjećanja. Odmah na početku jasno je da nije tamo svojom voljom, nego kao neka vrsta eksperimentalnog subjekta kojeg izvanzemaljci promatraju.

Tijekom igre igrač istražuje različite dijelove broda i pokušava shvatiti gdje se nalazi i što se zapravo događa. U tome mu pomaže glas u njegovoj glavi, narator, koji mu daje upute i objašnjava situaciju. Međutim, kako igra napreduje, postaje sve jasnije da narator možda nije potpuno pouzdan i da ima vlastite ciljeve.

Kroz razgovore s izvanzemaljcima i istraživanje prostorija, igrač postupno saznaje kako oni vide ljude i Zemlju. Zemlju opisuju kao “death world”, odnosno planet na kojem se život razvijao kroz stalnu borbu za opstanak, što im je neobično i teško razumljivo.

Priča se razvija kroz odluke koje igrač donosi. Može slušati naratora, ignorirati ga ili pokušati sam istražiti situaciju. Te odluke utječu na to kako će se igra odvijati i do kojeg će kraja igrač doći. Na kraju igre otkriva se prava uloga naratora, što daje novi smisao svemu što se događalo tijekom igre.

### 3.2. Opis svijeta igre

Radnja igre odvija se na velikom izvanzemaljskom brodu koji kruži oko Zemlje u budućnosti. Brod je tehnološki vrlo napredan, ali ne izgleda kao ljudska tehnologija.

Unutar broda postoje različite prostorije, poput laboratorija, inženjerskih dijelova i arhive, a svaka ima svoju funkciju i daje igraču novi uvid u to kako izvanzemaljci funkcioniraju.

Izvanzemaljci nisu agresivni niti pokušavaju napasti igrača. Oni ljude gledaju kao nešto što treba proučiti, slično kao što ljudi proučavaju životinje ili prirodu. Ne razumiju dobro koncepte poput nasilja, laganja ili skrivanja informacija, što ih čini dosta drugačijima od ljudi.

Zemlja se u igri prikazuje kao “death world”, što znači da su se sva živa bića razvijala kroz borbu i preživljavanje. To je jedna od glavnih ideja igre i razlog zašto su ljudi izvanzemaljcima toliko zanimljivi, ali i pomalo zastrašujući.

### 3.3. Likovi 

**Igrač**

Glavni protagonist igre je čovjek koji se budi na izvanzemaljskom brodu bez jasnih sjećanja na svoju prošlost i okolnosti koje su dovele do njegovog dolaska. Tijekom igre igrač nikada ne saznaje njegovo ime, čime se dodatno naglašava osjećaj izgubljenosti i lika.

Igračev lik služi kao perspektiva kroz koju igrač istražuje brod, izvanzemaljce i vlastiti identitet. Njegova osobnost nije unaprijed definirana, već se oblikuje kroz odluke koje igrač donosi tijekom dijaloga i interakcije s okolinom.

Kroz sustav varijabli ponašanja (znatiželja, skepticizam, popustljivost i agresivnost), igrač postupno definira kako protagonist reagira na nepoznato okruženje, druge likove i informacije koje otkriva tijekom igre.

**Narator**

Narator je glas prisutan u protagonistovoj glavi od samog početka igre. U početku djeluje kao vodič koji igraču objašnjava osnovnu situaciju, daje upute i pokušava umiriti igrača tijekom susreta s izvanzemaljcima.

Kako priča napreduje, postaje jasno da narator nije potpuno pouzdan te da skriva informacije i manipulira igračevom percepcijom događaja. Iako se predstavlja kao saveznik, njegovi stvarni motivi ostaju nejasni sve do završnice igre.

Kasnije se otkriva da je narator zapravo čovjek koji se već dugo nalazi na brodu i koristi igrača kako bi ponovno preuzeo kontrolu nad izvanzemaljskim brodom.

Narator predstavlja suprotnost izvanzemaljcima. Za razliku od njih, razumije ljudsku psihologiju, emocije, manipulaciju i kontradikcije ljudskog ponašanja. Njegov dijalog često kombinira humor, filozofska promišljanja i prikrivenu emocionalnu nestabilnost.

**Kartograf (The Cartographer)**

Kartograf je jedan od glavnih izvanzemaljskih istraživača na brodu i zadužen je za proučavanje Zemlje, društvenih obrazaca i razvoja ljudske civilizacije.

Nalazi se u arhivu broda, prostoru ispunjenom projekcijama Zemlje, povijesnim događajima i podacima o ljudskom ponašanju. Tijekom razgovora s igračem analizira koncepte poput rata, suradnje, žrtvovanja i društvenih odnosa.

Kartograf promatra čovječanstvo kao izrazito nestabilan, ali fascinantan oblik života koji se ne ponaša prema obrascima poznatim ostatku svemira. Posebno ga zbunjuje ljudska sposobnost istovremene suradnje i sukoba.

Njegov govor je smiren, analitičan i filozofski, a dijalozi s njim često istražuju teme evolucije, sukoba i značenja ljudskog ponašanja.

**Analitičar (The Analyst)**

Analitičar je izvanzemaljac odgovoran za biološka i psihološka istraživanja ljudi. Nalazi se u laboratorijskom dijelu broda (Specimen Bay), gdje proučava ljudsku biologiju, ponašanje i način razmišljanja.

On je lik koji je izravno povezan s biochip implantatom ugrađenim u protagonistov mozak te s modifikacijama njegovih stresnih reakcija i pamćenja.

Analitičar ljude promatra kao nestabilne i teško klasificirane organizme koji istovremeno pokazuju kontradiktorna ponašanja. Posebno ga fascinira ljudska sposobnost djelovanja unatoč nesigurnosti i neriješenim pitanjima.

Njegov način komunikacije izrazito je hladan, precizan i znanstven, bez razumijevanja ljudskih moralnih vrijednosti ili emocionalnih reakcija.

**Inženjer (The Engineer)**

Inženjer je izvanzemaljac zadužen za proučavanje ljudske tehnologije i predmeta donesenih sa Zemlje. Nalazi se u inženjerskom dijelu broda gdje analizira funkciju i svrhu različitih ljudskih objekata.

Za razliku od ostalih izvanzemaljaca, Inženjer se fokusira na praktične i funkcionalne aspekte ljudske civilizacije, ali pritom često ne razumije emocionalnu ili simboličku vrijednost predmeta koje proučava.

Kroz interakcije s igračem proučava objekte poput kamere i oružja, pokušavajući razumjeti zašto ljudi stvaraju tehnologiju koja nije isključivo utilitarna.

Njegov dijalog istražuje teme memorije, značenja iskustava i odnosa između tehnologije i ljudskih emocija. Kroz razgovore s njim igrač dobiva posljednji dio pristupnog signala potrebnog za ulazak u kontrolnu sobu.

**Iznimka (Exception)**

Exception je izvanzemaljac koji se razlikuje od ostalih pripadnika svoje vrste. Za razliku od drugih aliena koji ljude promatraju isključivo kao istraživačke subjekte, Exception pokazuje interes za ljudske emocije, identitet i način razmišljanja.

Tijekom igre razgovara s protagonistom o sjećanjima, izborima i ljudskoj prirodi te postupno otkriva informacije koje dovode u pitanje naratorovu verziju događaja. Njegov dijalog ima mirniji i osobniji ton od ostalih izvanzemaljaca te igra važnu ulogu u otkrivanju istine o brodu i protagonistu.


## 4.  VIZUALI
### 4.1 Vizualni stil
Vizualni identitet igre temelji se na atmosferičnoj sci-fi estetici koja kombinira minimalistički futurizam s organskim, gotovo neprirodnim elementima. Glavni cilj vizualnog stila je stvoriti osjećaj izolacije, stranosti i promatranja tijekom istraživanja izvanzemaljskog broda.

Dominantne boje su tamni tonovi crne, sive i metalik plave, uz kontrastne narančaste i zlatne svjetlosne detalje koji predstavljaju izvanzemaljsku tehnologiju i energetske sustave broda. Rasvjeta je prigušena i fokusirana, čime se dodatno naglašavaju ogromni prazni prostori i osjećaj hladnoće okruženja.

Arhitektura broda koristi kombinaciju biomehaničkih i geometrijskih oblika. Zidovi, podovi i stropovi djeluju kao da su istovremeno tehnološki konstruirani i organski uzgojeni, što stvara dojam da brod nije u potpunosti “stroj” u ljudskom smislu riječi. Površine su reflektirajuće, ispunjene sitnim svjetlosnim uzorcima, kružnim strukturama i apstraktnim simbolima koji podsjećaju na nepoznat sustav komunikacije.
Vizualni stil igre naglašavaju atmosferu i misterij umjesto akcije. Fokus nije na spektaklu nego na osjećaju stranosti i nepoznatog.

### 4.2 Dizajn likova
Dizajn likova temelji se na kontrastu između ljudi i izvanzemaljskih bića kako bi se dodatno naglasio osjećaj stranosti i nelagode tijekom igre.
Igračev lik prikazan je realistično i proporcionalno ljudskoj anatomiji, dok su izvanzemaljci prikazani kao visoka humanoidna bića izduženih proporcija. 

Njihov izgled kombinira organske i tehnološke elemente, zbog čega nije odmah jasno radi li se o živim bićima, strojevima ili kombinaciji oboje.
Površine njihovih tijela tamne su i reflektirajuće, s prisutnim narančastim i zlatnim svjetlosnim detaljima koji podsjećaju na energetske impulse ili dijelove njihove tehnologije. Vizualni dizajn izvanzemaljaca namjerno djeluje neljudski i neobično, ali bez agresivnih ili monstruoznih obilježja.

Lica i pokreti izvanzemaljaca namjerno su teško čitljivi ljudskom promatraču. Njihove emocije i reakcije ne prate ljudske obrasce izražavanja, zbog čega razgovori često stvaraju osjećaj distance i nesigurnosti.

### 4.3 Dizajni okružja
Radnja igre odvija se unutar velikog izvanzemaljskog broda koji orbitira oko Zemlje. Okruženje je dizajnirano kako bi ostavljalo dojam tehnološki vrlo naprednog, ali neljudskog prostora.Prostor broda više podsjeća na istraživački kompleks i arhiv nego na klasičan vojni ili industrijski svemirski brod.

Prostorije i hodnici koriste tamne metalne površine, reflektirajuće materijale i geometrijske uzorke osvijetljene sitnim narančastim i zlatnim svjetlosnim elementima. Arhitektura broda temelji se na kombinaciji organskih oblika i futurističke tehnologije, zbog čega prostor djeluje istovremeno umjetno i živo.

Ključna okruženja u igri uključuju komoru za buđenje, centralni hodnik, prostor ispred kontrolne sobe, arhivu (Archive Chamber), laboratorijski dio broda (Specimen Bay), odbačenu komoru za subjekte (Discarded Room), inženjerski sektor (Engineering Bay), kontrolnu sobu i skrivenu jezgru broda. Svaka prostorija ima vlastitu funkciju i vizualni identitet, ali sve dijele isti minimalistički i atmosferični sci-fi stil te osjećaj izolacije i stranosti.
Kroz prozore i pojedine dijelove broda povremeno je vidljiva Zemlja, čime se dodatno naglašava osjećaj udaljenosti i zatočenosti na brodu.
## 5.  ZVUK I GLAZBA
### 5.1. Zvučni efekti

### 5.2. Glazba
Glazba u igri temelji se na ambijentalnim i atmosferičnim sci-fi kompozicijama koje prate emocionalni ton priče i istraživanja.
Korišteni su spori tonovi, duboki ambijentalni zvukovi i minimalističke melodije koje pojačavaju osjećaj izolacije i nepoznatog prostora.
Glazba se mijenja ovisno o situaciji i dijelu broda u kojem se igrač nalazi, pri čemu mirniji dijelovi koriste tiše i suptilnije kompozicije, dok važni narativni trenuci imaju intenzivniju atmosferu.

## 6.  TEHNIČKI OPIS
### 6.1. Stroj igre

Igra se razvija koristeći Twine engine koji omogućuje izradu narativno vođenih iskustava temeljenih na grananju dijaloga, varijablama i interaktivnim scenama.

Frontend igre izvodi se unutar web preglednika koristeći HTML, CSS i JavaScript, dok je backend implementiran pomoću Python Flask servera. Flask služi za komunikaciju između igre i dodatnih sustava poput kognitivnih agenata koji generiraju određene dijelove dijaloga i ambijentalnih reakcija u stvarnom vremenu.

Sustav igre temelji se na kombinaciji unaprijed definiranog narativa i dinamičkih reakcija:

Glavni narativni događaji, ključni dijalozi i završeci unaprijed su napisani i kontrolirani kroz Twine strukturu.

Kognitivni agenti koriste se za generiranje dodatnih komentara, ambijentalnih dijaloga i reakcija koje povećavaju osjećaj živog svijeta.

Sustav skrivenih varijabli prati igračev stil ponašanja kroz četiri glavne kategorije: znatiželja, skepticizam, popustljivost i agresivnost.

Biochip signal sustav služi kao narativni i gameplay element kojim igrač prikuplja pristupne kodove potrebne za ulazak u kontrolnu sobu.

### 6.2. Platforme

Igra je primarno razvijena za PC platformu i izvodi se kroz web preglednik.

Podržane platforme uključuju:
Windows 10 i noviji, Linux distribucije (Ubuntu/Debian) i macOS.

Planirano hostanje igre izvodi se putem Flask servera na Linux sustavu, čime se omogućuje online pristup bez potrebe za lokalnom instalacijom.

### 6.3. Sustavski zahtjevi

**Minimalni zahtjevi:**

Operativni sustav: Windows 10 / Ubuntu 22.04 / macOS Monterey

Procesor: Dual-core 2.0 GHz

RAM: 4 GB

Grafika: Integrirana grafička kartica s podrškom za WebGL

Pohrana: 500 MB slobodnog prostora

Internet veza za online funkcionalnosti i komunikaciju s Python serverom

Moderni web preglednik (Chrome, Firefox, Edge)

**Preporučeni zahtjevi:**

Operativni sustav: Windows 11 / Ubuntu 24.04 / noviji macOS

Procesor: Quad-core 3.0 GHz

RAM: 8 GB

Grafika: Dedicated GPU ili novija integrirana grafika

Stabilna internetska veza

SSD pohrana

Igra nema visoke hardverske zahtjeve jer se fokusira na narativ, dijalog i atmosferu umjesto na kompleksnu grafiku.

## 7.  PLAN RAZVOJA
### 7.1. Ključne točke
Razvoj igre podijeljen je u nekoliko glavnih faza:

**1. Predprodukcija**

- Razrada glavnog koncepta i filozofije igre

- Pisanje GDD dokumentacije

- Definiranje glavnih likova, prostorija i završetaka

- Izrada konceptualnog vizualnog identiteta

- Pisanje glavnog dijaloga i narativnih grana

**2. Prototip**

- Implementacija osnovne Twine strukture

- Izrada sustava dijaloga i varijabli ponašanja

- Implementacija navigacije između prostorija

- Testiranje grananja priče i završetaka

- Integracija osnovnog UI sustava

**3. Produkcija**

- Izrada finalnih ilustracija prostorija i likova

- Dodavanje glazbe i ambijentalnih zvukova

- Implementacija Python Flask servera

- Integracija kognitivnih agenata

- Dodavanje animiranih prijelaza i efekata biochip distorzije

- Implementacija signal sustava i puzzle elemenata

**4. Testiranje i balansiranje**

- Testiranje svih mogućih narativnih grana

- Ispravljanje logičkih grešaka u dijalozima

- Balansiranje ritma istraživanja i količine informacija

- Testiranje stabilnosti servera i web aplikacije

- Prikupljanje feedbacka od testnih igrača

**5. Završna faza**

- Finalni polish vizuala i zvuka

- Optimizacija performansi

- Priprema promotivnih materijala

- Online objava igre

### 7.2. Pregled proračuna
Budući da je riječ o studentskom projektu manjeg opsega, većina razvoja temelji se na vlastitom radu članova tima.
Većina korištenih tehnologija temelji se na open-source alatima poput Twinea, Python Flaska i web tehnologija, čime se značajno smanjuju troškovi razvoja.

Glavne kategorije troškova uključuju: 

Server i hosting domena: 100-200€.

### 7.3. Analiza rizika

**Tehnički rizici**

- Problemi s integracijom kognitivnih agenata i Flask servera

- Moguće performansne poteškoće kod dinamičkog generiranja dijaloga

- Kompatibilnost između različitih preglednika i uređaja

**Dizajnerski rizici**

- Prevelika količina dijaloga može usporiti tempo igre

- Postoji rizik da igrači ne razumiju određene dijelove priče ili simbolike



**Produkcijski rizici**

- Ograničeno vrijeme razvoja

- Studentske obaveze članova tima

- Potreba za usklađivanjem narativa, vizuala i gameplay sustava

**Rješenja rizika**

- Rana izrada funkcionalnog prototipa

- Kontinuirano testiranje dijaloga

- Jasna podjela zadataka među članovima tima

## 8.  MARKETING I MONETIZACIJA
### 8.1. Marketinška strategija

Marketinška strategija fokusira se na online promociju unutar indie i visual novel zajednice.

**Glavni promotivni kanali:**

- YouTube teaser i trailer

- TikTok i Instagram kratki atmosferski videozapisi

- Reddit zajednice vezane uz visual novele i sci-fi igre

- itch.io stranica projekta

- Discord server za razvojne novosti i feedback

**Naglasak promocije bit će na:**

- Atmosferi i misterioznom tonu igre

- Filozofskim dijalozima i nepouzdanom naratoru

- Vizualnom identitetu izvanzemaljskog broda

- Grananju priče i višestrukim završecima

Planira se objava kratkog demo iskustva koje uključuje uvodni dio igre i jednu istraživačku prostoriju kako bi igrači mogli isprobati osnovne mehanike i atmosferu.

### 8.2. Strategija monetizacije

Projekt je zamišljen prvenstveno kao studentski i portfolio projekt te monetizacija nije glavni cilj razvoja.

**Planirana distribucija:**

- Besplatna objava na itch.io platformi

- Mogućnost dobrovoljnih donacija putem “pay what you want” modela

U slučaju daljnjeg razvoja projekta moguće je: dodavanje proširenih narativnih sadržaja, implementacija dodatnih završetaka i prostorija te komercijalna Steam verzija s proširenim sadržajem.

## 9.  DODACI
### 9.1. Reference
Inspiracija je preuzeta iz kombinacije filozofskog sci-fi pripovijedanja, psihološke atmosfere i narativno vođenog gameplaya.
### 9.2. Izvori i licence

### 9.3. Rječnik

| Pojam | Značenje |
|---|---|
| Deathworld | Planet čiji se život razvijao kroz ekstremno nasilne i kompetitivne uvjete |
| Biochip | Implantat ugrađen u protagonistov mozak koji prevodi jezik i povezuje ga sa sustavima broda |
| Signal | Frekvencijski kod dobiven kroz interakcije s izvanzemaljcima |
| Signal carriers | Glavni izvanzemaljski istraživači čiji dijalozi omogućuju pristup kontrolnoj sobi |
| The Exception | Izvanzemaljac koji odstupa od ponašanja ostatka svoje vrste |
| Greater Design | Filozofski koncept koji predstavlja potragu za univerzalnim smislom i uzorkom postojanja |
| Federation | Globalna ljudska politička struktura nastala nakon dolaska izvanzemaljaca |
| Specimen Bay | Laboratorijski dio broda za biološko i psihološko proučavanje ljudi |
| Archive | Arhivski dio broda posvećen proučavanju povijesti i društva Zemlje |
| Engineering Bay | Dio broda u kojem se proučava ljudska tehnologija i predmeti |
| Fusion Core | Skriveni dio broda kojem narator nema pristup i koji je povezan s tajnim završetkom |
| Compliance / Aggression / Skepticism / Curiosity | Glavne skrivene gameplay varijable koje određuju razvoj završetka |
| Narrator | Glas u protagonistovoj glavi koji ga vodi kroz brod, ali skriva vlastite motive |


