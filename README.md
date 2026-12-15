# Wedding invitation: setup and handover

Every name, date, address, phone number and story line is sample data.

## Files

| File | Needed? | What it is |
|---|---|---|
| `index.html` | Yes | The whole site. CSS, JavaScript, fonts and illustrations are inside it. |
| `assets/preview.jpg` | For link previews | 1200 x 630 picture for WhatsApp and social previews. It shows the sample names, so replace it. |
| `assets/hero.jpg` | Optional | Couple photo for the opening screen. Portrait, about 1600 px tall, under 400 KB. |
| `assets/photo-1.jpg` and so on | Optional | Gallery photos. Portrait 4:5, about 1000 x 1250, under 250 KB each. |
| `assets/music.mp3` | Optional | Licensed music only. |

The optional names are suggestions. Use any name, as long as the config matches it exactly.
Until you add a photo, an illustration shows. If a photo file is missing, the illustration comes back.

## Make it yours: three marked places in index.html

1. **EDIT 1 OF 3**, at the top: page title and link-preview text.
2. **EDIT 2 OF 3**: the plain invitation, shown only if JavaScript is off or fails.
3. **EDIT 3 OF 3**: the `WEDDING` config. This drives the whole visible site.

An empty value (`''`) or list (`[]`) hides that feature. If you break a quote or comma in the config, guests see the plain invitation, not a blank page.

## Still needed from the couple

- [ ] Names, parents' and grandparents' names, exactly as they want them written
- [ ] Every function: date, start, end, venue, dress code (an unknown end time is labelled as unconfirmed)
- [ ] Full addresses and Google Maps links (without links, the site searches for the address)
- [ ] WhatsApp number and contact numbers, with consent to publish them
- [ ] RSVP date and the most guests per reply
- [ ] Story dates and text, approved by both
- [ ] Hero and gallery photos, with consent to publish them
- [ ] Music file and licence, or none
- [ ] Travel distances and hotel details (the sample distances are approximate)
- [ ] Final web address, for `publicUrl` and the preview tags
- [ ] Set `sampleNote: ''` when everything is real

## Preview on your computer

In this folder run `python3 -m http.server 8000`, then open http://localhost:8000.

## Put it online

Upload `index.html` and `assets/` to any static host: Netlify Drop, Cloudflare Pages, Vercel, GitHub Pages or cPanel. There is no build step.
Then set `publicUrl`, uncomment the three preview tags near the top, and upload again.

## Good to know

- `noindex` asks search engines not to list the page. It is not privacy: anyone with the link can open it.
- RSVP opens WhatsApp with a written message. The guest presses send. Nothing is stored or confirmed by the site.
- Calendar buttons open a draft or save a file. They never touch a guest's calendar directly.
- `yoursite.com/#schedule`, `#directions` and `#rsvp` skip the envelope.
- Fonts: Kalnia and Tiro Devanagari Hindi, both under the SIL Open Font License.

## Tested

In Chromium, at 320, 360, 390, 430, 720, 1024, 1440 and 1920 px: envelope, skip, keyboard use, countdown before, during and after, gallery, lightbox, map links, calendar links, .ics files, RSVP text, music button, sharing fallback, reduced motion, no JavaScript, missing photos.
Not tested: real iPhones and Android phones, Safari, screen readers, and sending a real WhatsApp message.
