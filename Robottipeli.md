Taustatarina

Maailma kaipaa pelastusta! Valtion leipiin pakotettu tiedemies on kehittänyt maailmanvalloitusrobotteja valtionsa käyttöön. Pitkäaikaisista neuvotteluista huolimatta valtiota ei ole saatu luopumaan kehitystoimistaan. Tästä huolestuneena kaksi valtiota on salassa vakoillut robottien kehitystä ja he ovat päässeet käsiksi tietoon, miten robottien ohjausjärjestelmä otetaan hallintaan.

Robottien heikkous löytyy niiden keskellä olevista plasmasydämistä. Sydämen kautta robotin järjestelmään saa ujutettua sisään viruksen, joka ottaa robotin ohjausjärjestelmän hallintaansa. Robotteja on kuitenkin ehditty kehittää jo viisi ja ne on tarkoitettu toimimaan ryhmässä. Tästä syystä niillä on yhteinen demokraattisesti toimiva "mieli". Mikäli alle puolet roboteista saavat viruksen, ei viruksen teho riitä robottien mielen hallinnan saamiseen.

Tehtävää varten on kehitetty pieni lähetin, joka pääsee luikahtamaan huomaamattomasti tehdashalliin, jossa robotteja säilytetään. Valtioiden tiedustelupalvelut päättelivät kuitenkin ettei halliin voi lähettää enempää kuin yhden lähettimen, jotta kiinnijäämisen riski ei kasvaisi liian suureksi. Paikalle lähetettävän lähettimen on saatava yhteys samanaikaisesti ainakin kolmeen robottiin. Tehtävää vaikeuttaa se, että lähettimestä lähtevän signaalin on mentävä suoraan robotin sydämeen, sillä lähettimen lähettämä signaali on ei ole tarpeeksi vahva läpäisemään robotin kuorta muusta kuin kohtisuorasta suunnasta.

Vakoilleet valtiot ovat tehneet herrasmiessopimuksen, että hoitavat ongelman yhdessä. Ratkaisun löytyessä molemmat valtiot alkavat kuitenkin nähdä silmissään kriisin ratkaisusta saatavan maineen ja mammonan. Näin ollen herrasmiessopimus vedetään vessasta alas ja molemmat valtiot alkavat suunnitella salaista operaatiota. Sattuma kuitenkin puuttuu peliin ja molemmat valtiot suunittelevat opreaationsa samalle kellonlyömälle. Valtioiden edustajat jättävät lähettimensä tehdashalliin ja juoksevat huoneisiin, joista hallin liukuhihnoista koostuvaa lattiaa voi kontrolloida.

Pelin säännöt

Pelaajat pelaavat vuorotellen sijoittaen paloja laudalle ja koettaen näin päästä sijaintiin, josta voi lähettää virusta mahdollisimman moneen robottiin samanaikaisesti. Pelaajan sijoitettua palan laudalle, vaihtuu vuoro toiselle pelaajalle.

Pala sijoitetaan pelilaudalle työntämällä. Pelaaja työntää palan pelialueen reunaan, jolloin kaikki samalla suoralla olevat palat liikkuvat yhden paikan eteenpäin. Suoran toisessa reunassa ollut pala putoaa pelilaudalta ja siitä tulee seuraava laudalle pelattava pala. Palan voi työntää mihin tahansa vaaka- tai pystyriviin. Palojen sijoittaminen laudalle tapahtuu samalla logiikalla kuin Muuttuva labyrintti lautapelissä.

Pelaaja voi kääntää pelattavaa palaa 90 astetta ennen sen sijoittamista laudalle. Palan kääntäminen ei lopeta pelaajan vuoroa. Pala sijoitetaan laudalle samassa asennossa kuin se on tulostettu käyttäjälle ennen palan pelaamista.

