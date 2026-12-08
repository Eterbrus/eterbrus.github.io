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

Repot är publikt tills vidare (**tänk på det** 🦛). **Inga lösenord, privata saker** och ting eller sånt vi inte vill andra ska se. För stora videofiler och råmaterial kan vi använda separat lagring för - ex. 
- Dropbox
- Google Drive
... och länka direkt här 🙂
  
## När arkivet växer

- Ersätt exempelbilderna med dokumentation från respektive projekt.
- Lägg till namn på medverkande, samarbetspartner och fotografer när materialet kommer in.
- Ge kommande event en egen plats när programmet växer.

## Kontakt

För bokningar, utställningar, klubbkvällar och platsspecifika installationer, mejla [contact@eterbrus.com](mailto:contact@eterbrus.com).
