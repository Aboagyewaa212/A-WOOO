# A-WOOO: A World of Our Own

Website for the group exhibition **A-WOOO: A World of Our Own**, by Eunice Naa Palm, Theodora Norkai Tetteh and Mary-Amma Blankson.
Presented by Origins Gallery × Accra Art District. Opened 29 November 2026, Accra Art District, 2nd Klaana Close, Accra.

## Structure
- `index.html`: the whole site (Home, About, Journey, Artists, Artworks, Contact). Artist and artwork content lives in the `ARTISTS` and `WORKS` lists in the script at the bottom.
- `img/art/`: artwork photographs
- `img/artists/`: artist portraits
- `img/brand/`: partner logo
- `fonts/`: self-hosted Poppins and Figtree (SIL Open Font License)

Artworks are ordered by the five-stage exhibition journey (the `s` field on each work).

It is a static site with no build step: open `index.html` or host the folder anywhere static. Live at https://a-wooo.netlify.app (Netlify publishes every push to main).
