# Learning Log van Elize

<details>
<summary>1-2 januari Sprint 3 Responsive maken</summary>

- YMCA --> meer kleur gegeven op basis van feedback.
- Ik kan validator.org nog steeds niet gebruiken, het is nog steeds under maintenance.

Aanpassingen:
cropped-screaminghyrax.svg in image folder.

Probleem Hyrax positie tov speechbubbel:
Eerst loze ruimte uit afbeelding gecropped, daarna speechbubbel en hyrax afbeelding in een grid gezet zodat ze altijd bij elkaar blijven. * MARK: Section welkomgrid toegevoegd.
Margin onder de speechbubbel weggehaald. /*margin-bottom: clamp(180px, 25vw, 300px);\*/
Pijl van speechbubbel verplaatst naar links vanwege nieuwe positie. right: 35px; -> left: 35px;

- MARK: Section Hyrax Image niet meer nodig vanwege controle via grid.

Probleem speech bubble centreren:
Bij screen resize blijft margin-left en margin-right hangen op 363px. Daarboven en onder 48px werkt het zoals gewenst.
Dit 48px overspring punt valt samen met het moment dat de informatiekaartjes van 2 naast elkaar naar alles onder elkaar gaat.
Boven 363px komt er meer ruimte tussen de 2 informatiekaartjes die naast elkaar staan.
De kaarten onder elkaar zetten voordat margin-left 363px wordt bereikt zou het moeten oplossen.
Twee verticale infokaarten naast elkaar wanneer screensize onder 1210px komt? Dat is het moment waarbij 2 infokaarten niet meer horizontaal naast elkaar passen.

Probleem afbeeldingen infokaartjes buiten kader bij verticaal:
Afbeeldingen, paragraaf en link positie gebruiken dezelfde breedte als de max-width van de li, maar er wordt geen rekening gehouden met de marge en padding van het grid van ul.
De border is 8px en de padding 16px aan beide kanten van de afbeelding -> 2\*24= 48px van max-width afhalen.
Ipv bij img, p en a de max-width te veranderen, kan de max-width van het li op max-width: calc(16em - 1,5em); worden gezet en wordt deze waarde door de onderliggende onderdelen inherit.
ul heeft ook nog een max-width nodig afhankelijk van de verschillende beeldgroottes. (Misschien ook minder padding links bij kleine beeldschermen?)

Probleem header alles moet altijd te zien zijn en klikbaar zijn:
Onder ongeveer 495px is de maan van dark theme niet meer aan te klikken.
Kleinste schermbreedte om rekening mee te houden 320px. https://duitdesign.com/what-is-the-smallest-screen-size-you-should-design-for.html https://ux.stackexchange.com/questions/53911/what-is-the-smallest-screen-size-you-design-for
Header design voor 320px dat groter wordt aan de hand van de scherm breedte.

</details>

<details>
<summary>30 dec Sprint 3 Toegankelijkheidstesten</summary>

### Check-out

- Waar staat WCAG en A11y voor?

- Wat vind je lastiger, je laptop/websites alleen met een toetsenbord bedienen of met een screenreader? Waarom? Waar moet je nog mee oefenen?

- Met welke beperking rekening houden vind je het meest lastig?
  Vind je dat je beperkt wordt in wat je kunt ontwerpen?
  Of heb je wellicht al manieren gevonden om vanuit een solide basis - die voor iedereen toegankelijk is - allemaal leuke en mooie extra's toe te voegen als je bezoekers dat goed vinden?

  </details>

<details>
<summary>29 dex Sprint 3 HTML Valideren (begin), Positions e Dialogs practicum, Bi-weekly Geek 2</summary>

### HTML valideren

Deze website validator.w3.org/nu is momenteel niet bruikbaar, daarom zal ik dit later doen. Ik heb de opdracht helemaal doorgenomen dus ik begrijp wel wat de bedoeling is en ik ben blij dat dit bestaat zodat ik kan checken of er geen fouten zijn in mijn code en ze anders verbeteren.

1. Ga naar validator.w3.org/nu. Daar vind je de HTML-validator van het W3C, die toetst jouw HTML aan de living standard van de WHATWG (Web Hypertext Application Technology Working Group). Nb. De HTML-validator kijkt niet naar je stylesheets. CSS valideer je apart via jigsaw.w3.org/css-validator (dat hoef je vandaag niet te doen).
2. Bepaal de invoermethode. Er zijn drie opties.
   Validate by URL is voor jouw live-site de beste: de validator haalt de pagina op zoals een browser dat doet, via de URL, en neemt daarbij ook de door de server (GitHub/Codeberg) geleverde Content-Type en character encoding.
   Validate by File Upload gebruik je voor lokaal werk dat nog niet online staat.
   Validate by Direct Input is voor een fragment dat je snel wilt checken. Let op dat je dan zelf een complete documentstructuur moet plakken, anders valideer je vooral je eigen knip- en plakfout.
3. Leer te onderscheiden tussen Error, Warning en Info.
   Een Error is een schending van de specificatie: ongeldige nesting, een ontbrekend verplicht attribuut, een dubbele id. Die MOET je oplossen.
   Een Warning signaleert iets wat technisch is toegestaan maar bijna altijd onbedoeld is, bijvoorbeeld een section zonder heading. Warnings wil je doorgaans ook oplossen tenzij je weet wat je doet. Vraag bij twijfel even een docent of studentassistent om hulp.
   Een Info is een stijlopmerking, zoals een overbodig type-attribuut op een script.
4. Los fouten van boven naar beneden op. De parser werkt sequentieel en herstelt zelf van fouten, waardoor één probleem vaak een heleboel vervolgmeldingen veroorzaakt. Een niet-gesloten div op regel 40 kan twintig meldingen verderop opleveren. Fiks dus de bovenste fout, valideer opnieuw, en kijk pas dan verder. Een lijst van dertig errors is zelden dertig problemen.
5. Herhaal tot je nul errors over hebt. Valideer opnieuw na elke ronde aanpassingen. Streef naar nul errors. Warnings mag je beargumenteerd laten staan, maar weet dan wel waarom, en leg die afweging vast in je Learning-Log als het een bewuste keuze is.

### Position en Dialogs Practicum

Oefening 1: Positions <br>
<img src="../Elize-WA-Paddenburg/readme-images/Positions oef 1.png" alt="Positions oef 1" width="500"> <br>

Handig om te onthouden:

```css
/**********/
/* HEADER */
/**********/

header {
  position: sticky;
  top: 0;
  z-index: 10;
  backdrop-filter: blur(4px);
}

/************************/
/* BUTTON IN HET HOEKJE */
/************************/

main button {
  position: fixed;
  right: var(--whitespace);
  bottom: var(--whitespace);
  z-index: 10;
}

/************************/
/* EERSTE AFBEELDING/H3 */
/************************/

li:nth-of-type(1) {
  position: relative;
}

li:nth-of-type(1) h3 {
  position: absolute;
  right: 0;
  top: 0;
}

/************************/
/* TWEEDE AFBEELDING/H3 */
/************************/

li:nth-of-type(2) {
  position: relative;
}

li:nth-of-type(2) h3 {
  position: absolute;
  left: 1rem;
  right: 1rem;
  bottom: 1rem;
}
```

Oefening 2: Dialogs en Modals <br>
<img src="../Elize-WA-Paddenburg/readme-images/Dialogs oef 2.png" alt="Dialogs oef 2" width="500"> <br>
Verschil:

- Dialogs hoef je niet weg te klikken om de site te blijven gebruiken
- Modals moet je wegklikken voordat je de rest van de site kan gebruiken.
- https://blog.webdevsimplified.com/2023-04/html-dialog/

```css
header dialog::backdrop {
  /* STAP 2. */
  /* JOUW CODE HIER */
  /* background-color en backdrop-filter */
  background-color: #f099;
  backdrop-filter: blur(0.5em);
}

/* bonus */
/* zodat de content onder de dialog niet kan scrollen */
html:has(header dialog:open) {
  overflow: clip;
  scrollbar-gutter: stable;
}
```

Dialogs zijn fancy maar ik ben er nog niet aan toe met mijn eigen website. Dit is de eerste keer programmeren voor mij dus ik vind dit voor nu nog een stap te ver. Maar ik zal het opslaan voor in de toekomst.

### Bi-weekly geek 2

"Is internettoegang een mensenrecht?" of "Zijn overheden verantwoordelijk voor de betrouwbaarheid van het internet?"

- ChatGPT faces tougher rules under EU online safety regime
- https://www.euronews.com/2026/07/27/ai-chatbots-citing-russian-propaganda-sourced-from-eu-sanctioned-outlet
- https://www.youtube.com/watch?v=HRvbrsXKY74

Het is een moeilijke kwestie of internettoegang een mensenrecht is of overheden verantwoordelijk zijn voor het internet. Ik denk persoonlijk dat het wel belangrijk is dat overheden zich ermee bemoeien omdat iedereen er tegenwoordig op zit. Deze bronnen laten zien dat het best gevaarlijk kan zijn in welke bubbel je terecht komt. Dit maakt het lastig. Het is belangrijk voor iedereen om kritisch na te denken en onderzoek te doen voordat ze iets blindelings gaan geloven. Ik vind wel dat de overheid tot een bepaald punt verantwoordelijk is om het veiliger te maken voor iedereen omdat het een grote impact heeft op de maatschappij waar de overheid over gaat. Of het een mensenrecht is, is een ander ding. Iedereen die het kan betalen kan het gebruiken, maar het is niet een basisbehoefte om te leven. Mogelijk in de toekomst wel om een sociaal bestaan te kunnen hebben.

</details>

<details>
<summary>20 dec Sprint 3</summary>

Van feedback:
<br><br>
Lyrics opdracht:

- In plaats van allerlei aparte grids voor de sections --> 1 main grid maken
- Stippen tussen YMCA past wel!
- Kleur gebruiken, past bij het nummer. Vrolijkheid en verschillende mensen.
- Titel duidelijker dat het los staat van de tekst.
- HAPPY --> in stukjes.
- Young man is een goed ritme. Grote regelafstand --> maakt het te lang --> I said is een soort tussenzin. Misschien kan dat tussen "Young man" en de andere zin. (de ruimte tussen 2 kolommen).

Website:

- Afbeelding van kaarten relative maken aan de box (position?)
- Eerst mobiel fixen, van klein naar groot is makkelijker!

</details>

<details>
<summary>19 dec Sprint 3 Formulier styling, Achtergrond image, Variabele fonts, CSS animaties</summary>

#### Background image

```css
html {
  color-scheme: light dark;

  --background-pattern: light-dark(
    url("../images/WA%21%20light%20mode.svg"),
    url("../images/WA%21%20dark%20mode.svg")
  );
}

body {
  background-color: var(--background);
  background-image: var(--background-pattern);
  background-repeat: repeat;
  background-size: 30px 30px;
  background-position: top left;
  background-attachment: fixed;
}
```

<img src="../Elize-WA-Paddenburg/readme-images/Background image WA!.png" alt="Background image WA!" width="500"> <br>
Alleen loop ik ertegenaan dat de ruimte tussen de afbeeldingen niet groot genoeg is.

#### Formulier styling

<img src="../Elize-WA-Paddenburg/readme-images/Formulier styling.png" alt="Formulier styling" width="300"> <br>

