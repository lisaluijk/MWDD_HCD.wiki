# MWDD_HCD – Processverslag

<details>
<summary>Leerdoelen</summary>

## Leerdoelen

### Leerdoel 1 – CSS-animaties en micro-animaties
Ik wil mij verder ontwikkelen in het maken van CSS-animaties, met een specifieke focus op het ontwerpen en ontwikkelen van micro-animaties. Ik wil hierin actief oefenen en experimenteren.

Ik kies dit leerdoel omdat ik hier veel interesse in heb. Micro-animaties kunnen daarnaast bijdragen aan duidelijkere interfaces en een betere user experience, bijvoorbeeld door heldere feedback en feedforward te geven.

### Leerdoel 2 – Tooling, code-architectuur en efficiëntie
Ik wil beter worden in het gebruik van tooling en het opzetten van een nette, overzichtelijke code-architectuur. Concreet wil ik mij verdiepen in Emmet en andere shortcuts, zodat ik sneller en efficiënter kan coderen.

Daarnaast wil ik functionele decompositie consequenter toepassen. Ik wil werken met een duidelijke mappenstructuur, consistente syntax, camelCase en vaste naamgeving voor variabelen en functies.

Ik werk aan dit leerdoel omdat deze werkwijze mij op de lange termijn tijd kan besparen. Daarnaast maakt het mijn code professioneler en overzichtelijker. Door dit nu al bewust toe te passen, wil ik er een vaste gewoonte van maken.

### Leerdoel 3 – Itereren binnen het ontwerpproces
Ik wil mij verbeteren in het itereren binnen het ontwerpproces. Als perfectionist heb ik de neiging om een concept te ver uit te werken voordat ik naar de volgende stap ga. Ik wil leren om een concept meer als uitgangspunt te zien en het later bij te schaven op basis van feedback en nieuwe inzichten.

Ik werk hieraan om mijn time management te verbeteren. Door perfectionisme krijg ik niet altijd alles af. Daarnaast wil ik voorkomen dat ik mij te vroeg vastzet in één concept, zodat ik ruimte houd om te experimenteren en verschillende iteraties te verkennen.

</details>

# Human Centered Design

## Check-outs

<details>
<summary>Dag 1</summary>

### Maandag 30 maart | Check-out met Dylan

#### Wat heb ik vandaag gedaan?
- **09:30–10:45** — Kick-off van de opdracht.
- **11:00–11:15** — Opdracht doorgenomen.
- **11:15–12:00** — Basis opgezet: repository, README en planning met tijdsinschatting.
- **12:00–12:30** — Deskresearch gedaan naar hoe dove en slechthorende mensen films kijken.
- **12:30–13:45** — Pauze.
- **13:45–14:30** — Concepten verder uitgewerkt en uitgeschreven.
- **14:30–15:00** — Overleg en check met Vasilis.
- **15:00–15:30** — Weekly Geek voorbereid.
- **15:30–16:00** — Begonnen met de basiscode.
- **16:00–16:15** — Daily check-out.

