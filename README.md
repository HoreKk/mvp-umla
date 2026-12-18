# UMLA

A one-page tribute site for **_UMLA_ (Une main lave l'autre)**, Alpha Wann's 2018 album. It's an animation study: I wanted to see how far I could push a scroll-driven, magazine-style layout with GSAP in about a week.

**[Live demo →](https://mvp-umla.vercel.app)** (best on desktop)

## What's in it

- **Intro sequence**: a blurred-cover loading screen that hands off to the hero, where the title types itself out and the artist cut-out slides in, all on one GSAP timeline.
- **Smooth scrolling and pinned sections**: a custom smooth scroller built on `ScrollTrigger.scrollerProxy`, with each full-screen section pinned while you scroll.
- **A navbar that follows the page**: the logo and links change color for each section so they stay readable on every background.
- **Tracklist section**: the album's tracklist set as an editorial layout on a 12-column grid.
- **Lyric cards**: a horizontal snap carousel of quotes linked to the music videos, with a `mix-blend-difference` title layered over the images.

## Stack

[Astro](https://astro.build) · [GSAP](https://gsap.com) (ScrollTrigger, TextPlugin) · [Tailwind CSS](https://tailwindcss.com) · TypeScript

## Run it

```sh
npm install
npm run dev     # http://localhost:4321
npm run build   # static output in dist/
```

## Notes

- This is a fan project with no affiliation to Alpha Wann or Don Dada Records. The album artwork and photos belong to their owners.
- The smooth-scroll helper in `src/scripts/gsapSmoothScroller.ts` is adapted from GreenSock's community `smoothScroll()` helper.
- Fonts are open source (SIL OFL 1.1) and self-hosted through [Fontsource](https://fontsource.org): Archivo, Oswald and Anton.
