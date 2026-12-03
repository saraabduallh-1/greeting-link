# Branded Greeting Card & Email Signature Generator

A lightweight web tool that lets anyone create a personalized greeting card or email signature in seconds. The user picks a template and types their name, and the tool draws the name onto the design in the brand's font. The result can be downloaded as a PNG or shared as a link.

This repository is the generic version. I built **customized versions for several companies and organizations as freelance work**, including Ramadan and Eid greeting cards and an employee email-signature generator. Each one used the client's own branding, templates, and fonts.

## Features
- **Arabic-first rendering:** names are drawn on an HTML Canvas in a custom Arabic font, with right-to-left text and alignment control.
- **Multiple templates:** the user chooses a design before generating.
- **One-click export:** the finished card downloads as a PNG.
- **Shareable links:** template, name, and alignment are stored in URL parameters, so a link opens the same card ready to download.
- **Native sharing:** uses the Web Share API on mobile and falls back to copying the link to the clipboard.
- **No backend:** plain HTML, CSS, and JavaScript, ready for static hosting such as GitHub Pages.

## Tech
`HTML` `CSS` `JavaScript` `Canvas API` `Web Share API`

## Run locally
Open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 8000
```

## Customizing for a new client
1. Replace the template images in `assets/`.
2. Replace `assets/font.ttf` with the brand font.
3. Adjust the text position, size, and color for each template in `app.js`.