Het formulier heeft nu kleur. De border om de "legend" tekst moet wijder omdat er nu een lelijk gat zit tussen de border van het hele formulier. Daarnaast zie ik dat de achtergrond nu echt veel te druk is. Dus daar moet ik ook nog naar kijken. Misschien dat de kleur lichter moet van de WA! tekst en meer ruimte tussen de afbeeldingen.

#### Practicum variabele fonts

<strong>Oefening 1 Variabele fonts</strong><br>
<img src="../Elize-WA-Paddenburg/readme-images/Variabele fonts oefening 1.png" alt="Variabele fonts oefening 1" width="300"> <br>
<strong>Oefening 2 Variabele fonts</strong><br>
<img src="../Elize-WA-Paddenburg/readme-images/Variabele fonts oefening 2.png" alt="Variabele fonts oefening 2" width="300"> <br>
<strong>Oefening 3 Variabele fonts</strong><br>
<img src="../Elize-WA-Paddenburg/readme-images/Variabele fonts oefening 3.png" alt="Variabele fonts oefening 3" width="300"> <br>

#### Belangrijk info uit "variabele fonts"

```css
h1 {
  span {
    font-family: "Nabla Variable", sans-serif;
    font-variation-settings:
      "EDPT" 0,
      "EHLT" 0;
    transition-duration: 1s;

    &:nth-of-type(1) {
      transition-delay: 0s;
    }
    &:nth-of-type(2) {
      transition-delay: 0.5s;
    }
    &:nth-of-type(3) {
      transition-delay: 1s;
    }
  }
}

h1:hover {
  span {
    font-variation-settings:
      "EDPT" 200,
      "EHLT" 25;
  }
}
```

Om een transition-delay te maken die zich automatisch aanpast aan het aantal letters, kun je sibling-index() gebruiken. De sibling-index() van een element geeft aan het hoeveelste kind van de parent het element is. Voor de eerste <span> is de sibling-index() 1, voor de tweede <span> 2, enzovoort.

Met calc() - van calculate - kun je voor de transition-delay een berekening maken waarin je de sibling-index() vermenigvuldigt met een korte tijd:

transition-delay:calc( sibling-index() \* .5s );

```css
h1 {
  span {
    font-family: "Nabla Variable", sans-serif;
    font-variation-settings:
      "EDPT" 0,
      "EHLT" 0;
    transition-duration: 1s;
    transition-delay: calc(sibling-index() * 0.5s);
  }
}

h1:hover {
  span {
    font-variation-settings:
      "EDPT" 200,
      "EHLT" 25;
  }
}
```

#### Practicum CSS Animaties

Simpele animatie

```css
@keyframes --gnome-animation {
  0% {
    rotate: 0turn;
  }
  100% {
    rotate: 1turn;
  }
}

img {
  animation-name: --gnome-animation;
  animation-duration: 2s;
  animation-iteration-count: infinite;
}
```

Hou rekening met "reduced" motion

```css
@keyframes --wolf-animation {
  0% {
    translate: -3em 3em;
  }
  25% {
    translate: -3em -3em;
  }
  50% {
    translate: 3em -3em;
  }
  75% {
    translate: 3em 3em;
  }
  100% {
    translate: -3em 3em;
  }
}

img {
  @media (prefers-reduced-motion: no-preference) {
    animation-name: --wolf-animation;
    animation-duration: 4s;
    animation-iteration-count: infinite;
    animation-timing-function: linear;
  }
}
```

Belangrijke functies: (uit practicum CSS animaties)

- animation-timing-function - om het tempo en de versnelling van de animatie te bepalen;
- animation-direction - om een animatie achteruit of heen en weer af te spelen;
- animation-delay - om een animatie later te laten starten;
- animation-play-state - om een animatie (tijdelijk) te pauzeren en weer te hervatten;
- animation-fill-mode - best complex. Standaard springt een element terug naar de oorspronkelijke status als een animatie klaar is. Met animation-fill-mode kun je het element op het laatste keyframe laten staan als de animatie klaar is, of het element alvast op het eerste keyframe laten staan voordat de animatie start.
- https://matthewlein.com/tools/ceaser
  <br>

<strong>CSS animaties oefening 1</strong><br>
<img src="../Elize-WA-Paddenburg/readme-images/CSS animaties oefening 1.png" alt="CSS animaties oefening 1" width="300"> <br>
<strong>CSS animaties oefening 1</strong><br>
<img src="../Elize-WA-Paddenburg/readme-images/CSS animaties oefening 2.png" alt="CSS animaties oefening 2" width="300"> <br>

Ik heb alleen oefening 1 en 2 voor een deel gedaan om mezelf te orienteren met hoe de animaties werken. Mocht ik in de toekomst ver genoeg zijn met mijn websites dat ik hier tijd voor heb, dan zal ik het practicum nog eens doornemen.

</details>

<details>
<summary>18 dec Sprint 3 Lesdag 3 + Feedback</summary>

#### Feedback Diederik + Studentassistent

Lyrics opdracht:

- In plaats van allerlei aparte grids voor de sections --> 1 main grid maken
- Stippen tussen YMCA past wel!
- Kleur gebruiken, past bij het nummer. Vrolijkheid en verschillende mensen.
- Titel duidelijker dat het los staat van de tekst.
- HAPPY --> in stukjes.
- Young man is een goed ritme. Grote regelafstand --> maakt het te lang --> I said is een soort tussenzin. Misschien kan dat tussen "Young man" en de andere zin. (de ruimte tussen 2 kolommen).

Website:

- Overflow: ergens staat een width waardoor je zijwaards moet scrollen (al aangepast).
- Max-width: 30 em; weghalen bij de main. Alleen bij section gebruiken (gezien via inspecteren door studentassistent) (al aangepast).
- Text-shadow blur anders staat die shaduw te druk in de speech bubble (al aangepast).
- Afbeelding van kaarten relative maken aan de box (position?)
- Eerst mobiel fixen, van klein naar groot is makkelijker!

#### Workshop seizoensgroetjes

<img src="../Elize-WA-Paddenburg/readme-images/Seizoensgroetjes.png" alt="Voorbeeld uit de les 2" width="300"> <br>

```css
main {
  /*max-width: 30em;*/
  margin: auto;
  display: grid;
  gap: 1em;
}
```

Max-width weggehaald en nu is er eindelijk geen white space meer aan de linkerkant van mijn informatiekaarten!
Dit was een tip van de studentassistent.

<img src="../Elize-WA-Paddenburg/readme-images/Hyrax afbeelding te groot.png" alt="Hyrax afbeelding is te groot" width="300"> <br>

Ik heb door te "inspecteren" ontdekt dat doordat mijn hyrax afbeelding te groot is, ik niet meer op de knoppen in de header kon drukken.

```css
.hyrax-image {
  --fluid-200-600: clamp(200px, 36.3636px + 45.4545vw, 600px);
}
```

Ik heb de hyrax image grootte responsive gemaakt door utopia.fyi te gebruiken en daarmee een clamp code te genereren. Ik had gekozen voor min: 200px en max: 600px.

#### Check-out

1. Welke variabelen van Seraphs gebruik je in de opmaak van je songtekst?

- Nu nog niets, ik zal eerst het practicum van variabele fonts afmaken.

2. Wat voegt iedere variabele toe aan je ontwerp (denk aan leesbaarheid, hiërarchie of de uitstraling die je wil bereiken)?

- De nadruk kunnen leggen op bepaalde woorden.

3. Hoe zou je animatie kunnen toepassen om het ritme of de accenten in de weergave van je songtekst nog beter visueel te maken?

- Daarvoor ga ik eerst het practicum CSS animaties doen.

</details>

<details>
<summary>16 dec Sprint 3 Lesdag 2 </summary>

#### Hierarchie en Grid

#### Check-out

1. Waarom is het goed om een grid in je ontwerp toe te passen? Noem een reden voor de ontwerper en een voor de bezoeker.

- Het geeft een goed overzicht aan het ontwerp en als je een grid hebt, is het ook nog makkelijker aan te passen waar alles staat.

2. Noem drie manieren om chaos in je ontwerp te voorkomen.

- Grid
- Lettertype Scale
- Kleurenpalet kiezen

3. Hoeveel gekkigheid moet er in je werk zitten?

- Genoeg om het interessant te maken.

</details>

<details>
<summary>15 dec Sprint 3 Songtekst HTML/CSS Versie 1</summary>

### Songtekst YMCA Versie 1

#### Songtekst Lesvoorbeeld

Ik heb als uitgangspunt het voorbeeld gebruikt van de les van gister:<br>

<img src="../Elize-WA-Paddenburg/readme-images/Voorbeeld uit de les 1.png" alt="Voorbeeld uit de les 1" width="300"> <br>
<img src="../Elize-WA-Paddenburg/readme-images/Voorbeeld uit de les 2.png" alt="Voorbeeld uit de les 2" width="300"> <br>

#### YMCA Songtekst V1

<img src="../Elize-WA-Paddenburg/readme-images/Songtekst YMCA V1 PT1.png" alt="Songtekst YMCA V1 PT1" width="300"> <br>
<img src="../Elize-WA-Paddenburg/readme-images/Songtekst YMCA V1 PT2.png" alt="Songtekst YMCA V1 PT2" width="300"> <br>
<img src="../Elize-WA-Paddenburg/readme-images/Songtekst YMCA V1 PT3.png" alt="Songtekst YMCA V1 PT3" width="300"> <br>

#### Songtekst V1 HTML

<img src="../Elize-WA-Paddenburg/readme-images/Songtekst YMCA V1 HTML PT1.png" alt="Songtekst YMCA V1 HTML PT1" width="300"> <br>
<img src="../Elize-WA-Paddenburg/readme-images/Songtekst YMCA V1 HTML PT2.png" alt="Songtekst YMCA V1 HTML PT2" width="300"> <br>

#### Songtekst V1 CSS

<img src="../Elize-WA-Paddenburg/readme-images/Songtekst YMCA V1 CSS.png" alt="Songtekst YMCA V1 CSS.png" width="300"> <br>

</details>

<details>
<summary>14 dec Sprint 3 Lesdag 1</summary>

#### Artikelen lezen en check out

1. Leg uit wat er met de volgende termen bedoeld wordt: kerning, tracking, leading, flush-left, flush-right, centered, justified, indent, outdent, modular scale, movable type, focus punt, vijf soorten contrast, spatial tension. (Hint, alle termen staan in de artikelen die we samen gelezen hebben) <br>

- Kerning: De afstand tussen aparte letters.
- Tracking: De afstand tussen alle letters.
- Leading: De afstand tussen regels.
- Flush-left: De tekst zoveel mogelijk links en rechts eindigt het ongelijk.
- Flush-right: De tekst zoveel mogelijk rechts en links eindigt het ongelijk.
- Centered: Tekst staat in het midden en het is rechts en linkt ongelijk.
- Justified: Tekst rechts en links gelijk.
- Indent: Ruimte aan de linkerkant voor de tekst om meer structuur aan de tekst te geven.
- Outdent: Ruimte aan de rechterkant van de tekst.
- Modular scale: Een vaste maat van lettergrootte, zodat het allemaal duidelijk is en niet chaotisch wordt.
- Focus punt: Belangrijkste element waar de gebruiker naar moet kijken (benadrukken met kleur/grootte/dikte etc.).
- Vijf soorten contrast: Grootte, gewicht, kleur, stijl (schuin), spatiering.
- Spatial tension: Ruimtelijke spanning in typografie is gewoon spelen met ruimte: je zet tekst soms lekker krap op elkaar en laat er daarnaast weer veel leegte omheen, zodat het ontwerp meteen leeft en opvalt.