Pelaaja lähettää robottiin virusta, jos hänellä on suora yhteys robottiin pitkin vaaka- tai pystyakselia. Yhteyttä kuitenkin rajoittaa hallissa oleva romu. Mikäli pelaajan ja robotin välissä on romua, joka on poikittain robotin ja pelaajan välissä, ei yhteyttä ole. Pitkittäissuuntaiset romut eivät kuitenkaan rajoita yhteyttä. Mikäli molemmilla pelaajilla on yhteys robottiin, ei robotti vastaanota kummankaan pelaajan lähettimen lähettämää virusta.

Peli päättyy, kun pelaaja on saanut robotit hallintaansa saamalla lähetettyä kolmeen robottiin viruksen samanaikaisesti ja näin otettua ohjausjärjestelmän hallintaansa.

Pelilauta

Pelissä käytettävä lauta on kooltaan 4x4 palaa ja jokainen pala on kooltaan 3x3 merkkiä. Alla on esitetty pelilaudan tuloste asian havainnollistamiseksi.

    1   2   3   4
  -----------------
  |...|...|...|...|
1 |...|...|.o.|.o.| 5
  |...|...|...|...|
  -----------------
  |...|...|*.*|...|
2 |.1.|.2.|*.*|...| 6
  |...|...|*.*|...|
  -----------------
  |...|***|...|...|
3 |...|...|.o.|.o.| 7
  |...|***|...|...|
  -----------------
  |...|.*.|...|...|
4 |...|***|...|.o.| 8
  |...|.*.|...|...|
  -----------------
    5   6   7   8
Palat

Pelissä olevat palat ovat kooltaan 3x3 merkkiä. Palojen kuvissa piste esittää tyhjää tilaa ja *-merkki romua. Pelissä on neljä erityyppistä palaa: tyhjä, pelaaja, romu ja robotti.

Tyhjä
Tyhjä pala ei sisällä mitään erikoisominaisuuksia. Se koostuu kokonaan "." merkeistä.

...
...
...
Pelaaja
Pelaajapalat kuvaavat pelaajien lähettimiä. Lähettimet lähettävät virusta kaikkiin pääilmansuuntiin samanaikaisesti. Lähettimet ovat sijoittuneet laudalla siihen, missä pelaajan pelaajanumeroa vastaava pala on. Pelaajien paloissa keskellä on pelaajan numero, muuten palat ovat tyhjiä. Alla on esitetty sekä pelaajan 1 että pelaajan 2 pala.

...   ...
.1.   .2.
...   ...
Romu
Romupalat rajoittavat yhteyttä pelaajan lähettimen ja robottien välillä. Pelissä on kaksi erilaista romua: suora ja risti. Ristinmuotoinen estää yhteyden sekä vaaka- että pystysuunnassa, mutta suora vain kohtisuoraan sitä vastaiseen suunnan. Esimerkiksi ensimmäinen alla olevista romuista eli vaakasuuntainen romu estäisi yhteyden pystysuunnassa mutta ei vaakasuunnassa.

***   *.*   .*.
...   *.*   ***
***   *.*   .*.
Robotti
Robottipalat ovat "pistepaloja", niihin suoran yhteyden saamalla pelaaja saa lähetettyä robottiin omaa virustansa. Robotti ei vastaanota virusta jos kumpikaan pelaajista tai molemmat pelaajat lähettävät siihen virusta. Pelaajan onnistuessa lähettää robottiin virusta, robotin merkki muuttuu pelaajan robottimerkiksi. Alla on esitetty kaikki kolme erilaista robottia. Ensimmäinen on robotti ilman virusta. Toinen on robotti, johon pelaaja 1 lähettää virusta, jossa robottimerkkinä on "Q". Kolmas on robotti, johon pelaaja 2 lähettää virusta, jossa robottimerkkinä on "@".

...   ...   ...
.o.   .Q.   .@.
...   ...   ...
Pelin komennot

Pelaajalla on käytössään neljä komentoa: lauta, käännä, vaaka ja pysty. Komennot ja niihin liittyvät säännöt on selitetty alla. Mikäli ohjelmalle syöttää tuntemattoman komennon, tai komennolle antaa väärän määrän parametreja, tulostetaan virheilmoitus "Virheellinen syöte."

