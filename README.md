# Morsie's Blends — landing page

A single-page brand site (`index.html`): inline CSS and vanilla JavaScript, no dependencies and no build step.

- **Fonts:** Poppins (headlines) and Baloo 2 (logo) are embedded as base64. Fraunces (serif accents) and Inter (body) are self-hosted in `fonts/`.
- **Images:** product sheets load from the images.higgs.ai proxy. Photos go in `images/`; see [IMAGES.md](IMAGES.md) for the list. Missing photos show a labelled placeholder.
- **Run locally:** serve the folder (for example `npx serve .` or `python3 -m http.server`). Opening the file directly blocks the self-hosted fonts.
- **Deploy:** connect the repo to Netlify. `netlify.toml` publishes the repo root with no build command.

Sections: hero flavour slider, promise, flavour line-up, process, numbers, story, gallery, press, planet, stockists, newsletter and contact, footer. Every animation respects `prefers-reduced-motion`.

Morsie's Blends, its story, press quotes, addresses and contacts are invented placeholder copy.