#### Gebruikte bronnen
- [Scriptie van Vasilis](https://exclusive-design.vasilis.nl/)
- [Ervaring van een dove persoon bij films](https://www.startasl.com/deaf-people-at-the-movies/)
- [Reddit-discussie over tv kijken met ondertiteling](https://www.reddit.com/r/deaf/comments/1746k4j/is_watching_tv_or_movies_with_captions_actually/)
- [Blog van Darice](https://darice.org/about/)
- [Horrortrailer: *Weapons*](https://www.youtube.com/watch?v=OpThntO9ixc)
- [Horrortrailer: *Bring Her Back*](https://www.youtube.com/watch?v=1I15ttCedfY)
- [Horrortrailer: *Good Boy*](https://www.youtube.com/watch?v=VFqG99KuPV8)
- [Horrortrailer: *Smile*](https://www.youtube.com/watch?v=0HY6QFlBzUY)

#### Resultaten uit deskresearch
Voor ik begon met ontwerpen heb ik mij verdiept in de ervaringen van dove en slechthorende mensen. Dit sluit aan bij een belangrijk uitgangspunt uit de kick-off: *"You are not the user."* Ik heb artikelen en een forumdiscussie bekeken. Ook heb ik zelf horrortrailers met en zonder geluid bekeken om te ervaren welke informatie zonder audio verloren gaat.

**Belangrijkste bevindingen:**
- Ondertiteling werkt alleen goed als de kwaliteit hoog is, al is beperkte ondertiteling beter dan geen ondertiteling.
- Humor en intonatie zijn lastig volledig tekstueel over te brengen.
- Captions kunnen onbedoeld spoilers bevatten, wat de kijkervaring kan verstoren.
- Voorkeuren verschillen per persoon: iemand gaf bijvoorbeeld aan jumpscares juist liever te vermijden.
- Hardcoded captions zijn minder prettig; instellingen om ondertiteling aan te passen zijn daarom waardevol.
- Zonder geluid is het lastig om dialoog, achtergrondgeluid en andere auditieve lagen van elkaar te onderscheiden.
- In horror is audio vaak bepalend voor de spanningsopbouw. Zonder geluid kwam het omslagpunt in de trailers minder duidelijk over.
- Darice kijkt onder andere graag sitcoms, wat relevant kan zijn voor het onderzoeken van humor en intonatie.

#### Conceptideeën

**1. Effectenversterker / -vertaler**
Een website waarin een film of serie wordt afgespeeld. De video is iets verkleind, zodat er ruimte ontstaat rondom het beeld. In die ruimte kunnen visuele effecten en kleuren de ambiance van de audio versterken en de sfeer beter overbrengen.

Bij een horrorfilm kan bijvoorbeeld veel van de sfeer in audio zitten. De effecten zouden deze informatie kunnen vertalen naar een visuele laag.

Mogelijke effecten:
- Spanning: een subtiel knipperend effect.
- Sfeer en stemming: kleurgebruik of kleurverloop.
- Achtergrondgeluid: korte woorden of visuele signalen.
- Een plotselinge omslag: een filter- of overgangseffect.

Daarnaast kan er een pagina komen waarop makers of een community timestamps aan effecten kunnen koppelen. Dit zou bijvoorbeeld door filmproducenten zelf of door een community kunnen worden ingevuld.

**2. Subtitles customizer**
Een instellingenmenu waarmee gebruikers ondertiteling kunnen personaliseren, bijvoorbeeld via kleur, positionering, het tonen van ambiance of alleen dialoog en het wel of niet tonen van mogelijke spoilers.

**3. Humor en intonatie visualiseren**
Humor en intonatie zijn lastig in tekst te vatten, zeker bij sitcoms. Een mogelijke richting is een subtiele visuele overlay die deze informatie ondersteunt. Dit concept was op dit moment nog niet concreet uitgewerkt.

Na overleg met Vasilis bleek dat de richtingen interessant en haalbaar waren. Ik neigde op dat moment naar de effectenversterker, maar wilde de gebruikerstest van de volgende dag eerst meenemen.

#### Wat heb ik geleerd?
- Wat voor mij vanzelfsprekend is, is dat niet automatisch voor anderen.
- Muziek en geluid spelen een grote rol in de sfeer van horrorfilms.
- Zonder geluid kan belangrijke context verloren gaan.

#### Wat ga ik de volgende keer doen?
- De testresultaten en bevindingen doornemen en het concept daarop toespitsen.
- Het prototype verder uitwerken.

#### Kleine reflectie van vandaag
Ik moest weer even inkomen en merkte dat ik overweldigd was door de omvang van de opdracht en de beperkte tijd. Dat gaf stress. Ik was ook afgeleid door kleine dingen en merkte dat ik het lastig vind om te beginnen wanneer ik naar mijn gevoel nog niet genoeg context heb. Door de korte doorlooptijd moet ik leren om daar sneller doorheen te stappen en eerder te gaan maken en testen.

</details>

<details>
<summary>Dag 2</summary>

### Dinsdag 31 maart | Check-out met Maja

#### Wat heb ik vandaag gedaan?
- **09:30–10:00** — Weekly Geek.
- **10:00–10:30** — Opstelling voor de test met Rafi en Mats klaargezet.
- **10:30–11:00** — Laatste voorbereidingen voor de test.
- **11:00–12:15** — Test uitgevoerd met Darice.
- **12:30–14:00** — Pauze.
- **14:00–14:15** — Enkele werkzaamheden voor werk afgerond.
- **14:15–14:30** — README bijgewerkt.
- **14:30–15:00** — Bevindingen van de test uitgewerkt.
- **15:00–15:15** — Concept verder uitgewerkt.
- **15:15–15:46** — LinkedIn Games gespeeld.
- **15:46** — Check-out met Maja.

#### Vragen voor de test met Darice
- Welke aannames van anderen over u vindt u vervelend?
- Hoe bent u op deze opdracht gekomen?
- Welke films of series kijkt u graag?
- Kijkt u vooral naar captions, lipleest u of gebruikt u een combinatie daarvan?
- Leest u sneller dan mensen die niet doof zijn?
- Wat doet u graag in uw vrije tijd?
- Gaat u nog naar de bioscoop of kijkt u liever thuis?
- Hoe kijkt of luistert u nu naar podcasts?
- U heeft aangegeven dat u sitcoms soms op de achtergrond aan heeft staan. Hoe volgt u die dan?
- Welke context mist u het meest?
- Is het lastig om narrator, achtergrondgeluid en voorgronddialoog van elkaar te onderscheiden?
- Mist u soms grappen in sitcoms, of kunt u die uit context, liplezen en ondertiteling halen?
- U noemde geel en zwart: is dat een bestaande standaard voor captions?

#### Bevindingen uit de gebruikerstest
Ik heb tijdens de gesprekken aantekeningen gemaakt en deze samengevat. Mijn eigen test heb ik opgenomen. Vanwege de beschikbare tijd heb ik deze opname nog niet volledig teruggekeken; de focus lag daarna op het uitwerken van het prototype.

**Belangrijkste bevindingen:**
- Goed contrast bij captions is belangrijk, omdat lezen dan minder energie kost.
- Bestaande standaarden voor captions zijn waardevol. Sterk afwijken kan onnatuurlijk aanvoelen.
- De naam van de spreker tonen is prettig.
- Het tonen van tone of voice kan nuttig zijn, maar hoeft niet altijd. Lichaamstaal is vaak al leesbaar; extra informatie is vooral waardevol wanneer iemand niet in beeld is.
- Ontwerpen moeten voldoende context bieden: welke informatie mist iemand die geen geluid hoort?
- Een beeld of foto helpt om een beter mentaal beeld te vormen.
- Toegankelijkheidsinstellingen en persoonlijke voorkeuren zijn belangrijk.
- Leessnelheid en spreeksnelheid lopen niet altijd gelijk. Bij snelle dialogen kan het lastig zijn om bij te houden wie wat zegt.
- Interacties moeten organisch aanvoelen en weinig uitleg nodig hebben. Een smiley is bijvoorbeeld universeler te begrijpen dan alleen een kleur.
- Door ontbrekende audio moet de gebruiker soms veel aannames doen.
- Captions bij video en transcripties vragen om verschillende oplossingen: een transcript lees je in je eigen tempo.
- Een equalizer als indicatie van stemvolume kan prettig zijn, mits de betekenis direct duidelijk is.
- De Nederlandse ondertiteling van *The Hunt* is een relevant voorbeeld van goede uitvoering.
- Voeg alleen informatie toe die echt ontbreekt. Lichaamstaal is vaak zichtbaar; de sfeer van muziek is lastiger te vangen.
- Soms zijn songteksten belangrijker dan beat of sfeer. Dan is het waardevol als die tekst terugkomt.
- Sans-serif- of monospace-lettertypen lezen prettiger; serif wordt eerder geassocieerd met artikelen.
- Darice omschrijft zichzelf als minimalistisch. Het ontwerp moet daarom niet afleiden.

#### Conceptontwikkeling en afwegingen
Ik wil vasthouden aan het doel om meer context toe te voegen die Darice nu kan missen doordat zij geen audio meekrijgt. Op basis van de test verander ik wel de richting van het concept.

Ik kies niet voor horror, omdat Darice daar niet veel interesse in heeft. Sitcoms zijn wel relevant voor haar, maar bij dit genre is tone of voice vaak al deels af te leiden uit lichaamstaal. Ik wil daarom een film kiezen waarin sound effects en soundtrack een grotere rol spelen. Darice noemde zelf *Interstellar* als voorbeeld. Omdat die film al eerder als project is gebruikt, wil ik een vergelijkbare film zoeken.

Ik pas het concept daarnaast minimalistisch aan. De oplossing moet de kijkervaring versterken, niet afleiden, en niet alleen toepasbaar zijn op één film.

Mijn focus ligt voorlopig op twee elementen:
1. Achtergrondmuziek.
2. Stemvolume.

Ik begin met het visualiseren van achtergrondmuziek en onderzoek later of stemvolume kan worden toegevoegd.

#### Feedback en technische richting
- Door de beperkte tijd is een grote iteratie niet realistisch. De focus moet liggen op een haalbare, werkende uitwerking.
- Voor hoge tonen kan ik een class toevoegen en verwijderen op basis van de audioanalyse.
- Een andere optie is om opgevangen waarden in CSS custom properties te plaatsen, zodat CSS deze kan gebruiken voor visuele effecten.

#### Gebruikte bronnen
- Nog aan te vullen.

#### Wat heb ik geleerd?
- Het is belangrijk om alleen context toe te voegen die de gebruiker daadwerkelijk mist.
- Personalisatie, contrast en herkenbare captionconventies zijn essentieel voor toegankelijkheid.
- Minimalisme is niet alleen een visuele voorkeur, maar helpt ook om cognitieve belasting te beperken.
- De inzichten uit een gebruikerstest kunnen een concept inhoudelijk bijsturen.

#### Wat ga ik de volgende keer doen?
- Onderzoeken hoe de Web Audio API, en specifiek audioanalyse, kan worden ingezet.
- Een eerste prototype maken voor het visualiseren van achtergrondmuziek.
- Bepalen welke film of scène geschikt is voor de uitwerking.

#### Kleine reflectie van vandaag
De gebruikerstest gaf mij concretere richting. Mijn eerste concept was breed en bevatte veel mogelijke effecten. Door de feedback is duidelijker geworden dat de oplossing terughoudend, begrijpelijk en aanpasbaar moet zijn. Door de beperkte tijd moet ik nu keuzes maken en focussen op een klein, werkend onderdeel in plaats van alle ideeën tegelijk uitwerken.

</details>

<details>
<summary>Vervolgwerkzaamheden</summary>

### Zondag 12 april | Audioanalyse leren toepassen

#### Wat heb ik gedaan?
- **19:15** — Tutorial over audioanalyse gevolgd.
- De tutorial gevolgd tot **40:30**.

#### Wat heb ik geleerd?
- De Web Audio API kan gebruikt worden om audiogegevens uit te lezen en als input voor visuele effecten te gebruiken.

#### Wat ga ik de volgende keer doen?
- De tutorial vervolgen en de technieken toepassen in het prototype.

---

### Donderdag 16 april | Prototype bouwen en debuggen

#### Wat heb ik gedaan?
- **11:30** — Verder gegaan met de tutorial.
- **12:30** — Bugs onderzocht en gedebugd.
- **13:00** — De bug opgelost.
- **14:50** — De code verder doorgenomen om de werking beter te begrijpen.

#### Gebruikte bronnen
- [MDN: AnalyserNode.getByteFrequencyData()](https://developer.mozilla.org/en-US/docs/Web/API/AnalyserNode/getByteFrequencyData)
- [YouTube-tutorial over audioanalyse](https://www.youtube.com/watch?v=AQggCuH4QkM&t=708s)

#### Wat heb ik geleerd?
- Met `AnalyserNode.getByteFrequencyData()` kunnen frequentiewaarden uit audio worden uitgelezen.
- Het oplossen van een bug is niet alleen een technische stap; door daarna de code opnieuw door te nemen, begrijp ik beter waarom de oplossing werkt.

#### Wat ga ik de volgende keer doen?
- Audioanalyse koppelen aan het videoprototype.
- De visuele vertaling van de audiowaarden verder uitwerken.

---

### Werkdag zonder vastgelegde datum | Video, lagen en ondertiteling

#### Wat heb ik gedaan?
- **09:30** — Uitleg van Vasilis over Exclusive Design Principles.
- **10:30** — Verder gewerkt aan het project en geprobeerd de audioanalyse met video te combineren.
- **12:00** — Pauze.
- **13:15** — Z-index-probleem met het canvas opgelost.
- **14:30** — Ondertiteling aangepast.
- **14:50** — Bugs opgelost.
- **15:30** — Na het oplossen van bugs begonnen met verbeteren van de uitwerking.

#### Wat heb ik geleerd?
- De laagvolgorde van video, canvas en ondertiteling moet bewust worden ingericht om alle informatie leesbaar en zichtbaar te houden.
- Eerst technische problemen oplossen maakt het mogelijk om daarna gerichter aan de ervaring en afwerking te werken.

#### Wat ga ik de volgende keer doen?
- De werking van de visualisatie verfijnen.
- Controleren of de ondertiteling en visuele feedback elkaar niet verstoren.

---

### Dinsdag 21 april | Visuele vertaling verfijnen

#### Wat heb ik gedaan?
- **10:00–11:00** — Een kleurverloop gemaakt op basis van de kleuren van de visualisatie.

#### Gebruikte bron
- [MDN: CanvasRenderingContext2D.createLinearGradient()](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/createLinearGradient)

#### Wat heb ik geleerd?
- Met `CanvasRenderingContext2D.createLinearGradient()` kan ik een lineair kleurverloop maken in het canvas.
- Kleur kan worden gebruikt om de audio-visuele feedback te versterken, mits deze subtiel genoeg blijft en niet afleidt van de video of captions.

#### Wat ga ik de volgende keer doen?
- Het kleurverloop testen binnen de volledige video-ervaring.
- Beoordelen of de visualisatie voldoende context geeft zonder de gebruiker te overprikkelen.

</details>

## Weekly check-out | Week 1

### Leerdoel 1 – CSS-animaties en micro-animaties
Ik heb in deze week de eerste richting bepaald voor visuele feedback die audio-informatie kan ondersteunen. Mijn concept verschoof van brede, opvallende effecten naar een minimalistische visualisatie die de kijkervaring versterkt. De komende periode wil ik dit verder concretiseren in subtiele CSS-animaties en canvas-effecten.

### Leerdoel 2 – Tooling, code-architectuur en efficiëntie
Ik heb aan het begin van het project de repository, README en planning opgezet. Later ben ik mij gaan verdiepen in audioanalyse met de Web Audio API. Bij het debuggen en opnieuw doornemen van de code heb ik gewerkt aan beter begrip van de technische opbouw. Ik wil de code verder structureren, zodat audioanalyse, video, canvas en captions overzichtelijk van elkaar gescheiden blijven.

### Leerdoel 3 – Itereren binnen het ontwerpproces
De gebruikerstest met Darice heeft mijn eerste concept bijgestuurd. In plaats van veel verschillende effecten tegelijk te willen toevoegen, focus ik nu op een kleiner en haalbaarder onderdeel: het visualiseren van achtergrondmuziek en mogelijk stemvolume. Dit helpt mij om minder lang in een eerste idee te blijven hangen en sneller keuzes te maken op basis van feedback.

### Feedback uit het voortgangsgesprek
- De beschikbare tijd vraagt om een haalbare scope; een grote iteratie is niet realistisch.
- Voor het visualiseren van hoge tonen kan ik classes gebruiken die vooraf in CSS zijn gedefinieerd.
- Als alternatief kan ik audiowaarden opslaan in CSS custom properties en deze gebruiken voor visuele effecten.

### Wat wil ik de volgende week doen?
- De audioanalyse verder koppelen aan het videoprototype.
- De visualisatie van achtergrondmuziek verfijnen met kleur, beweging en contrast.
- Onderzoeken of stemvolume op een begrijpelijke, minimalistische manier kan worden toegevoegd.
- Controleren of de visualisatie voldoende context biedt zonder captions, video of lichaamstaal te verstoren.
- De code en documentatie verder opschonen en structureren.