> uliuli
Virheellinen syöte.
> vaaka
Virheellinen syöte.
> vaaka 3 2
Virheellinen syöte.
>
Virheellinen syöte.
>
lauta
Komento lauta tulostaa pelilaudan kuten alla on esitetty. Jotta palat erottaisi toisistaan, tulostetaan pystysuunnassa palojen väliin "|"-merkkejä ja vaakasuunnassa "-"-merkkejä. Merkkien ja palojen välissä ei ole välilyöntejä tai tyhjiä rivejä.

Jokaisella rivillä ja sarakkeella on numero, jotka tulostetaan laudan ympärille. Numerointi kulkee sekä vaaka- että pystysuunnassa ykkösestä kahdeksaan niin että numerointi lähtee vasemmasta ylänurkasta. Vaakasuunnassa laudan ja numeron väliin tulostetaan yksi välilyönti. Pystysuunnassa laudan ja numeroiden välissä ei ole tyhjää riviä. Numerot sijoitetaan sekä vaaka- että pystysuunnassa palan keskimmäisen merkin kohdalle.

> lauta
    1   2   3   4
  -----------------
  |...|...|...|...|
1 |...|...|.o.|.o.| 5
  |...|...|...|...|
  -----------------
  |...|...|*.*|...|
2 |.1.|.2.|*.*|...| 6
  |...|...|*.*|...|
  -----------------
  |...|***|...|...|
3 |...|...|.o.|.o.| 7
  |...|***|...|...|
  -----------------
  |...|.*.|...|...|
4 |...|***|...|.o.| 8
  |...|.*.|...|...|
  -----------------
    5   6   7   8
> 
käännä
Komento käännä kääntää pelattavaa palaa 90 astetta. Palojen symmetrian takia ei ole väliä kumpaan suuntaan palaa kääntää. Palaa voi kääntää niin usein kuin haluaa ja kääntäminen ei lopeta pelaajan vuoroa. Komento ei ota parametreja. Kääntämisen jälkeen tulostetaan käännetty pala.

Alla on esitetty kuinka käännä komento vaikuttaa paloihin.

***     *.*    ...     ...    ...     ...    .*.     .*.
... <=> *.*    .1. <=> .1.    .o. <=> .o.    *** <=> ***
***     *.*    ...     ...    ...     ...    .*.     .*.
Esimerkki käännä-komennon toiminnasta.

> käännä
*.*
*.*
*.*
> 
vaaka
Komento vaaka sijoittaa pelattavan palan vaakariville. Komento ottaa parametrinaan luvun väliltä 1-8. Mikäli annettu luku on välin ulkopuolella, tulostetaan virheilmoitus "Virhe: luku ei laudalla." ja pyydetään pelaajalta uusi komento.

Mikäli annettu luku on välillä 1-4, pala lisätään vasemmalta sivulta, ja jos välillä 5-8, oikealta sivulta. Pala lisätään laudalle numeroa vastaavalle riville. Rivien numerot ovat tulostettuina pelilaudan ympärillä. Pala lisätään niin, että se työntää kaikkia rivillä olevia paloja yhden eteenpäin tehden näin itselleen tilaa rivin laitaan. Laudalta pois putoavasta palasta tulee seuraava pelattava pala. Mikäli seuraavassa pelattavassa palassa on robotti, muutetaan sen merkki neutraaliksi, eli merkiksi "o".

Palan lisäys ei saa kumota edellistä siirtoa. Esimerkiksi jos edellinen siirto on ollut vaaka 2, ei seuraava siirto voi olla vaaka 6. Mikäli pelaaja yrittää tehdä kumoavan siirron, tulostetaan virheilmoitus "Virhe: kumoaa edellisen siirron." ja pelaajalta pyydetään uusi komento.

Pelaajan 1 vuoro.
    1   2   3   4
  -----------------
  |.*.|...|...|...|