2. Wat is jouw ideale regellengte (measure)? Leg uit waarom. <br>

- Ik heb recentelijk een video gekeken over het ontwerpen van een portfolio website. Daar had hij in verteld dat je het beste de scale: 8, 16, 24 kan gebruiken. Dus multiples of 8. Dus dat probeer ik te gebruiken. https://youtu.be/Q2IupOJHrzM?si=Jo-FvrQ__S3s0g3C

3. Als je in een ontwerp maar één variabele tot je beschikking had om hiërarchie aan te brengen (grootte, plaatsing, spacing, lettersoorten), welke zou je dan gebruiken en waarom? <br>

- Grootte, omdat dat het meeste opvalt en daardoor is het meteen duidelijk wat belangrijker is en wat minder.

#### Songtekst opdracht (eerste poging)

<img src="../Elize-WA-Paddenburg/readme-images/Songtekst opdracht 1.jpg" alt="Songtekst opdracht 1" width="500"> <br>

<u>Opdracht 2</u>
Gekozen nummer Tame Impala - Let it Happen, omdat het de enige naam was die me bekend voor kwam. En toen ik de video keek kon ik me er wel iets bij voorstellen. <br>

- Wat wil je bij de kijker bereiken met je vormgeving? <br>
  Dat ze het grappig vinden. Een beetje zoals een strip/meme/cartoon.

- Hoe voegt jouw opzet iets toe aan de tekst?
  Door de foto van de hyrax op de wc, verandert de betekenis van de tekst. Van "When it happens, let it happen" naar "als je naar de wc moet, moet je gaan".

- Wat is een volgende stap: welke schets vind je het meest geschikt om digitaal uit te werken?
  De WC uitwerking omdat het het meest grappig is en mensen kunnen er meteen een betekenis in zien.

- Hoe zou je dit kunnen aanpakken in code? (vraag hulp wanneer je het niet zeker weet)
  Een foto en tekst eronder en erna.

  <u>Opdracht 3</u>
  <img src="../Elize-WA-Paddenburg/readme-images/Songtekst experiment 1.png" alt="Songtekst experiment 1" width="200"> <br>
  Dit is mijn eerste uitwerking zonder het typografie practicum gedaan.

  #### Songtekst opdracht (tweede poging)

  <u>Feedback van Diederik</u>
  <br>
  Een nummer kiezen wat beter past bij de sfeer: iets grappigs, absurds, cartoony.<br>
  YMCA past dan beter omdat het grappig, raar en leuk is!

- Village People - YMCA (OFFICIAL Music Video 1978) <br>
  Afbeeldingen komen pas de volgende week van de sprint. Nu focussen we vooral op de nadruk leggen op de manier waarop er gezongen wordt, met behulp van typografie. <br>

  <u>Schets</u> <br>
  <img src="../Elize-WA-Paddenburg/readme-images/Songtekst schets 2.jpg" alt="Songtekst schets 2" width="500"> <br>

  <u>Uitwerking</u> <br>
  <img src="../Elize-WA-Paddenburg/readme-images/YMCA HTML V1.png" alt="YMCA HTML V1" width="200"> <br>
  <img src="../Elize-WA-Paddenburg/readme-images/YMCA HTML V1 Code.png" alt="YMCA HTML V1" width="200"> <br>

  <u>Elementen om te proberen</u>

- font-family
- font-style
- font-size
- measure
- line-height
- letter-spacing
- word-spacing

</details>

<details>
<summary>12 dec Sprint 2 Verbeteringen</summary>

### Wat heb ik vandaag gedaan?

- Mijn naam "Elize" is Nederlands. Gister tijdens het voortgangsgesprek/toegankelijkheidstest hoorde ik dat de Engelstalige narrator het niet goed uitsprak. Nu staat het gemarkeerd als Nederlands.
- Extra informatiekaart toegevoegd.
- Alle aantekeningen doorgegaan en aangepast aan html/css of in to-do-list gestopt.
- Beginnetje gemaakt aan Sources section.
- Grid van de informatiekaartjes aangepast met behulp van het practicum: Practicum Grid 101 + Media queries 101.
  <br>
  <img src="../Elize-WA-Paddenburg/readme-images/Kaart horizontaal.png" alt="Kaart horizontaal" width="300"> <br>
  <img src="../Elize-WA-Paddenburg/readme-images/Kaart verticaal.png" alt="Kaart verticaal" width="150"> <br>
- Practicum Responsive grid + Grid-areas gedaan <br>
  <img src="../Elize-WA-Paddenburg/readme-images/Practicum Responsive grid + Grid-areas  oef 1.png" alt="Responsive grid + Grid-areas  oef 1" width="300"> <br>
  <img src="../Elize-WA-Paddenburg/readme-images/Practicum Responsive grid + Grid-areas  oef 2.png" alt="Responsive grid + Grid-areas  oef 2" width="300"> <br>
  <img src="../Elize-WA-Paddenburg/readme-images/Practicum Responsive grid + Grid-areas  oef 3.png" alt="Responsive grid + Grid-areas  oef 2" width="300">

</details>

<details>
<summary>11 dec Sprint 2 Lesdag 6 Retrospect, zelfevaluatie en voortgang </summary>

### Zelfevaluatie Sprint 2

<img src="../Elize-WA-Paddenburg/readme-images/Zelfevaluatie Sprint 2 _1.jpg" alt="Zelfevaluatie sprint 2" width="300">
<br>
Best wel wat dingen zijn gelukt volgens de voorwaarden en competenties. Hier zijn de dingen waar ik nog aan moet werken:

- Practica terugwerken (ook aantekeningen in notitieboek).
- Toegankelijkheidstest en verbeterlijstje.
- Website meer responsive maken voor verschillende schermresoluties.
- Website afmaken aan de hand van mijn figma design.

### Retrospect Tekening Sprint 2

<img src="../Elize-WA-Paddenburg/readme-images/Sprint 2 Retrospect tekening V2_1.jpg" alt="Retrospect tekening sprint 2" width="500">
<br>
Mijn hoofd was geblokkeerd geraakt doordat ik na voortgang 1 de druk enorm voelde. Ik had voor mijn idee alles gedaan wat ik kon met de kennis die ik had en mijn hoofd deed het niet meer. Daar ben ik uitgekomen door om hulp te vragen en stapje voor stapje te werken. Daar gaat de tekening over.
<br>

#### Retrospect warming up

Dit zijn de opdrachten die ik had gedaan voorafgaand de tekening volgens het werkblad.
<br>
<img src="../Elize-WA-Paddenburg/readme-images/Retrospect Sprint 2 opdr 1-3_1.jpg" alt="retrospect s2 opdr 1-3" width="300">
<br>
<img src="../Elize-WA-Paddenburg/readme-images/Retrospect Sprint 2 opdr 4_1.jpg" alt="retrospect s2 opdr 4" width="300">
<br>

### Voortgangsgesprek - Diederik

- Light-Dark mode tabben werkt niet zonder screenreader, maar wel met
- "White space" aan linker kant --> Wil je daar wat anders neerzetten? Idee om "plasmuur/tijdlijn van hyraxes te doen" Visueel is een leuke ervaring dan die informatieve kaartjes.
- Het begint cartoonachtig en die zijn heel formatief, dat past niet zo bij elkaar.
- Hyrax zit nu verstopt achter speech bubble, klopt dat? Wel grappig om een hyrax te verstoppen in iets, zoals een grot.
- De onderstreepte home geeft verwarring met linkjes. Met add-ons kan je testen vanuit verschillende kleurenblindheden.
- Zorg voor goede kleurcontrast.
- Titel en tekst in speech bubble komt niet overeen.
- "Elize" is Nederlands, dat kan je aanpassen voor de screenreader.
- Vraag Sanne of de studentassistenten om je code te controleren van de week.
- Wat is je doelgroep? Als je het te cartoony maakt is het misschien een leuke feitjes website voor kinderen en anders voor de Nederlandse Klipdasvereniging.
- Idee: Light = volwassen versie, serieuze website. Dark = funny uitstraling.

### Check-out

Feedback

- Lucius: dark mode hele goede kleuren! Die stippenachtergrond past goed bij de comic sans lettertype.

#### Volgens zelfevaluatie:

- Practica terugwerken (ook aantekeningen in notitieboek).
- Toegankelijkheidstest en verbeterlijstje.
- Website meer responsive maken voor verschillende schermresoluties.
- Website afmaken aan de hand van mijn figma design.

#### Volgens voortgangsgesprek:

- Light-Dark mode tabben werkt niet zonder screenreader, maar wel met
- "White space" aan linker kant --> Wil je daar wat anders neerzetten? Idee om "plasmuur/tijdlijn van hyraxes te doen" Visueel is een leuke ervaring dan die informatieve kaartjes.
- Het begint cartoonachtig en die zijn heel formatief, dat past niet zo bij elkaar.
- Hyrax zit nu verstopt achter speech bubble, klopt dat? Wel grappig om een hyrax te verstoppen in iets, zoals een grot.
- De onderstreepte home geeft verwarring met linkjes. Met add-ons kan je testen vanuit verschillende kleurenblindheden.
- Zorg voor goede kleurcontrast.
- Titel en tekst in speech bubble komt niet overeen.
- "Elize" is Nederlands, dat kan je aanpassen voor de screenreader.
- Vraag Sanne of de studentassistenten om je code te controleren van de week.
- Wat is je doelgroep? Als je het te cartoony maakt is het misschien een leuke feitjes website voor kinderen en anders voor de Nederlandse Klipdasvereniging.

</details>

<details>
<summary>10 dec Sprint 2</summary>

### Wat heb ik vandaag gedaan?

- Aria labels toegevoegd aan linkjes naar articles. Uit de aantekeningen van de les van gister kon ik kiezen tussen een arialabel of "read the article" specifieker maken. Ik heb gekozen voor de eerste omdat het anders heel krap wordt op de informatie kaartjes. Ik begrijp wel dat het praktische en duidelijkheid heel belangrijk is voor een website.

```html
<a
  href="https://www.labrujulaverde.com/en/2026/11/the-africa-stone-the-fossilized-urine-used-to-make-perfumeand-by-scientists-to-understand-the-climate-of-50000-years-ago/"
  aria-label="Read the article about the Africa Stone and its use in perfume and climate research"
  >Link to article</a
>
```

- Huidige pagina duidelijk gemaakt door het een andere kleur te geven en voor narrator duidelijk gemaakt welke pagina het op staat.

```css
nav a[aria-current="page"] {
  font-weight: bold;
  color: var(--current-page);
  text-decoration: underline;
}
```

```html
<nav aria-label="Main navigation">
  <a href="index.html" aria-current="page">Home</a>
  <a href="contact.html">Contact</a>
  <a href="https://github.com/Elwianpa/Elize-WA-Paddenburg"> Learning Log </a>
</nav>
```

- Voor de zekerheid alle checkboxes onaangevingt gemaakt omdat mensen bewust moeten kiezen hun informatie te delen. Anders is het een dark pattern.
- Alle elementen die niet de taal zijn waarop de website staan moeten aangegeven worden als een andere taal. Dit kan door bijvoorbeeld het volgende te doen:

