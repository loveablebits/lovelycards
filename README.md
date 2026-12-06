# lovely.cards

The lovely.cards hub site: a home page linking the four games, plus /parents/, /teachers/, /contact/, /privacy/ and /terms/.

The header (logo and menu) and footer are copied into every page. If you change one, change it on every page.

- Plain static HTML and CSS. No build step, no JavaScript, no cookies, no analytics.
- Hosted on Netlify (site `lovelycardshub`), linked to this repo. Netlify publishes the
  repo root (`publish = "."` in `netlify.toml`) from the `main` branch.
- To change the site: open a pull request. Netlify builds a Deploy Preview link for it.
  Merging to `main` makes the change live within a minute or so.
- Contact address shown on the site: hello@freshonline.sg.