1 |***|...|.@.|.o.| 5
  |.*.|...|...|...|
  -----------------
  |...|...|...|***|
2 |...|.@.|.2.|...| 6
  |...|...|...|***|
  -----------------
  |...|...|...|...|
3 |...|...|...|.1.| 7
  |...|...|...|...|
  -----------------
  |...|...|*.*|...|
4 |...|...|*.*|.Q.| 8
  |...|...|*.*|...|
  -----------------
    5   6   7   8
Pelattava pala:
...
.o.
...
> vaaka 2
Pelaajan 2 vuoro.
    1   2   3   4
  -----------------
  |.*.|...|...|...|
1 |***|...|.o.|.o.| 5
  |.*.|...|...|...|
  -----------------
  |...|...|...|...|
2 |.@.|...|.@.|.2.| 6
  |...|...|...|...|
  -----------------
  |...|...|...|...|
3 |...|...|...|.1.| 7
  |...|...|...|...|
  -----------------
  |...|...|*.*|...|
4 |...|...|*.*|.o.| 8
  |...|...|*.*|...|
  -----------------
    5   6   7   8
Pelattava pala:
***
...
***
> vaaka 6
Virhe: kumoaa edellisen siirron.
> vaaka 7
Pelaajan 1 vuoro.
    1   2   3   4
  -----------------
  |.*.|...|...|...|
1 |***|...|.Q.|.@.| 5
  |.*.|...|...|...|
  -----------------
  |...|...|...|...|
2 |.@.|...|.o.|.2.| 6
  |...|...|...|...|
  -----------------
  |...|...|...|***|
3 |...|...|.1.|...| 7
  |...|...|...|***|
  -----------------
  |...|...|*.*|...|
4 |...|...|*.*|.o.| 8
  |...|...|*.*|...|
  -----------------
    5   6   7   8
Pelattava pala:
...
...
...
> 
pysty
Komento pysty sijoittaa pelattavan palan pystyriville. Komento ottaa parametrinaan luvun väliltä 1-8. Mikäli annettu luku on välin ulkopuolella, tulostetaan virheilmoitus "Virhe: luku ei laudalla." ja pyydetään pelaajalta uusi komento.

Mikäli annettu luku on välillä 1-4, pala lisätään laudan päältä, ja jos se on välillä 5-8, laudan alta. Pala lisätään laudalle samalla perjaatteella kuin komennossa vaaka on selitetty. Mikäli seuraavassa pelattavassa palassa on robotti, muutetaan sen merkki neutraaliksi, eli merkiksi "o".

Myöskään komennolla pysty ei saa kumota edellistä siirtoa ja tällaisessa tilanteessa toimitaan samoin kuin komennossa vaaka.

Pelaajan 1 vuoro.
    1   2   3   4
  -----------------
  |.*.|...|...|...|
1 |***|...|.@.|.o.| 5
  |.*.|...|...|...|
  -----------------
  |...|...|...|***|
2 |...|.@.|.2.|...| 6
  |...|...|...|***|
  -----------------
  |...|...|...|...|
3 |...|...|...|.1.| 7
  |...|...|...|...|
  -----------------
  |...|...|*.*|...|
4 |...|...|*.*|.Q.| 8
  |...|...|*.*|...|
  -----------------
    5   6   7   8
Pelattava pala:
...
.o.
...
> pysty 2
Pelaajan 2 vuoro.
    1   2   3   4
  -----------------
  |.*.|...|...|...|
1 |***|.o.|.@.|.o.| 5
  |.*.|...|...|...|
  -----------------
  |...|...|...|***|
2 |...|...|.2.|...| 6
  |...|...|...|***|
  -----------------
  |...|...|...|...|
3 |...|.Q.|...|.1.| 7
  |...|...|...|...|
  -----------------
  |...|...|*.*|...|
4 |...|...|*.*|.Q.| 8
  |...|...|*.*|...|
  -----------------
    5   6   7   8
