# Adonis Medrocillo · Portfolio

![Preview of the portfolio site](public/og-image.jpg)

**Live site:** [adonismedrocillo.netlify.app](https://adonismedrocillo.netlify.app)

My personal portfolio as a web developer. I spent 5+ years in customer support, so I build websites around the questions real customers ask. This site tells that story as you scroll.

## What happens on the page

- **Hero:** a satin-metal orb that follows your mouse on desktop
- **The question:** the orb follows you into the next section, swells, and bursts with a physics-based explosion (flash, shockwave, particles with drag)
- **The work:** a 3D carousel of real client projects appears from the particles
- **The person:** the carousel folds into a planet with a rotating Saturn ring, then my photo fades in on the About section
- **Fully reversible:** scroll back up and everything rewinds

## Built with

- [Astro](https://astro.build) (static output, zero framework JavaScript)
- Vanilla JavaScript and Canvas 2D for the scroll story and explosion
- CSS 3D transforms for the carousel and ring
- Fraunces (self-hosted via Fontsource) with the system font for body text
- Netlify for hosting and form handling
- Cal.com for booking calls

## Performance and accessibility

PageSpeed Insights (December 2026):

| | Performance | Accessibility | Best Practices | SEO |
|---|---|---|---|---|
| Desktop | 100 | 100 | 100 | 100 |
| Mobile | 99 | 100 | 100 | 100 |

- Respects `prefers-reduced-motion`: animations turn off and all content shows as a normal page
- Lighter effects on phones (fewer particles, no blur)
- Images are optimized to WebP by Astro

## Project structure

```text
src/
  assets/          Photo and project screenshots
  components/
    Nav.astro        Glass navigation with mobile progress bar
    Hero.astro       Headline and intro
    WorkStory.astro  Blob, explosion, carousel, planet, and captions
    About.astro      About section and planet slot
    Contact.astro    Contact form, booking, email, and footer
  pages/
    index.astro      Home page
    privacy.astro    Privacy policy
    thanks.astro     Form confirmation
    404.astro        Not found page
  styles/
    global.css       Colors, fonts, buttons, and glass styles
public/
  _headers           Security headers for Netlify
```

## Run it locally

```bash
npm install
npm run dev
```

Then open `http://localhost:4321`.

## Contact

- Website: [adonismedrocillo.netlify.app](https://adonismedrocillo.netlify.app)
- LinkedIn: [linkedin.com/in/adonismedrocillo](https://www.linkedin.com/in/adonismedrocillo)

The client work shown on the site is used with permission. All trademarks belong to their respective owners.