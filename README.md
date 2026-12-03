# RRK Electrical Solutions website

A one-page website for RRK Electrical Solutions (Pty) Ltd: services (including PLC, HMI and custom automation), the machines we work on in four groups, about and how a job runs, and a quote request that opens WhatsApp or email with the message ready to send. It's plain HTML and CSS, so it needs no build step and no server, and it can be hosted free on GitHub Pages.

The machine list goes beyond the sheet's Lists tab (which is printed on quotes): shears, hydraulic presses, punching machines, benders, cold saws, drills, grinders, compressors, pumps and production lines were added for the website on 3 Dec 2026. Owner, 3 Dec: no CNC machines, cranes and hoists, conveyors, fans and extraction, special-purpose machinery or new machine installations for now.

## Changing contact details

Contact details are in one place: the `CONTACT` block near the bottom of `index.html` (phone in the form `27678171388`, email, town, province). Every link and line on the page follows it, as do the business details Google reads. No street address is shown, by the owner's choice.

## Files

| Path | What it is |
|---|---|
| `index.html` | The page and the small script for the contact links and the quote form |
| `styles.css` | The look: steel and blue taken from the logo; works from 320 px phones to wide screens |
| `assets/logo-512.jpg`, `assets/logo-192.jpg` | Web-sized copies of `assets/logo-full.png` from the `rrk-electrical-services` repo |

## Not built yet

- Google Business Profile and WhatsApp Business (see `docs/roadmap.md` in `rrk-electrical-services`).
- Photos of finished work, once customers agree to them being shown.
- A custom domain (for example a `.co.za` one). Hosting stays free without it.