Pelattava pala:
...
...
...
> 
Pelin kulku

Jokaisen vuoron alussa tulostetaan vuorossa oleva pelaaja, pelilauta sekä pelattava pala. Pelin alussa ei tarvitse varautua tilanteeseen, jossa toinen pelaajista on valmiiksi voittanut pelin.

Pelaajan 1 vuoro.
    1   2   3   4
  -----------------
  |.*.|...|...|...|
1 |***|...|.@.|.o.| 5
  |.*.|...|...|...|
  -----------------
  |...|...|...|***|
2 |...|.@.|.2.|...| 6
  |...|...|...|***|
  -----------------
  |...|...|...|...|
3 |...|...|...|.1.| 7
  |...|...|...|...|
  -----------------
  |...|...|*.*|...|
4 |...|...|*.*|.Q.| 8
  |...|...|*.*|...|
  -----------------
    5   6   7   8
Pelattava pala:
...
.o.
...
> 
Pelaajan pelattua vuoronsa tarkastetaan onko peli täättynyt. Jos pelille on löytynyt voittaja, ilmoitetaan siitä pelaajille ilmoituksella "Pelin voitti pelaaja nro.", missä nro on korvattu pelaajan numerolla. Tämän jälkeen ohjelman suoritus loppuu.

Pelaajan 1 vuoro.
    1   2   3   4
  -----------------
  |...|...|...|...|
1 |...|...|.o.|.o.| 5
  |...|...|...|...|
  -----------------
  |...|...|*.*|...|
2 |.1.|...|*.*|...| 6
  |...|...|*.*|...|
  -----------------
  |...|...|...|...|
3 |...|.2.|.@.|.@.| 7
  |...|...|...|...|
  -----------------
  |***|...|...|.*.|
4 |...|...|.o.|***| 8
  |***|...|...|.*.|
  -----------------
    5   6   7   8
Pelattava pala:
...
...
...
> vaaka 8
    1   2   3   4
  -----------------
  |...|...|...|...|
1 |...|...|.o.|.o.| 5
  |...|...|...|...|
  -----------------
  |...|...|*.*|...|
2 |.1.|...|*.*|...| 6
  |...|...|*.*|...|
  -----------------
  |...|...|...|...|
3 |...|.2.|.@.|.@.| 7
  |...|...|...|...|
  -----------------
  |...|...|.*.|...|
4 |...|.@.|***|...| 8
  |...|...|.*.|...|
  -----------------
    5   6   7   8
Pelin voitti pelaaja 2.
Mikäli peli ei päättynyt, siirrytään seuraavan pelaajan vuoroon ja tehdään vuoron alkuun liittyvät aiemmin kuvatut tulosteet. Tulostettavaan karttaan tulee olla päivitettynä edellisen pelaajan siirto sekä sen vaikutukset robottien vastaanottamiin viruksiin.

Palojen ja pelilaudan lukeminen tiedostosta

Ohjelman tulee lukea pelissä olevat palat tiedostosta palat.txt. Pelissä käytettävät palat löytyvät oheisesta tiedostosta. Tiedostoon on tallennettu kertaalleen jokainen pelissä oleva pala, myös robotit joihin pelaaja lähettää virusta. Palan yläpuolella on palaa kuvaava merkki, jonka avulla voidaan määrittä millainen pala on missäkin laudalla pelin alussa. Pala on tallennettu tiedostoon niin että jokainen palan riveistä on omalla rivillään. Palat ovat tiedostossa peräkkäisillä riveillä.

Alla on listattu palojen määrä pelin alussa.

