# Eterbrus

[![Webbplats och eventarkiv](https://img.shields.io/badge/WEBBPLATS-Eventarkiv-e8c86b?style=flat-square&labelColor=111114)](https://eterbrus.github.io)
[![Kontakt och bokning](https://img.shields.io/badge/KONTAKT-Bokning-c4b5fd?style=flat-square&labelColor=111114)](mailto:contact@eterbrus.com)

Eterbrus är ett experimentellt ljuskonstkollektiv som arbetar med projektion, laser och livevisuals. Vi kombinerar analog optik, modifierad hårdvara och egenbyggda verktyg för att undersöka vad ljus kan göra med ett rum. En vägg, ett tak eller ett tunt dis kan bli en del av verket.

## Webbplatsen

Här samlar vi event och installationer med datum, plats och bilddokumentation. Webbplatsen består av en enda fil, [`index.html`](index.html), med HTML, CSS och JavaScript. Öppna den direkt i webbläsaren för att förhandsgranska ändringar. GitHub Pages publicerar sajten från roten av `main`.

## Lägg till ett event eller en installation

Lägg till en post i `worksData` i `index.html`. Nyaste datum visas först. Den första bilden i `slides` blir projektets omslagsbild och hela bildspelet öppnas via **View documentation**.

```js
{
  title: "Eventets eller installationens namn",
  type: "Event",
  location: "Ort, SE",
  date: "YYYY-MM-DD",
  slides: [
    {
      src: "./media/projektnamn/omslag.webp",
      alt: "Kort beskrivning av vad bilden visar",
      caption: "Bildtext och eventuell fotokredit"
    }
  ]
}
```

Använd `"Installation"` för installationer. Lägg bildfilerna på sökvägarna du anger och inkludera minst en bild per post. Förhandsgranska projektkortet och bildspelet innan du publicerar. Bildrutorna i **Transmissions / Feed** uppdateras separat i `feedData`.

## Ett gemensamt arbetsarkiv

GitHub-repot kan också vara platsen där vi samlar det vi bygger och lär oss mellan eventen. Spara till exempel planering, riggskisser, tekniska anteckningar, bildfiler och skript som kan återanvändas vid nästa installation.

| Mapp | Vad vi kan lägga där |
| --- | --- |
| `docs/` | Praktisk information, riggskisser, checklistor och beslut. |
| `projects/` | Anteckningar, ritningar och lärdomar från enskilda event och installationer. |
| `media/` | Bilder för sajten, pressmaterial och uppgifter om vem som har tagit bilderna. |
| `scripts/` | Egna skript för exempelvis projektion, bildbearbetning och andra återkommande arbetsmoment. |

Skapa en mapp när det finns något att lägga i den. Börja gärna med en anteckning från senaste riggen eller ett skript någon redan använder. När materialet växer kan vi dela upp det per projekt och lägga till korta README-filer där det behövs. Skriv vad ett skript gör och hur det körs, så att nästa person kan använda det. Git-historiken hjälper oss att följa ändringar och hitta tidigare versioner.

Repot är publikt tills vidare (**tänk på det** 🦛). 

**Inga lösenord, privata saker** och ting eller sånt vi inte vill andra ska se. För stora videofiler och råmaterial kan vi använda separat lagring för - ex. 
- Dropbox
- Google Drive
... och länka direkt här 🙂
  
## När vi får igång projektet och det börjar växa

* **Säg ja till rätt gratisgig i början:** Välj spelningar och samarbeten där vi får fria händer, bra ljud/rum och chans att testa nya idéer – det ger både rutin och material som betalar sig senare.
* **Håll ihop paketet utåt:** Se till att vi har ett enkelt ställe att skicka folk till (en länk, en reel eller en kort PDF) så att arrangörer och kompisars kompisar direkt fattar vad vi gör och hur man bokar oss.
* **Bygg vidare på vårt eget nätverk:** Prata med DJs, arrangörer, ljudfolk och lokaler vi redan gillar. Många av de bästa bokningarna kommer via folk man redan hänger eller samarbetar med.
* **Testa och dela mellan gigen:** Vänta inte på det perfekta stora eventet – filma små experiment, shader-tester eller riggar i repan/studion och lägg ut. Det visar att vi är aktiva och väcker nyfikenhet hos rätt personer

## Kontakt

Bokningar, utställningar, klubbkvällar, installationer eller lösa idéer – mejla [contact@eterbrus.com](mailto:contact@eterbrus.com) eller skriv direkt till oss på sociala medier.

* **Sociala medier:** [Instagram](https://instagram.com/eterbrus) · [Vimeo / YouTube](https://vimeo.com)
* **Personlig kontakt:** [Namn] (`07X-XXX XX XX`) · [Namn] (`07X-XXX XX XX`)