```html
<h1 lang="en">Howdy</h1>
en bij een paragraph: <span lang="en">Word</span> in een paragraph.
```

Maar omdat omdat mijn website al in het Engels is en ik geen woorden in een andere taal gebruik, is het niet nodig.

- Tekst selectiekleur toegevoegd

```css
/*Tekst selectie*/
::selection {
  background: #228b22;
  color: white;
}
```

- Algemene selectiekleur vastgesteld
- Vereist toegevoegd in form
- Form:valid button toegevoegd, dat het duidelijk is wanneer de gebruiker de juiste informatie ingevuld heeft
- Formfields een logische lengte gegeven
- Skiplink gemaakt en gestyled, komt alleen tevoorschijn bij focus.

```css
body > a:nth-of-type(1) {
  padding: 0.5em;
  background-color: black;
  color: white;
  position: absolute;
  top: 0;
  left: -9999999em;

  &:focus {
    left: 0;
  }
}
```

</details>

<details>
<summary>09 dec Sprint 2 Lesdag 5</summary>

### Wat heb ik vandaag gedaan?

### Aantekeningen gemaakt in de les over toegankelijkheids tricks:

#### Header gemaakt zoals uit mijn figma design: <br>

  <img src="../Elize-WA-Paddenburg/readme-images/Light mode opzet.png" alt="Light mode opzet" width="300">
  <img src="../Elize-WA-Paddenburg/readme-images/Dark mode opzet.png" alt="Dark mode opzet" width="300">
  <br><br>
  Ik had inspiratie gekregen van Sanne's website waarin hij ook emoji's gebruikte voor de radio buttons van tekst grootte.
  Ik heb het gebruikt voor mijn light/dark modes.

```css
header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background-color: var(--header-color);
  padding: 15px 30px;
}

header h2 {
  color: var(--header-text);
}

nav {
  display: flex;
  gap: 15px;
  align-items: center;
}

nav a {
  color: var(--header-text);
  text-decoration: none;
  font-size: 16px;
}

nav a:hover {
  color: var(--header-hover);
}

label {
  display: flex;
  align-items: center;
  font-family: "Geist";
  cursor: pointer;
  font-size: 24px;
  padding: 8px;
  border-radius: 8px;
}

/* Highlight selected emoji */
label:has(input:checked) {
  background: var(--radiobutton);
}

label:hover {
  background: var(--header-hover);
}
```

#### Aria label's gebruiken voor knoppen waarvan de tekst er niet staat. Zo kunnen mensen het ook met de narrator begrijpen. (die staan bij de radio buttons).

```html
<label>
  <input
    type="radio"
    class="visually-hidden"
    name="theme"
    value="auto-theme"
    checked
    aria-label="light theme auto"
  />
  🌗
</label>
```

#### Visually hidden van A11Y "hidden content" gebruikt voor mijn radio buttons.

```css
/*Iets wel fuctioneel houden maar verstoppen, met narrator hoor je het wel*/
.visually-hidden {
  clip: rect(0 0 0 0);
  clip-path: inset(50%);
  height: 1px;
  overflow: hidden;
  position: absolute;
  white-space: nowrap;
  width: 1px;
}
```

#### De "bubbels" linkjes zijn weg uit feedback van Sanne. De hele website moest over hetzelfde onderwerp gaan dus vandaar dat het nu alleen over de Hyrax gaat.

#### Afgelopen weekend aan cards gewerkt volgens het grids practicum:

```html
<section id="informatiekaarten">
  <ul>
    <li>
      <!--src="https://primary.jwwb.nl/public/t/h/f/temp-bhhhipszvctdprtrkfvq/bk4a4906-high.jpg"-->
      <img
        src="images/Hyrax-side.svg"
        alt="Picture of a hyrax seen from the side."
      />
      <h2>The Hyrax</h2>
      <p>
        When you see a hyrax you may think it is related to ginea pigs or
        marmots, however it is actually closer related to elephants and
        manatees.
      </p>
      <a
        href="https://www.labrujulaverde.com/en/2026/11/the-africa-stone-the-fossilized-urine-used-to-make-perfumeand-by-scientists-to-understand-the-climate-of-50000-years-ago/"
        >Link to article</a
      >
    </li>
    <li>
      <!--src="https://www.campusreview.com.au/wp-content/uploads/2015/11/rodentpee.jpg"-->
      <img
        src="images/Hyraceum.svg"
        alt="Picture of a massive pile of fossilised hyrax urine."
      />
      <h2>Hyraceum</h2>
      <p>
        The hyrax is a creature of habit. Generations of hyrax families will
        urinate in the exact same spot. One spot was found to have been used for
        55.000 years!
      </p>
      <a
        href="https://www.theguardian.com/science/2013/feb/16/rock-hyrax-toilet-habits-climate-scientists"
        >Link to article</a
      >
    </li>
    <li>
      <!--src="https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fa-z-animals.com%2Fmedia%2F2023%2F03%2Fshutterstock_61229197-1024x682.jpg&f=1&nofb=1&ipt=58e0342cc5477e4f27a80d31b31f13963f6aefc9d9280741ae34133bece7c027&ipo=images"-->
      <img src="images/Hyrax-yelling.svg" alt="Picture of a screaming hyrax." />
      <h2>A noisy animal</h2>
      <p>
        Recently the hyrax has become well known for the many different sounds
        they can make, including squiking and screaming.
      </p>
      <a
        href="https://www.nationalgeographic.com/animals/article/why-these-furry-male-mammals-sing-with-human-like-rhythm"
        >Link to article</a
      >
    </li>
  </ul>
</section>
```

- Home, Learning log, contact naar header verplaatst zodat alles netjes bij elkaar staat en te vinden is.
- Styling kleur light en dark mode volgens figma design (nog niet allees, maar een groot deel!).
- Readme aangepast op basis van Mat's zijn voorbeeld (aangeraden in de les). https://gitbook-ng.github.io/syntax/markdown.html#headings Hier ook een handig guide book gevonden om naar te refereren.

```css
html {
  --header-color: light-dark(#f75211, #200137);
  --header-text: light-dark(#200137, #f75211);
  --header-hover: light-dark(#ffff, deeppink);
  --radiobutton: light-dark(yellow, #663399);
  --link-color: light-dark(deeppink, deeppink);
  --card-color: light-dark(#ffff, #200137);
  --card-stroke: light-dark(#f75211, #f75211);
}
```

### Geleerd over mijn eigen werkstijl:

- Gevoelig voor druk en stress --> hoofd kan blokkeren
- In een ander rustig lokaal werken voor concentratie
- 1 ding kiezen om op te focussen en de rest even laten voor wat het is: in mijn geval kan ik het beste de website zelf eerst rond krijgen en daarna verbeteringen maken door de practica te bekijken.
- Het is fijn om te weten dat ik niet de enige ben die moeite heeft met de druk.
- Aan het begin vond ik het leuk om te programmeren, maar door de druk ben ik het plezier een beetje verloren. Toen ik besloot vandaag om op 1 ding te focussen, begon ik het weer leuk te vinden en was ik trots op mezelf voor het maken van een header.
- Lijst maken: prioriteit, huiswerk en "leuk om te hebben".
- Aantekeningen allemaal fysiek bijhouden zodat het kan tellen als checklist voor de website.
- Fysiek opschrijven wat ik allemaal gedaan heb zodat het makkelijker bij te houden is in het logboek.
- Piekeren helpt niet. Het is of aan school werken of er niet aan denken. Uiteraard plan ik wel altijd uren in om eraan te werken, daarom hoef ik er niet aan te denken.

### Check-out

#### _Bedenkt wat je nog gaat doen voor vrijdag_

> Er is veel te doen. Ik begin met mijn aantekeningen doornemen van de les en de toegankelijkheidstricks toe te voegen en mijn website helemaal te stylen volgens mijn figma design. Daarna is mijn plan om de practica langs te gaan wat ik allemaal nog mis. Ik loop achter doordat mijn hoofd geblokkeerd was door de druk. Hierboven kan je zien op welke manieren ik dat kan oplossen en die ben ik allemaal ook actief aan het toepassen.

</details>

<details>
<summary>02 dec Sprint 2</summary>
<br>
**_2 December - Huiswerk_**
<br>
<u>Check out</u>
<br>

- Wat is een wireflow en wat heb je er aan? <br>
  Je kan daardoor ontwerpen wat de volgende stap is als je ergens op klikt.
- Wat zijn dark UX patterns? Geef drie voorbeelden... <br>
  "Nog maar 1 over!", "deze sale eindigt over 10min", het moeilijk maken om een abbonnement op te zeggen.
  <br><br>
  <u>Tips/voorwaarden</u>
  - "Show headers" moet goed werken
  - Goed door website zonder muis kunnen navigeren (tab)
  - Voice: Nederlandse en Engelse stem hebben (narrator)
    <br><br>

  <u>Spiekbrief shortcuts</u>
  <br>
  <img src="../Elize-WA-Paddenburg/readme-images/Spiekbrief narrator en keyboard controls.png" alt="Spiekbrief narrator en keyboard controls" width="300">
  <br>Voor nu is dit het lijstje, maar het wordt nog meer als ik ga oefenen met websites navigeren met alleen toetsenbord.<br>
  <u>Opdracht: wireframes en wireflows verbeteren van booking.com</u>
  <br> Om dark patterns te herkennen en weg te werken.
  <br>
  <img src="../Elize-WA-Paddenburg/readme-images/NS wireflow.jpg" alt="Wireflow booking.com, hoe het nu is." width="300">
  <br>Hoe het nu is (meest rechter schets is van mij)<br>
  <img src="../Elize-WA-Paddenburg/readme-images/NS wireflow verbetering.jpg" alt="Wireflow booking.com, verbetering" width="300">
  <br>Hoe wij het zouden verbeteren. (meest rechter schets is van mij)
    </details>

<details> 
<summary>01 dec Sprint 2</summary>
  **_1 December - Huiswerk_**
  <br><br>

<u>Voortgangsgesprek Sprint 1</u>
Feedback <br>
https://github.com/Elwianpa/Elize-WA-Paddenburg inleveren in plaats van normale link. <br>
Speech bubble idee:

- Border shape (chrome)
- Clip art (alles) <br>
  Vw element (responsive)
  <br><br>
  Onderwerp → alles moet over onderwerp gaan. Vormgeving.
  Zoey: light mode: lief, dark mode: rage, dingen kapot maken. Lettertype, kleur, alles aanpassen.
  Een pagina: coole interacties, meer details (je mag 1 pagina maken maar ook meer.)
  Goed op weg, maar er is wel wat werk aan de winkel.
  Plek om bronnen weer te geven op de website.
  <br><br>
  Door Sanne geschreven:
  Houd het bij één onderwerp - en diep dat uit (maak het geen algemene oppervlakkige website over elize).
  <br>
  Je ideeen over de vormgeving zijn interessanter dan wat er nu is
  kies voor een stijl en voer die overal door.
  Er zijn allemaal leuke css technieken om vreemde vormen te maken en effecten toe te passen --> laat je in je ideeen niet beperken --> vraag of en hoe iets kan voordat je je idee afzwakt.
  <br>
  Divs mogen wel wanneer de informatie niet belangrijk is voor de pagina. Styling dat niks betekent en wat je kan uitleggen.
  <br><br>

  <u>Practica mooi formulier maken</u>
  <br>
  <img src="../Elize-WA-Paddenburg/readme-images/Formulier maken.png" alt="Formulier op digital garden mooier gemaakt" width="300">
  <br><br>

