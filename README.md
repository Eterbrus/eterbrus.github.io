# Eterbrus

Eterbrus is an experimental light art collective working with projection, lasers and live visuals. We build with analog optics, modified hardware and custom tools to see how light changes the way a room feels. A wall, a ceiling or a sliver of haze can become part of the work.

[Website and event archive](https://eterbrus.github.io)

## This repository

The website is a public record of Eterbrus events and installations. It brings together dates, locations and visual documentation, with space for upcoming appearances.

The site lives in [`index.html`](index.html), which contains the HTML, CSS and JavaScript. Open the file in a browser to preview changes locally. GitHub Pages serves the site from the root of `main`.

## Add an event or installation

In `index.html`, add an entry to `worksData`. The site sorts entries by date, newest first. The first image in `slides` is the project cover, and all images are available under **View documentation**.

```js
{
  title: "Event or installation name",
  type: "Event",
  location: "Town, SE",
  date: "YYYY-MM-DD",
  slides: [
    {
      src: "./media/project-name/cover.webp",
      alt: "Short description of what is visible in the image",
      caption: "Image caption and credit where applicable"
    }
  ]
}
```

Use `"Installation"` for installations. Add the image files at the paths you reference and include at least one slide per entry. Preview the card and open its documentation before committing. The **Transmissions / Feed** grid is maintained separately in `feedData`.

## As the archive grows

- Replace the bundled example visuals with documentation from each project.
- Add artist, collaborator and photographer credits as documentation comes in.
- Separate upcoming appearances from past work when the programme needs its own space.

## Contact

For bookings, exhibitions, club nights and site-specific installations, email [contact@eterbrus.com](mailto:contact@eterbrus.com).
