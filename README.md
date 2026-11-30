<p align="center"><img src="img/cobrand-lockup.png" alt="LD Training and MSM Unify" width="420"></p>

# LDI Online Pathway landing page

Co-branded landing page for LD International (LDI) with application support from MSM Unify. Static HTML, no dependencies.

- Live review site: https://ldi-uk-pathway.vercel.app
- GitHub Pages copy: https://nikhilsharda.github.io/ldi-uk-pathway-landing/

## Files
- `index.html` - the page as shown on the live site, with images and both logos embedded, so it renders identically anywhere (download it, open it, host it).
- `index.src.html` - the same page with images loaded from `img/` (edit this one, then run `python3 build.py`).
- `img/` - hero and section photography (AI-generated), the LD Training and MSM Unify logos, and the co-brand lockup.
- `build.py` - regenerates `index.html` from `index.src.html` and fails if an em or en dash is present.
- `vercel.json`, `robots.txt` - noindex settings used while the page is in review. Remove them when the page goes live for search.

## Lead capture
Leads are sent only from msmunify.com, as JSON to `/wp-json/ldi/v1/lead`, which writes to Zoho CRM. Every other host is a review copy and sends nothing. Settings are in the `CONFIG` block at the bottom of `index.src.html`.

- "Something else" as programme, or "No" to starting online, shows a polite exit. Nothing is sent or stored.
- Study mode, budget band, route and under-18 guardian details are sent as new keys and, until the endpoint maps them, also appended to "Preferred channel".
- Nigeria and Ghana are tagged for the Africa team.
- Ages 16 to 17 require parent or guardian details and consent.
- `WEBINAR_REG_URL`: set the Zoom registration link. Until then both Register Now buttons open WhatsApp. The top bar and webinar block hide after the session.
- `APPLY_BY` and `JAN_START`: after 1 December the page says late applications are still taken for January where possible; after 11 January it moves to the next unit.
- University logos are in `img/uni-*`. The University of Hertfordshire has not permitted use of its logo, so it appears by name only.
- Fees and entry requirements follow ldtraining.ac.uk and the LD Training recruitment deck (November 2026). Check both before changing them.

Market links: `?m=india|pakistan|srilanka|uae|nigeria|ghana|nepal`. UTM parameters are kept for 30 days and sent with the lead.

## Notes
- Logos belong to their owners. LD Training's brand guidelines require written consent for logo use.
- Copy rules: UK English, no em dashes, and progression to a UK university is always described as "potential" and conditional.