<u>Gelezen en gekeken</u>
<br>
https://www.youtube.com/watch?v=9CEtqnPdWoI <br>
https://www.youtube.com/watch?v=2aZ8f-tRVIU <br>
https://www.uxdesigninstitute.com/blog/what-are-dark-patterns-in-ux/ <br>
https://www.nngroup.com/articles/deceptive-patterns/ <br>
Ik heb hiervan meegekregen dat het mogelijk is per ongeluk een dark pattern toe te passen door de prijs vergeten erin te zetten of bepaalde voorkeursopties al aan te hebben staan. Perongeluk de gebruikers erin te luizen omdat het niet goed te lezen is of verstopt staat. Bijvoorbeeld dat de cookies ook niet goed uitgelegd zijn en door de knop om alles aan te zetten, er heel erg uit te laten springen, zodat mensen het verwarren met de normale "opties opslaan knop".

</details>

<details>
<summary>30 nov sprint 2</summary>
<br>

**_30 November - Huiswerk_**
<br>
Sprint 2 Week 4
<br><br>
<u>Stand up</u>

- Ik heb nog geen feedback gehad vrijdag omdat ik ziek was. Ik zal er vandaag achteraan gaan!
- Standup: waar je tegenaan loopt, wat je nog moet doen en waar je hulp bij nodig hebt bespreken met medestudenten.
  <br>
  <u>Formulier gemaakt</u>
  <br>
  Gedaan met web3forms.com
  <br>
  <img src="../Elize-WA-Paddenburg/readme-images/Formulier op digital garden.png" alt="Formulier op digital garden" width="300">
  <br>
  <img src="../Elize-WA-Paddenburg/readme-images/Formulier werkt! Bewijs.png" alt="Formulier werkt" width="300">
  <br>
  <u>Cookie analyse</u>
  <br>
  <img src="../Elize-WA-Paddenburg/readme-images/Cookie consent analyse.jpg" alt="Cookie consent analuse" width="300">
  <br>
  <u>Hulpbronnen</u>
  <br>
  - https://web.dev/learn/html/semantic-html
  - https://www.w3schools.com/tags/ref_byfunc.asp
    <br><br>
    <u>Check out</u>
  - Wat zijn HTML landmark role elements? <br>
    Het zijn elementen die duidelijk maken wat voor informatie er op de website staat. Zoals header, main, sections, h1, h2, p. Zo weten mensen die niet goed kunnen zien ook beter wat een website inhoud. Anders hebben ze geen idee.
  - Wat zijn heading elementen en hoe horen deze 'genest' te worden?<br>
    Bovenaan de website en als je de CSS aanpast dan pas je alles aan. Je kan de elementen daarin niet apart positioneren. Het is ook bedoeld om meteen te kunnen zien waar de website over gaat.
  - Hoe ga jij met cookies om? Beschrijf jouw beweegredenen en of die zijn veranderd na het volgen van deze workshop.<br>
  Het is me wel opgevallen dat er heel veel gebeurt met je data en dat het vaak niet goed uitgelegd wordt. Voortaan wil ik meer de tijd nemen om door te nemen wat er met mijn data gebeurt en zo min mogelijk toestemming geven.
  <br><br>
  </details>

<details>
<summary>27 nov sprint 1</summary>
<br> 
**_27 November - Huiswerk_**
    <br>
    <u>Zelfevaluatie</u>
    <br>
    <img src="../Elize-WA-Paddenburg/readme-images/Zelfevaluatie formulier.jpg" alt="Zelfevaluatie 1" width="300">
    <br><br>
    <u>Retrospect 1</u>
    <br>
    <img src="../Elize-WA-Paddenburg/readme-images/Retrospect 1-2.jpg" alt="Retrospect 1-2" width="300">
    <br>
    <img src="../Elize-WA-Paddenburg/readme-images/Retrospect 3.jpg" alt="Retrospect 3" width="300">
    <br>
    <img src="../Elize-WA-Paddenburg/readme-images/Retrospect 4.jpg" alt="Retrospect 4" width="300">
    <br>
    <img src="../Elize-WA-Paddenburg/readme-images/Retrospect 5.jpg" alt="Retrospect 5" width="300">
    <br>

Wat belangrijke punten:

- Orienteren en begrijpen: Ik was helemaal nieuw met HTML en CSS dus ik heb de basis geleerd daarvan door de workshops. Je kan het terugzien in mijn pagina door bijvoorbeeld de dark/light mode en de speechbubble komt van de posters opdracht (2e practica CSS Fonts).
- Verbeelden en conceptualiseren: Ik had eerst het idee om een geillustreerde kamer te maken met allemaal games die je kan spelen. Dat was onrealistisch met de hoeveelheid tijd die we hebben en omdat ik nog een beginner ben.
- Prototypen en uitwerken: Ik liep wel eens tegen wat aan tijdens het werken. Dan zocht ik het op op WW3Schools. Bijvoorbeeld dat ik niet goed wist hoe ik de positie kon veranderen van de klipdas op mijn pagina. En voor moeilijkere dingen vroeg ik mijn broer (elektrotechniek), zoals dat mijn klipdas niet zichtbaar was op de website. Het moest op een andere manier erin gezet worden, daarnaast stond die in het verkeerde images mapje.
- Evalueren: De ontwerptheorie les heeft geholpen met een veel betere hierarchie en grid ontwerpen.
- Georganiseerd en professioneel: De werkdruk ligt veel hoger dan voorheen dus het is voor mij wel lastig. Ik moet mijn hele leven omgooien om dit te kunnen dragen.
- Persoonlijk en geengageerd: Je ziet mijn persoonlijke stijl terug door de kleur paars en retro schattig patroon. Daarnaast kan je veel over mij leren: favo games, muziek, kunst en dat ik klipdassen en katten leuk vind.
  <br><br>
  <u>Check out: verbeterplan </u>
  <br>
  Schets van betere hierarchie en grid toepassen op website.

<br><br>
Check out ontwerpprincipes:
<br><br>
Noem 3 Gestalt- of Design principes op en laat de ander uitleggen wat ze betekenen en doen.
<br> - symmetry, good figure, similarity, hierarhie, contrast, balans, scale etc. Symmetrie: gelijk aan beide kanten (spiegelbeeld). Hierarchie: wat belangrijker is, is groter of wordt de nadruk opgelegd met kleur/typografie etc. Contrast: laat een verschil zien tussen elementen.
<br>
Een grid biedt ruimte om te spelen (vrijheid), maar tegelijkertijd ook eenheid en structuur (vastigheid). Wat wordt hiermee bedoeld?
<br> - Vrijheid om te spelen hoe je items neerzet op de grid, kan ook meerdere kolommen zijn. Alles staat op de grid en zorgt voor balans/rust. Het is niet willekeurig geplaatst.
<br>
Welk principe neem je mee in een laatste iteratie van je eigen Garden?
<br> - Vooral hierarchie en grid. Door dat in mijn hoofd te houden terwijl ik schetste, ben ik op een veel beter ontwerp gekomen. Die 2 aspecten zijn ook bedoeld voor het hele plaatje. Het hele plaatje wordt zo overzichtelijker.
<br><br>
<u>Opdrachten 18-21 met ontwerptheorie schetsen</u>
<br>
<img src="../Elize-WA-Paddenburg/readme-images/Schets opdracht 18-19.jpg" alt="Schets opdracht 18-19" width="300">
<br>
<img src="../Elize-WA-Paddenburg/readme-images/Schets opdracht 20-21.jpg" alt="Schets opdracht 18-19" width="300">
<br>
Het was leuk om te doen. Door een ontwerpprincipe in mijn hoofd te komen ben ik op nieuwe ideeen gekomen die ik kan gebruiken om aanpassingen te maken aan mijn website. Vooral de "grid" tekenopdracht heeft me geholpen met inzien hoe ik het goed kan gebruiken. En als ik een grid gebruik is het ook makkelijker met placement en responsiveness. Het heeft goed geholpen! Nu zijn alle belangrijke aspecten ook groter en is het veel duidelijker wat mensen met mijn website horen te doen. De drie grote knoppen wil ik nu aan de zijkant zetten in een rij in plaats van aan de onderkant van de pagina bijvoorbeeld.
<br><br>
**_26 November - Huiswerk_**
<br> <br>
<u>HTML en CSS eerste pagina is af!</u>
<br>
Dit was moeilijk en koste veel tijd en energie. Ik heb vooral WW3 schools gebruikt als hulpmiddel. Alle afbeeldingen zijn van mij behalve de hyrax. De illustratie heb ik zelf gemaakt en dat is mijn kat.
<br> <br>
Light en dark mode:
<br> <img src="../Elize-WA-Paddenburg/readme-images/Light mode DG.png" alt="Light mode" width="300">
<br>
<img src="../Elize-WA-Paddenburg/readme-images/Dark mode DG.png" alt="Dark mode" width="300">
<br>
Responsiveness:
<br> <img src="../Elize-WA-Paddenburg/readme-images/Responsiveness.png" alt="Responsive" width="300">
<br>
Color scheme planning: <br> <img src="../Elize-WA-Paddenburg/readme-images/Planning color scheme.png" alt="Color scheme planning" width="300">
<br>
Schets: <br>
<img src="../Elize-WA-Paddenburg/readme-images/Schets V2.jpg" alt="Schets V2" width="300">
<br>

<br><br>

</details>

<details>
<summary>24 nov sprint 1</summary>
**_24 November - Huiswerk_**
<br><br>

<u>Schets V2</u>
<br>
Toen ik aan de slag ging met de uitwerking van V1, merkte ik dat het echt te veel zou zijn voor de komende weken. Daarom heb ik het iets simpeler gemaakt en weet ik beter hoe ik dit aan ga pakken met CSS. Nog steeds kan het ingewikkeld zijn, maar nu ligt de uitdaging iets boven mijn niveau, en niet te hoog.
Mijn idee is om allemaal bubbels klikbaar te maken en dat het gaat naar pagina's die gaan over mijn favoriete games, series, muziek etc. Dat is veel sneller te doen in plaats van te leren om 3 verschillende spellen te programmeren terwijl ik dat nog nooit gedaan heb.
<br>
<img src="../Elize-WA-Paddenburg/readme-images/Schets V2.jpg" alt="Schets V2" width="300">
<br><br>

<u>Everything images</u>
<br><br>
<img src="../Elize-WA-Paddenburg/readme-images/Oefening content images.png" alt="content images" width="400">
<br> Content images <br>
<img src="../Elize-WA-Paddenburg/readme-images/Oefening background images.png" alt="background images" width="300">
<br> Background images <br>
<img src="../Elize-WA-Paddenburg/readme-images/SVG spelen.png" alt="svg spelen" width="400">
<br> Svg probeersel
<br><br>

