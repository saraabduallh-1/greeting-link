# Branded Card Generator

This is a small web tool I built so that employees can make their own branded card in a few seconds. You pick a design, type your name, and the tool places it on the card in the company's font. You can then download the card as an image or share it as a link.

This repository is the general version. As freelance work, I customized it for several companies and delivered three kinds of tools:

- **Greeting cards** for Ramadan and Eid, which employees share under their company's name.
- **Digital business cards** with each employee's name, title, and contact details.
- **Email signatures** in the company's style, which employees can create without needing a designer.

## How I worked with clients

For each company, I collected the requirements first: the occasion, the designs, and the fields they needed. Then I adapted the templates, colors, fonts, and text positions to match their brand. I deployed each version on Vercel and sent the client a link they could share with their employees. After launch, I made changes based on their feedback, such as adding new designs for another occasion.

## Features

- The text is written in Arabic, right to left, using the brand's font.
- Long names shrink automatically to fit inside the design.
- The user can choose between several designs.
- The design and name are saved in the link, so anyone who opens it sees the same card.
- On phones, the card can be shared directly. Otherwise, the link is copied.
- There's no backend. It's plain HTML, CSS, and JavaScript, so it's quick to deploy and free to host.

## Running it locally

```bash
python -m http.server 8000
```

## Customizing it for a new client

1. Replace the design images in `assets/`.
2. Replace `assets/font.ttf` with the brand's font.
3. In `app.js`, set the text position (`textBox`), size (`baseFontSize`), and color (`color`) for each design.