pelaaja 1, 1 kpl
pelaaja 2, 1 kpl
vaakasuora romu, 1 kpl
pystysuora romu, 1 kpl
ristikon mallinen romu, 1 kpl
robottipala, 5 kpl
tyhjä pala, 7 kpl
Pelilauta tulee lukea tiedostosta pelilauta.txt. Pelilauta koostuu neljästä rivistä joista jokaisella on neljä palaa. Palatiedostossa annetut merkit kuvaavat karttatiedostossa kukin yhtä palaa. Tiedoston neljä ensimmäistä riviä siis koostuvat neljästä merkistä, joista jokainen kuvaa yhtä palaa. Tiedoston viidennellä rivillä on vain yksi merkki ja se kuvaa ensimmäistä pelattavaa palaa.

Alla on esitetty esimerkkikarttatiedosto.

..oo
12!.
.-oo
.+.o
.
Apua ohjelman testaukseen

Oheisessa tiedostossa on funktio, jolla voi arpoa erilaisia pelilautoja. Funktio tulostaa arvotun pelilaudan konsoliin samassa formaatissa kuin missä karttatiedostossa oleva pelilauta on.

Oheisessa tiedostossa on yksi ohjelman esimerkkiajo.

Arviointi

Kurssin suorittaminen itsenäisenä työskentelynä muodostuu kolmesta osasta, jotka ovat tämä harjoitustyö, tehtävä 13.10 sekä laaja tentti. Tentti arvostellaan asteikolla hyväksytty/hylätty ja kurssiarvosana muodostuu tämän harjoitustyön ja tehtävän 13.10 painotettuna keskiarvona siten että tämän harjoitustyön osuus arvosanasta on 70%.

Harjoitustyön läpipääsyn minimivaatimus on tehtävänannon mukainen toiminta, luokan Pala toteuttaminen työssä sekä annettujen tiedostojen palat.txt ja pelilauta.txt käyttö. Oikeaa toimintaa testataan automaattitesteillä, kun palautat työsi.

Automaattitestien jälkeen harjoitustyö tarkistetaan käsin kurssihenkilökunnan toimesta. Tämä lopullinen arviointi tehdään vasta tehtävän eräpäivän jälkeen, eli ennen eräpäivää voit vielä palauttaa työtäsi uudestaan, jos sinulla on palautuskertoja jäljellä. Arvosteltava versio on viimeisin tekemäsi palautus.

Arviointikriteereissä vaaditaan, että koodissa toteutetaan luokka Pala pelilaudalla olevan yksittäisen palan esittämiseen. Luokan toimintaa ei määritellä sen enempää, vaan voit toteuttaa luokan parhaaksi katsomallasi tavalla. Muitakin luokkia saa halutessaan toteuttaa. Luokan täytyy kuitenkin olla järkevä ja noudattaa olio-ohjelmoinnin periaatteita.

Luokan tulee olla selkeä kokonaisuus.
Luokan on oltava järkevä kokonaisuuden kannalta ja sitä tulee käyttää ohjelmassa.
Luokkaan kuuluva toiminnallisuus tulee toteuttaa luokan metodeissa, eikä atribuuttien sisältämää tietoa saa kuljettaa luokan ulkopuolelle pelkästään muokkausta varten. Esimerkiksi palan kääntäminen on tehtävä luokan sisällä.
Arviointiasteikko on seuraava:

0: Ohjelma ei toimi tehtävänannon mukaisesti, luokkaa Pala ei ole toteutettu tai annettuja tiedostoja ei ole käytetty.
1: Ohjelma toimii tehtävänannon mukaisesti.
3: Ohjelma toimii tehtävänannon mukaisesti ja on jaettu pienempiin osakokonaisuuksiin funktioita käyttäen, yksittäisen palan tiedot on ohjelmassa talletettu luokkana, eikä ohjelmakoodissa ole räikeitä tyylivirheitä.
5: Ohjelma toimii tehtävänannon mukaisesti, ohjelman funktiot ja luokat muodostavat loogisia kokonaisuuksia ja ohjelma on ohjelmointityylillisesti muutenkin hyvin toteutettu.
Arvostelija voi harkintansa mukaan käyttää myös arvosanoja 2 ja 4 tapauksissa, jotka osuvat listassa esitettyjen kuvausten välimaastoon. 