<u>Light en Dark mode oefeningen 1-3 + toepassing op digital garden</u>
<br><br>
<img src="../Elize-WA-Paddenburg/readme-images/Light en dark themes oefening 1.png" alt="Light en Dark thema 1" width="400">
<br> Oefening 1 <br>
<img src="../Elize-WA-Paddenburg/readme-images/Light en dark themes oefening 2.png" alt="Light en Dark thema 2" width="400">
<br> Oefening 2 <br>
<img src="../Elize-WA-Paddenburg/readme-images/Light en dark themes oefening 3.png" alt="Light en Dark thema 3" width="300">
<br> Oefening 3
<br><br>
Toepassing light en dark thema op digital garden
<br>
<img src="../Elize-WA-Paddenburg/readme-images/Toepassing dark theme op digital garden.png" alt="Light en Dark thema toepassing" width="300">
<br>

<u>Kleur en Gradients oefening 1,2</u>
<br><br>
<img src="../Elize-WA-Paddenburg/readme-images/Kleur en gradients oefening 1.png" alt="Kleur en gradients oefening 1" width="300">
<br> Oefening 1 <br>
<img src="../Elize-WA-Paddenburg/readme-images/Kleur en gradients oefening 2.png" alt="Kleur en gradients oefening 2" width="300">
<br> Oefening 2 <br>

Gelezen:
<br>

- https://www.nngroup.com/articles/principles-visual-design/
- https://www.uxpin.com/studio/blog/guide-design-consistency-best-practices-ui-ux-designers/
<br><br>
</details>
<details>
<summary>23 nov sprint 1</summary>
**_23 November - Huiswerk_** (MA W3)
<br><br>

<u>Bi-weekly geek 1</u>
<br>
Vanwege de OV staking ben ik niet fysiek aanwezig op school. Wel heb ik op tijd de artikelen gelezen:
https://www.theguardian.com/commentisfree/2025/oct/22/the-guardian-view-on-the-cloud-crash-an-outage-that-showed-who-really-runs-the-internet
<br>
https://www.theguardian.com/technology/2026/jan/29/internet-inventor-tim-berners-lee-interview-battle-soul-web
<br>
https://www.youtube.com/watch?v=eHp1l73ztB8
<br>

"Is internettoegang een mensenrecht?"
<br>
Als ik het zo lees, was het oorspronkelijk bedoeld om academische informatie sneller/makkelijker door te geven aan andere universiteiten. Vervolgens een neutrale plaats om informatie met elkaar te delen. Tim Bernes-Lee had het web uitgevonden met de intentie voor iedereen om te gebruiken om informatie te delen en dat het gratis zou zijn. Hij is niet tevreden met alle commerciele sites en social media die specifiek gemaakt zijn om verslavend te zijn en mensen mentale problemen te geven. Dus volgens hem zou het wel een mensenrecht zijn, dat iedereen het zou kunnen gebruiken.
<br> <br>
"Zijn overheden verantwoordelijk voor de betrouwbaarheid van het internet?"
<br>
Van hoe ik het gelezen heb, heb ik begrepen dat het onafhankelijke organisaties zijn die het internet "regelen", maar dat overheden wel regels opstellen voor het gebruik van internet. https://www.rijksoverheid.nl/themas/economie/internet-radio-en-telefonie/veilig-gebruik-internet . Eigenlijk pakt niemand de volledige verantwoordelijkheid, dan zouden overheden meer controle moeten krijgen over de bedrijven die ermee te maken hebben.
<br>
Met wat voor slechte gevolgen er allemaal komen van het internet/web, is mijn mening wel dat iemand wat moet doen. Overheden hebben de meeste macht, dus dan zou ik wel vinden dat als iemand het moet doen, zij het zouden zijn.
<br> <br>

<u>Opdracht 16, van column layout naar een responsive design</u>
<br>

- Wanneer is er een verandering van vormgeving/layout nodig? Waarom? Wat is er 'lelijk' of kan beter?
- Bespreek deze punten met elkaar en maak notities.
  <br>
  Ik loop nu nog een beetje achter dus ik kan niet exact mijn scherm verkleinen en vergroten. Wel heb ik het grid practicum gevolgd en weet ik wat ik zou doen. Daarnaast, wordt mijn website een klikbaar plaatje, daarom wordt het wel lastig, dan zou ik mijn illustratie responsive moeten maken. Dan moet ik 4 illustraties hebben (light groot, light klein, dark groot, dark klein). De volgende les zal ik dit nog even bespreken met de docent.
  <br> <br>
  <u>Opdracht 17, responsive voorbeelden zoeken</u>
  <br>
- https://twandeniet.com/ Deze portfoliowebsite vind ik echt enorm gaaf. Het ziet eruit als een spel en je kan op dingen klikken, scrollen om het werk te zien van de ontwerpen. Het idee van scrollen en door het raam heen gaan is ook heel cool. Het is erg "outside of the box".
  <br>
  <img src="../Elize-WA-Paddenburg/readme-images/Twan 1.png" alt="groot scherm" width="150">
  <img src="../Elize-WA-Paddenburg/readme-images/Twan 2.png" alt="klein scherm" width="150">
  <img src="../Elize-WA-Paddenburg/readme-images/Twan 3.png" alt="poppetje met meer info" width="150">
  <br>
  Ik had deze website gekozen omdat een illustratie zag en ik zelf ook met een illustratie ga werken. Hij heeft de illustratie ontworpen voor een klein scherm en in groot scherm is er meer ruimte omheen maar wel bijpassend. Daar kan ik ook naar kijken, dan hoef ik maar 2 illustraties te maken in plaats van 4. Hier lijkt het dat de kamer doortrekt dus misschien moet ik de achtergrond in CSS maken en dat de illustraties een transparante achtergrond hebben. Maar ik ga natuurlijk wel kijken in mijn tekenprogramma hoe de achtergrond eruit moet komen te zien.
  <br><br>
  <u>Check-out maandag</u>
  - Leg uit wanneer een website 'lelijk' wordt en geef voorbeelden wat je kan doen om deze 'lelijke' onderdelen te fixen?
    Er zijn veel manieren waarop een website lelijk kan zijn. Bijvoorbeeld als er nog geen enkele CSS of stijleditor gebruikt is. Of als de website niet voor klein/groot scherm gemaakt is. Dan is het juist op je telefoon lelijk of op je laptop lelijk omdat het daar dan niet voor gemaakt is.
- Vertel welke volgende stap je neemt om je website responsive te maken.
  <br> Ik ga mijn illustratie maken voor klein scherm zoals het voorbeeld: https://twandeniet.com/
- Kun je het ontwerp en de bouw van je eigen Garden (zo uit je hoofd) onderbouwen in Webby vocabulair?
  <br> Nog niet uit mijn hoofd maar wel als ik spiek:
  - Fluide/adaptief: Illustratie voor klein scherm maken en de achtergrond verbreden voor groot scherm.
    <br>
  - Interactief/dynamisch: Ik wil alle voorwerpen in de illustratie klikbaar maken: of ze gaan naar een spel of er komt een leuk geluidseffectje van de klipdas.
    <br>
  - Toegankelijk: Dit is heel belangrijk om erbij te houden terwijl ik het aan het vormgeven ben. Rekening houden met kleur/contrast/grote buttons.
    <br>
  - Volwassen: Tijd-realistisch? Ik ga niet iets te ingewikkelds ontwerpen. Bijvoorbeeld de dress up game is waarschijnlijk moeilijker om te maken omdat het een spel is. Dus dat laat ik voor het laatst.
    <br>
  - Expressief: Ik ga het practicum CSS animaties volgen dus op die manier kan ik kijken welke animaties erin zouden passen op een later stadium.
    <br>
  - Leuk/verassend: De illustratie en geluidseffecten zal het leuk/verassend maken.

<br><br>

</details>

<details>
<summary>22 nov sprint 1</summary>
**_22 November - Huiswerk_**
<br><br>

<u>HTML Opzet</u>
<img src="../Elize-WA-Paddenburg/readme-images/HTML Opzet.png" alt="HTML Opzet" width="200">
<img src="../Elize-WA-Paddenburg/readme-images/HTML Opzet code.png" alt="HTML Opzet Code" width="200">
<br>
Volgens feedback van Sanne:
<br>
<img src="../Elize-WA-Paddenburg/readme-images/Definitieve schets V1.1 (moet nog meer details bij).jpg" alt="schets bijna definitief" width="300">

<br><br>
<u>Mobile-first schetsen en mini-style guide</u>
<br>
<img src="../Elize-WA-Paddenburg/readme-images/Mobile schetsen.jpg" alt="mobile schetsen" width="500">
<img src="../Elize-WA-Paddenburg/readme-images/Definitieve schets V2.jpg" alt="definitieve schets v2" width="300">
<br><br>
Style guide
<br>
<img src="../Elize-WA-Paddenburg/readme-images/Style Guide.png" alt="Style guide" width="500">
<br><br>

<u>Check out (WO W2)</u>

- Leg uit waar het Visual Research in 3 stappen naartoe werkt.
  - Sfeerwoorden met algemene beelden opzoeken en kijken of het past bij het beeld wat je had. Op die manier heb ik gezien dat mijn woorden goed gekozen waren en kreeg ik een beter idee van de sfeer van mijn website.
- Vertel in 2 zinnen waar jouw Garden over gaat, en met welke content je dat gaat doen (beeld, tekst, sound, animatie enz).
  - Het gaat over de klipsdas. Ik ga een klikbare illustratie maken. Je kan op voorwerpen klikken en dan krijg je een minigame of geluid te horen.
- Vertel kort welk idee van de Crazy 8 je het liefst zou willen uitvoeren/ verder zou willen onderzoeken.
  - Het klikbare plaatje idee komt van de crazy8 en die is het algemene idee geworden. Ik had ook nog ideeen om minigames te maken. Zoals een dressup game of een dating sim maar dat komt allemaal later wel. Het zou heel leuk zijn als het allemaal kon.

<br> <br>

</details>

<details>
<summary>20 nov sprint 1</summary>
**_20 November - Huiswerk_** (VR W2)
<br><br>
Ik wil mijn Digital Garden laten gaan over Hyraxes en wil dat laten zien door feiten, illustraties en memes aan content te tonen.
Ik begin met een stukje eigen content over wat het punt is van mijn digital garden. Als het begin is gemaakt kan ik mijn Garden verder uitbreiden door nog meer memes, illustraties en interactieve elementen te maken.
<br> <br>

- Mijn onderwerp voor de Digital Garden is: Hyrax
- Mijn sfeer- of kernwoord(en) is/zijn: Informatief, grappig, leuk en speels.

<br> <br>

<strong>Standup 1 (sprint 1 W1)</strong>
<br>
<br>

- Wat heb je gedaan? Maandag kick-off van sprint 1, presentatie gemaakt. Woensdag kon ik er niet bij zijn vanwege persoonlijke omstandigheden.
- Waar loop je tegenaan? Nu niet meteen vragen omdat ik nog wat bij moet werken, daarna zal ik kijken of ik vragen heb. Sowieso noteer ik ze altijd in Trello in een apart vragenlijstje.
- Wat gaan we doen? Werk bijwerken om weer helemaal bij te zijn. Crazy8, schetsen maken.
  <br>
  <br>

<strong>Bespreken huiswerk, schetsen</strong>
<br> <br>

<img src="../Elize-WA-Paddenburg/readme-images/Snelle schets DG.jpg" alt="schets" width="300">
<br>
1. Zijn je schetsen Webby genoeg? Beoordeel o.b.v. het invulvel.
   Fluide/adaptief: Dat is duidelijker wanneer ik het geprogrammeerd heb. Voor nu zou ik denken dat het allebei kan (klein/groot scherm).
   <br>
   - Interactief/dynamisch: Ik heb nog geen interacties geschetst, maar ik heb wel als idee om een 'dress up game' erin te zetten als het kan en de klipdassen interactief te maken
     <br>
   - Toegankelijk: Dit is heel belangrijk om erbij te houden terwijl ik het aan het vormgeven ben. Rekening houden met kleur/contrast/grote buttons.
     <br>
   - Volwassen: Tijd-realistisch? Ik ga niet iets te ingewikkelds ontwerpen. Bijvoorbeeld de dress up game is waarschijnlijk moeilijker om te maken omdat het een spel is. Dus dat laat ik voor het laatst.
     <br>
   - Expressief: Ik ga het practicum CSS animaties volgen dus op die manier kan ik kijken welke animaties erin zouden passen op een later stadium.
     <br>
   - Leuk/verassend: Het lijkt me leuk om te maken! Misschien zou ik het op mijn portfolio zetten, maar ik zie het meer als een experiment dan een afgemaakt iets. Digital Gardens horen altijd te veranderen.
     <br>
   - Feedback: nadenken over kleuren voor dark en light mode, is het realistisch in de tijd? Maak versies voor grote en kleine schermen, pc en mobile.
     <br>

2. Je hebt je opzet in html gemaakt. Bespreek met elkaar hoe schermontwerp kunt opbouwen/realiseren in html en css.
   <br> Illustraties plaatsen met x,y-as, opzoeken hoe ik dat kan doen. Veel vlakken in mijn schetsen dus waarschijnlijk moet ik blokken gaan maken met de functie border radius.
3. Schrijf vragen of moeilijke onderdelen op en vraag advies aan een docent/student assistent.
   <br> Ik heb nog niet vragen omdat ik eerst nog bij moet werken, maar ik zal er zeker opletten.
4. Maak waar nodig een laatste iteratie, zodat het helder is wat je definitieve bouwplan is in htm/css.
   <br> Als ik een definitieve schets gemaakt heb dan zal ik het meer gedetailleerd en uitgebreid doen.

   <br> <br>

   <strong>Visual Research</strong>
   <br><br>
   <img src="../Elize-WA-Paddenburg/readme-images/Visual Research klas 201 - Elize.png" alt="Visual Research" width="100">
   <br><br>

<strong>Crazy8 en definitieve schets</strong>
<br>
<img src="../Elize-WA-Paddenburg/readme-images/Crazy8.jpg" alt="Crazy 8 schets" width="400">

<img src="../Elize-WA-Paddenburg/readme-images/Definitieve schets V1.1 (moet nog meer details bij).jpg" alt="schets bijna definitief" width="300">

<u> Feedback Diederik: </u>
<br>
Metafoor klopt niet: huisdier. Dat je vangt, date, omkleden, wat is het verhaal? Leuk dat je de gebruiker activeert om iets te doen. Nu is het een huisdier. Fake it till you make it. Dit zijn wel heel veel ideeën en het is misschien niet realistisch om allemaal te doen in 6 weken. Een logisch begin → Wat is een klipdas eerst? Vangen, datingapp → leer je hem kennen. De volgorde. About is flauw/saai → metaforen kan je meer mee. Dit is de navigatie. Misschien heb je de titel ook niet nodig. Wel leuke ideeen!
<br> <br>

<u> Feedback Sanne: </u>

- Je pakt CSS snel op!
- Leuk al die schetsen, lekker druk. Het zijn nu allemaal aparte schetsen maar het zou best leuk zijn als je website heel druk was met al die vakjes. Het doet me denken aan Verkade boeken.
- Schetsen voor telefoon/klein scherm maken, dan html schrijven, dan css.
- main, nav, ul, il, a etc.

<br> <br>

<strong>Practica Grid + Media querie</strong>
<br>
Aantekeningen:
<br>
<img src="../Elize-WA-Paddenburg/readme-images/Aantekeningen GRID en Media 1.jpg" alt="aantekeningen grids 1" width="300">
<img src="../Elize-WA-Paddenburg/readme-images/Aantekeningen GRID en Media 2.jpg" alt="aantekeningen grids 2" width="300">
<img src="../Elize-WA-Paddenburg/readme-images/Aantekeningen GRID en Media 3.jpg" alt="aantekeningen grids 3" width="300">
<img src="../Elize-WA-Paddenburg/readme-images/Aantekeningen GRID en Media 4.jpg" alt="aantekeningen grids 4" width="300">
<br><br>

Oefeningen 1-4:
<br>
<img src="../Elize-WA-Paddenburg/readme-images/Grids en Media queries oef 1.png" alt="aantekeningen grids 1" width="300">
<br> Oefening 1 <br>
<img src="../Elize-WA-Paddenburg/readme-images/Grids en Media queries oef 2.png" alt="aantekeningen grids 2" width="300">
<br> Oefening 2 <br>
<img src="../Elize-WA-Paddenburg/readme-images/Grids en Media queries oef 3.png" alt="aantekeningen grids 3" width="300">
<br> Oefening 3 <br>
<img src="../Elize-WA-Paddenburg/readme-images/Grids en Media queries oef 4.png" alt="aantekeningen grids 4" width="300">
<br> Oefening 4

<br> <br>

</details>

<details>
<summary>19 nov sprint 1</summary>
**_19 November - Huiswerk_**
<br>
<br>
<strong>Presentatie gemaakt</strong>
<br>
<img src="../Elize-WA-Paddenburg/readme-images/afbeeldingen presentatie screen.png" alt="Artikel aantekeningen 1" width="300">
<img src="../Elize-WA-Paddenburg/readme-images/links presentatie screen.png" alt="Artikel aantekeningen 1" width="300">
<img src="../Elize-WA-Paddenburg/readme-images/introtekst presentatie screen.png" alt="Artikel aantekeningen 1" width="300">
<br>

Belangrijkst: Ik heb nu een beter overzicht van mijn idee van de website. Het maken van moodboards/presentaties helpt altijd wel met meer ideeen krijgen of te verduidelijken. Hier kan ik mee aan de slag door schetsen te maken van de indeling van de websites en welke illustraties ik allemaal wil uitwerken.

<br>

</details>

<details>
<summary>16 nov sprint 1</summary>
**_16 November - Huiswerk_**
<br>
<br>
<strong>Standup 1 (sprint 1 W1)</strong>
<br>
<br>
Wat heb je gedaan? Code geleerd: HTML CSS → Interactie schetsen, CSS practica
Waar loop je tegenaan? Code ligt mij beter dan verwacht, het kost gewoon tijd om alles op te zoeken.
Wat gaan we doen? Een one pager coderen in de komende 2 weken (sprint 1)
<br>
<br>
<u>Opdracht 1</u>
<br>
<br>
We hebben allemaal in groepjes artikelen gelezen met de 'schematisch lezen' techniek. Mijn groepje en ik hebben 'Shawn-Wang Digital Garden Terms of Service gelezen.
Ik vond de methode interessant. Het omtoveren van de kopjes naar vragen, onderstrepen van moeilijke woorden en het notities maken aan de zijkant hebben mij flink geholpen om scherp te houden. Ook heb ik een samenvatting gemaakt van wat ik gelezen had. Ik vond het vooral interessant om te horen dat digital gardens een sub-cultuur zijn. Ik vind het een heel leuk concept en misschien wil ik het ook wel blijven gebruiken. Zelfexpressie vind ik heel belangrijk.
<br>
<img src="../Elize-WA-Paddenburg/readme-images/Artikel aantekeningen 1.jpg" alt="Artikel aantekeningen 1" width="250">
<img src="../Elize-WA-Paddenburg/readme-images/Artikel aantekeningen 2.jpg" alt="Artikel aantekeningen 1" width="250">

<br>
<br>
<u>Opdracht 2 - Verkenning van onderwerp</u>
<br>
<u>A: Rangschikken</u>
<br>
<br>
We hebben in groepjes meerdere websites bekeken van anderen in de invalshoek van bepaalde begrippen. Ik vond het heel leuk om andere mensen hun websites te bekijken omdat ze allemaal zo niche zijn. Het is alsof je een kijkje neemt in het brein van iemand anders en dat vond ik wel heel leuk om te zien. Je moet verder lezen om te begrijpen wat de andere persoon met hun website bedoelt, het houdt mijn hoofd wat scherper en is veel behapbaarder dan instagram.
<br>
Wij hebben de voorkeur gegeven aan een website die praktisch en expressief is omdat het beide kanten heeft. Minst webby hebben we gekozen voor: https://virtualvampirehaven.neocities.org/Links omdat die niet praktisch was. Als je er niet goed doorheen kan klikken dan heb je er niet veel aan. Het is een basisbehoefte van een website. Maar de expressieve kant was wel heel leuk en inspiratievol!
<br>
<img src="../Elize-WA-Paddenburg/readme-images/Werkvel 1 &apos;webby websites&apos;.jpg" alt="Werkvel 1 webby websites" width="250">
<img src="../Elize-WA-Paddenburg/readme-images/Werkvel 2 &apos;webby websites&apos;.jpg" alt="Werkvel 2 webby websites" width="250">

<br> <br>
<u>B: Eigen verkenning</u>
<br>
<br>
Mijn onderwerp wordt een dier: De klipdas. Ik vind dat dier geweldig omdat die schattig is, klein en in contrast dus enorm schreeuwt. Ook hebben ze vampiertandjes en zijn ze familie van olifanten ondanks dat ze zo klein en fluffy zijn.
<br>
Ik kies vooral voor de klipdas omdat het past bij de naam van de website: Elize-WA-Paddenburg.nl. De 'WA' zijn niet alleen mijn initialen maar ook het geluid wat ze maken. Daarom vind ik het heel toepasselijk. Ik vind woordgrapjes sowieso heel leuk.
<br> <br>
Ik heb een website gezien die heel netjes en praktisch was en ook een beetje saai: https://whimsical.club/4/ en eentje die heel expressief was maar niet praktisch: https://virtualvampirehaven.neocities.org/Links. Dan heb ik toch de voorkeur voor meer expressief, maar dan wil ik het zelf meer toegankelijk maken dan het voorbeeld. Het kan allebei. Ik hou erg van expressief, creatief en originaliteit.
<br> <br>
Content: Ik wil allerlei informatie delen over de klipdas. Ik heb zelf het dier ontdekt door memes/video's op het internet van dat die aan het schreeuwen is. Ik wil ook allemaal gekke dingen doen. Misschien dat je het dier kan aankleden in een dress up game en video's dat die schreeuwt. De achtergrond wil ik dat het allemaal tekst is met 'WAWA' erop, ook om te verwijzen naar de connectie van het geluid van het dier en de naam van de website. Informatief, grappig, leuk en speels.
<br>
Ik wil video's van anderen gebruiken en ik ga dat doen door te vermelden wie het gemaakt heeft en ernaar refereren. Voor de zekerheid zal ik even opzoeken wat ik wel en niet mag gebruiken.
<br> <br>
Ik wil de website heel interacties maken. Zoals die dress up game. Of dat er meerdere klipdassen op de website staan en dat je erop kan klikken en dan komt er een soundeffect van hun geschreeuw etc.
<br>
<br>
<b><i>Check-out</i></b>
<br>
<i>Leg uit wat een digital garden is en waarom dat anders is dan een reguliere website.</i>
<br>
Een digital garden is een eigen website waar je kan experimenteren met CSS en onderwerpen die jij interessant vind.
<br>
<i>Leg uit wat een website 'webby' maakt en welke websites jou het meeste inspireren.</i>
<br>
Als het voldoet aan de volgede begrippen: fluïde/adaptief, interactief/dynamisch, toegankelijkheid, volwassen, expressief en leuk/verassend
<br>
<i>Vertel waar jij mee aan de slag wilt gaan bij het maken van jouw eigen digital garden (let op: dit zijn jouw eerste ideeën, dit kan en mag veranderen in de loop van het programma.)</i>
<br>
Mijn website wil ik laten gaan over de klipdas: zie hierboven: 'Content: Ik wil allerlei informatie delen over de klipdas. Ik heb zelf het dier ontdekt door memes/video's op het internet van dat die aan het schreeuwen is. Ik wil ook allemaal gekke dingen doen. Misschien dat je het dier kan aankleden in een dress up game en video's dat die schreeuwt. De achtergrond wil ik dat het allemaal tekst is met 'WAWA' erop, ook om te verwijzen naar de connectie van het geluid van het dier en de naam van de website. Informatief, grappig, leuk en speels.
<br>
Ik wil video's van anderen gebruiken en ik ga dat doen door te vermelden wie het gemaakt heeft en ernaar refereren. Voor de zekerheid zal ik even opzoeken wat ik wel en niet mag gebruiken.
<br> <br>
Ik wil de website heel interacties maken. Zoals die dress up game. Of dat er meerdere klipdassen op de website staan en dat je erop kan klikken en dan komt er een soundeffect van hun geschreeuw etc.'
<br><br>

</details>

<details>
<summary>13 nov sprint 0</summary>
**_13 November - Huiswerk_**
<br>
Ik heb praktische CSS gevolgd en dit is hoe mijn website er nu uitziet.
<br>
<img src="../Elize-WA-Paddenburg/readme-images/Digital garden oefening CSS.png" alt="Oefening CSS" width="200">
<img src="../Elize-WA-Paddenburg/readme-images/Digital garden oefening CSS Code.png" alt="Oefening CSS code" width="300">
<br>
Het was leuk om CSS te leren. Het was net een puzzel. Ik zoek veel op, op https://www.w3schools.com/css/. Daar kan ik welke functie vinden en de uitleg.
<br>
<img src="../Elize-WA-Paddenburg/readme-images/oefening 1 CSS Dive.png" alt="Oefening CSS 1" width="300">
<img src="../Elize-WA-Paddenburg/readme-images/oefening 1 CSS Dive code.png" alt="Oefening CSS 1 code" width="150">
<br>
Oefening 1 CSS: Het was eerst even zoeken maar uiteindelijk heb ik wel gevonden welke dingen ik moest gebruiken. Met de tips van welke functies kon ik de functies steeds opzoeken en op die manier raden waar het voor gebruikt moet worden.
<br>
<img src="../Elize-WA-Paddenburg/readme-images/oefening 2 CSS Dive.png" alt="Oefening CSS 2" width="300">
<img src="../Elize-WA-Paddenburg/readme-images/oefening 2 CSS Dive code.png" alt="Oefening CSS 2 code" width="200">
<br>
Oefening 2 CSS: Zelfde methode gebruikt als bij oefening 2. Het werd steeds makkelijker en ik vond het ook leuk om te doen.
<br>
<img src="../Elize-WA-Paddenburg/readme-images/Oefening 3 CSS fonts.png" alt="Oefening CSS 3" width="400">
<img src="../Elize-WA-Paddenburg/readme-images/Oefening 3 CSS fonts code.png" alt="Oefening CSS 3 code" width="150">
<br>
Oefening 3 CSS: Deze was de lastigste oefening. Ik had 1 afbeelding gedaan van elke moeilijkheidsgraad. De laastste was inderdaad het moeilijkst, ik was er ook best lang mee bezig. Uiteindelijk is het me gelukt met de hints! Ik zou echt niet weten hoe ik het zou moeten doen zonder de hints van de functies. Waarschijnlijk zou ik het later wel kunnen herkennen wat voor soort functie er waarschijnlijk gebruikt is.
<br>
<img src="../Elize-WA-Paddenburg/readme-images/Oefening 4 CSS Transitions.png" alt="Oefening CSS 4 1" width="300">
<img src="../Elize-WA-Paddenburg/readme-images/Oefening 4 CSS Transitions 2.png" alt="Oefening CSS 4 2" width="300">
<img src="../Elize-WA-Paddenburg/readme-images/Oefening 4 CSS Transitions code.png" alt="Oefening CSS 4 code" width="200">
<br>
Dit was eigenlijk heel simpel om te doen. Ik zou dit ook makkelijk kunnen opzoeken op w3schools welke transities er zijn en kunnen toepassen op mijn digital garden.

_Conclusie_
CSS geleerd op verschillende manieren, ik vond het erg leuk om te doen en het viel me wel mee. Ik heb er vertrouwen in dat ik hiermee aan de slag kan.
<br>

</details>

<details>
<summary>11 nov sprint 0</summary>
**_11 November - Huiswerk_**
<br>
Practica interactie MMD en interacties/animaties schetsen gevolgd. Ik vond het erg leuk om te leren over de theorie van MMD. Heb ik zelf nog niet eerder gehad omdat ik van de HU kom. Het schetsen vond ik ook heel leuk. Ik heb nu een nieuwe invalshoek geleerd hoe ik naar schetsen kan kijken, namelijk: schetsen = denken. Door dit nieuwe inzicht ga ik het vaker gebruiken. Daarnaast teken ik graag, dus het gaat me best makkelijk af. Ik vind het leuk om te zien dat de schetsen er al professioneel uitzien.
<br>
<br>
**Schetsen (interacties/animaties) Practica**
<br>
Oefeningen met schetsen
<br>
<img width="329.2" height="237" alt="Rechte lijnen tekenen oefening" src="https://github.com/user-attachments/assets/abc0faae-c19a-47c5-8987-dca81ced1244" />
<img width="261.5" height="283.9" alt="Oefening teken life size telefoon zonder te spieken" src="https://github.com/user-attachments/assets/5adde48d-b524-4b63-aedf-874d36cf608f" />
<img width="334.3" height="229.3" alt="Vierkanten tekenen oefening" src="https://github.com/user-attachments/assets/ca003513-3b4e-4dd0-81e4-a1efbc18d887" />
<br>

Opdracht om bestaande apps te schetsen met de nieuwe techniek en materialen. Ik heb gekozen de mail app en wordle website (newyorktimes) te schetsen omdat ik die regelmatig gebruik.

<br>
<img width="185.8" height="267.5" alt="Schets email app" src="https://github.com/user-attachments/assets/3e8112d2-5857-42cc-995e-b73d26b444af" />
<img width="228" height="312.2" alt="Wordle website schets" src="https://github.com/user-attachments/assets/80c16067-352e-41bf-944a-8a242a3eccde" />
<br>
<br>
Deze schets hoort bij de interactie die ik ontworpen heb van het interactie practica. Dit is een visuele uitleg van hoe de interactie van het kiezen van ingredienten moet werken.
<br>
<img width="320.3" height="228.6" alt="Restaurant schets animatie" src="https://github.com/user-attachments/assets/443008df-5130-4e89-921b-6de0d13dafd1" />
<br>
<br>

**Interactie uitdaging Practica**

<br>
Ik heb gekozen om de interacties zo te maken dat je een overzicht hebt van alles wat je besteld hebt, anders heb je allemaal vakjes van ingredienten en zie je niet in een overzicht wat jij allemaal aangevinkt hebt.
<br>
<img width="268" height="376.5" alt="Wok to walk mockup" src="https://github.com/user-attachments/assets/23ac9fdc-cc52-4ce7-aa41-0ffe912d67aa" />
<img width="245.9" height="346.8" alt="schets restaurant 1" src="https://github.com/user-attachments/assets/4545eaa2-ce26-421b-ba3d-49c76a9e85b5" />
<img width="194.875" height="248.875" alt="schets restaurant 2" src="https://github.com/user-attachments/assets/3622f100-ff6c-474a-b666-290b4cc3b4b6" />
<br>
</details>

<details>
<summary>10 nov sprint 0</summary>
**_10 November - Huiswerk_**
<br>
CSS diner geoefend t/m lvl 14 en in Codepen een beginopzet gemaakt (Headers, paragraphs, images, blockquote) volgens de voorbereiding van CSS. Alles van de kick-off ook afgemaakt.
<br>
<img width="125" height="41.5" alt="Screenshot 2026-11-12 141118" src="https://github.com/user-attachments/assets/75105d0d-9f95-4d7b-a1d5-0bf7cf9f87ac" />
<br>
<img width="270" height="324" alt="afbeelding" src="https://github.com/user-attachments/assets/2600badf-14ef-4470-b57a-8709976ebd15" />
<br>
<img width="324" height="376" alt="Screenshot 2026-11-12 141221" src="https://github.com/user-attachments/assets/690cc89f-25be-48ba-89c5-ae1bbff639cb" />
<br>

</details>

<details>
<summary>9 nov sprint 0</summary>
**_9 November - kick off_**
<br>
<br>
Ik heb de instructies gevolgd op DLO van de Kick-off. Programmeren is bijna helemaal nieuw voor mij. Ik heb ongeveer 3 jaar geleden een beetje informatica gevolgd en een basis website kunnen maken met behulp van les. Maar daar is eigenlijk niks van overgebleven in mijn geheugen.
<br>
<br>
**Leg uit wat een source hosting platform is en voor welke jij gekozen hebt.**
<br>
<br>
Een source hosting platform is een platform waar mensen de source code van hun website op kunnen slaan. Ik heb gekozen voor Github, omdat deze aanbevolen was door de docenten. Omdat ik zelf weinig programmeerervaring heb, lijkt het mij handiger om de programma's te kiezen waar het meeste informatie overstaat op DLO.
<br>
<br>
**Vertel welke domeinnaam jij gekozen hebt en hoe je die hebt gekoppeld aan jouw pagina.**
<br>
<br>
Domeinnaam gemaakt: Elize-WA-Paddenburg --> eerste idee was: ElizeP-Digital-Garden. Wat ik heel schattig vond en daarom past het ook wel bij mij. Maar als ik ''WA'' kan gebruiken (wat ook mijn initialen zijn) dan kan ik refereren naar de klipdas. Omdat die dat geluid maakt. Dan kan ik mijn website daar over laten gaan en is het meteen aan mezelf gekoppeld. Ik heb mijn domeinnaam gemaakt op Github en ''gekocht'' op transip. Mijn editor is VSCodium, ook gekozen omdat het werd aanbevolen door de docenten.
<br>
<br>
**Beschrijf hoe je aanpassingen aan jouw pagina kunt maken en hoe je er voor zorgt dat die op het web gepubliceerd worden.**
<br>
<br>
Ik kan mijn pagina aanpassen in VSCodium en via Github opslaan. (Ik moet dit nog verder uitzoeken, maar dit is op dit moment mijn aanname).
<br>
<img width="283.5" height="320" alt="Screenshot 2026-11-12 141130" src="https://github.com/user-attachments/assets/ece5ec06-d0ca-4715-82b9-5bbc7d6ec2b0" />

</details>
