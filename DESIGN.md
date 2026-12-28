# VREA design system

How VREA looks and sounds, on the website, in email signatures and in marketing emails. Dylan Vaccaro approved the site in this repo as the standard.

`index.html` is the source of truth. If this file and the page disagree, the page is right: fix this file. Values that do not come from the page appear only in the two email sections, and are marked there.

Sizes are in rem (1rem = 16px). `clamp(min, preferred, max)` scales with the window between the two limits.

## The look in brief

- Near-black and warm paper, with white type. There is no accent colour.
- Raleway, light and large for headings, regular for text.
- Black and white New York, full width. Colour appears only in photographs of event venues.
- Thin lines and open space do the separating. No shadows, cards or icons.
- Square corners everywhere except the glass menu.

## Name and wordmark

- The wordmark is **VREA** set in Raleway Light (300), in capitals, letter-spacing `.02em`, line height `.95`. It is live text, not an image or a drawn logo.
- The full name is **Vaccaro Real Estate Associates**. In the hero it sits under the wordmark in Raleway Regular (400), letter-spacing `.02em`, in title case.
- Show the two together the first time VREA appears in a piece. After that, write "VREA" in sentences.
- On the page the wordmark is white over a darkened photograph. Do not outline it, tint it, or add a symbol to it.
- Page titles read `VREA | Vaccaro Real Estate Associates`.
- The footer uses the full name on the left and "New York" on the right.
- `assets/favicon.png` is the small-format version: white VREA on a black square.

## Colour

| Name | Value | Where it is used |
| --- | --- | --- |
| Ink (`--ink`) | `#111213` | Page background, browser theme colour, headings on paper, button text on hover, lines above the three About columns |
| Ink 2 (`--ink-2`) | `#1a1b1d` | Background of the partner logo band |
| Paper (`--paper`) | `#f0ebe4` | Background of the About and Principal sections |
| White (`--white`) | `#fff` | Headings, wordmark, menu, prices and buttons on dark |
| Text on dark (`--on-dark`) | `#c9c7c3` | Body text on ink |
| Text on paper (`--on-paper`) | `#45433f` | Body text on paper |
| Line on dark (`--line-d`) | `rgba(255,255,255,.18)` | Hairlines on ink |
| Line on paper (`--line-p`) | `rgba(17,18,19,.2)` | Defined for hairlines on paper; nothing on the page uses it yet |
| Hero placeholder | `#777` | Behind the hero photograph while it loads |

Photographs that carry text are darkened with ink, never with another colour:

| Where | Overlay |
| --- | --- |
| Hero, wide screens | Left to right: `rgba(17,18,19,.62)`, `rgba(17,18,19,.3)` at 50%, clear at 72% |
| Hero, 820px and under | Bottom to top: `rgba(17,18,19,.82)`, `rgba(17,18,19,.35)` at 45%, clear at 75% |
| Contact | Even `rgba(17,18,19,.66)` |

The skyline carries no text and has no overlay.

## Type

One family: **Raleway**, from `assets/raleway.woff2`, a variable font covering weights 200 to 600. The fallback stack is `Raleway,"Helvetica Neue",Arial,sans-serif`.

**Always use lining numerals**: `font-variant-numeric:lining-nums`, set once on `body`. Raleway's default figures rise and fall like lowercase letters, which looks wrong in dates and prices.

| Element | Weight | Size | Line height | Other |
| --- | --- | --- | --- | --- |
| Wordmark (h1) | 300 | `clamp(4.5rem,12.5vw,11rem)` | .95 | Letter-spacing `.02em` |
| Full name under the wordmark | 400 | `clamp(1rem,1.75vw,1.5rem)` | 1.4 | Letter-spacing `.02em` |
| Section heading (h2) | 300 | `clamp(2rem,4.4vw,3.5rem)` | 1.12 | Letter-spacing `-.01em`, balanced wrapping |
| Event name (h3) | 300 | `clamp(1.75rem,2.8vw,2.4rem)` | 1.2 | White |
| Price | 200 | `clamp(2.5rem,4.6vw,3.9rem)` | 1.1 | White |
| About column title (h3) | 500 | `1.25rem` | 1.7 | Ink |
| Sponsorship tier name (h3) | 500 | `1.125rem` | 1.7 | White |
| Role under a person's name | 500 | `1.125rem` | 1.7 | Ink |
| Body | 400 | `1.0625rem`; `1rem` at 820px and under | 1.7 | |
| Tier list | 400 | `1rem` | 1.5 | |
| Button | 500 | Same as body | 1.7 | |
| Sponsor caption, footer | 400 | `.9375rem` | 1.7 | |
| Menu | 500 | `.875rem`; `.8125rem` at 400px and under | 1.7 | White |

The larger the type, the lighter the weight. Medium (500) is for small titles, the menu and buttons. Nothing on the page is bolder than 500, set in italics, or put in capitals for emphasis.

## Spacing and layout

- **Content width:** `80rem` at most, centred.
- **Side margins (`--gut`):** `clamp(1.25rem,5vw,5rem)`.
- **Above and below a section (`--sec`):** `clamp(5rem,11vw,10rem)`. The partner logo band is tighter: `clamp(4rem,8vw,7rem)`.
- **Alignment:** left. Only the menu and the partner logos are centred.
- **One breakpoint for layout:** at `820px` and under, every multi-column text layout becomes one column. The sponsor logos stay three across.

| Section | Layout |
| --- | --- |
| Hero | Full window height (`100svh`), wordmark at the left, centred vertically with `9vh` below it; at the bottom on small screens |
| About | Heading at most `21ch` wide, then three equal columns, gap `clamp(1.5rem,4vw,4rem)` |
| Event | Photograph and details at `7fr 5fr`, gap `clamp(2rem,5vw,5rem)`; `clamp(3.5rem,7vw,6.5rem)` above each event |
| Skyline | Full-width band, `clamp(20rem,62vw,46rem)` high |
| Sponsorship tiers | Three equal columns divided by hairlines |
| Principal | Portrait and text at `5fr 7fr`, gap `clamp(2rem,6vw,6rem)`; text at most `36rem` wide |
| Contact | At least `80svh` high, content at the bottom |

Dark and paper sections alternate through the page: hero, About on paper, events, skyline and sponsorship on ink, partner logos on ink 2, Principal on paper, contact over a photograph.

## Photography

**New York is in black and white.** Architecture, skyline and bridges, full width, cropped to fill (`object-fit:cover`). The files themselves are black and white. Choose pictures with strong lines and, where text will sit on them, a quiet area for it.

| File | Subject | Used in |
| --- | --- | --- |
| `assets/hero-2400.webp`, `hero-1200.webp` | Cornices and arched windows from street level | Hero |
| `assets/skyline-2400.webp`, `skyline-1200.webp` | Lower Manhattan from the water | Band between events and sponsorship |
| `assets/bridge-2400.webp`, `bridge-1200.webp` | Bridge tower between brick buildings | Contact |

The 1200 versions are served at 820px and under.

**Event venues are in colour.** Show the real venue of that event, cropped to `3/2`, with no filter, overlay or text on it. Never stand in a stock picture for a venue.

**Portraits are in black and white and square.** The portrait file is in colour; the page converts it with `filter:grayscale(1)`. On small screens it is at most `22rem` wide.

Photographs have square corners and no border. Describe each one in its `alt` text; leave `alt` empty only when the picture is decoration behind text.

## Sponsor and partner logos

- **White, on ink or ink 2 only.** `filter:brightness(0) invert(1)` turns any logo white, at `.88` opacity. This needs a file with a transparent background; one with a solid background becomes a white box.
- **Exception:** a logo that loses its drawing in flat white uses the `keep` class, `filter:grayscale(1) brightness(1.5)`. Gallagher, whose globe has inner detail, is the only one now.
- **Event sponsors:** three columns, gap `1.5rem 2rem`, each logo `2.1rem` high, aligned left. A presenting sponsor comes first on its own row at `1.35rem` high.
- **Caption above them:** "Sponsors", or "Presented by FlipSpaces, with" when there is a presenting sponsor. It sits under a hairline.
- **Partner band:** centred and wrapping, logos `3.1rem` high and at most `9.5rem` wide. Stacked or square logos use the `tall` class, `4.4rem`. At 820px and under: `2.4rem` high, `7.5rem` wide, `3.6rem` for tall.
- Logos are not links. The `alt` text is the company's name.
- Show a logo only where the company did sponsor that event, or is already in the partner band. Ask before adding one.

## Components

### Glass menu

A pill fixed at the top centre of the window, over everything else. It is the only rounded and the only translucent element.

- Fill `rgba(40,41,43,.5)`, border `1px solid rgba(255,255,255,.26)`, radius `99px`
- `backdrop-filter:blur(18px) saturate(140%)`, with the `-webkit-` version
- `1rem` from the top; padding `.45rem clamp(1.2rem,3vw,2.1rem)`; gap `clamp(1.1rem,3.4vw,2.5rem)`
- At 400px and under: gap `.95rem`, side padding `1rem`
- White links with no underline; on hover, a `1px` underline offset by `.4em`
- One-word links: Events, Sponsorship, Principal, Contact

### Buttons

- One style: a white outline on dark. `1px solid #fff`, white text at weight 500, no fill, square corners, padding `1rem 1.9rem`.
- On hover it fills white and the text turns ink, over `.2s`.
- `clamp(2.5rem,5vw,4rem)` above it. One button to a section.
- The label says what happens: "Discuss a sponsorship", "Contact VREA on LinkedIn".
- The page has no button on paper. Put buttons on ink or on a darkened photograph.

### Hairlines

Always `1px` and solid.

| Where | Colour |
| --- | --- |
| Tier columns, tier lists, above sponsors | `rgba(255,255,255,.18)` |
| Above each About column | `#111213` |
| Above the footer, over the photograph | `rgba(255,255,255,.35)` |
| Above each tier at 820px and under | `#fff` |

### Focus and motion

- Keyboard focus: `2px solid currentColor`, offset `5px`. Never remove it.
- The hero photograph settles from `scale(1.05)` over `2.4s` on `cubic-bezier(.16,1,.3,1)`. It is the only animation, and it does not run for people who ask for reduced motion.

## Writing

Plain, assured and brief. Say what VREA does and who is in the room, then stop.

- **Short.** One or two sentences to a paragraph. Headings are a few words.
- **Specific.** Dates, venues, attendee counts and prices rather than adjectives. "75 attendees", not "a packed room".
- **No hype.** No exclamation marks, slogans, emoji or claims of being the best.
- **Sentence case** for headings and buttons: "Past events". Names keep their capitals, including the tiers: Exclusive Category, Premier Access, Partner Access.
- **Full stop** on a heading only when it is a sentence: "Attend or sponsor an event."
- **No comma before the final "and"**: "access, insight and distribution".
- **Dates** as "May 14, 2026". **Prices** as "$10,000". **Ranges** with an en dash: "3–5 minute".
- **"We"** or "VREA" for the company; third person for people.
- Words the site already uses: access, insight, distribution, capital markets, owners, operators, developers, investors, actively deploying capital.

**Facts.** Take them from the site or from Dylan. Do not invent or estimate attendee numbers, sponsors, dates, results, biography or quotes. This repo is public: never commit private phone numbers, email addresses or guest lists.

## Website

- One page, `index.html`, with its CSS inside it. No build step, framework or tracking.
- Use the custom properties in `:root` rather than typing their values again.
- Keep the order: hero, About, past events, skyline, sponsorship, partner logos, principal, contact.
- New events go first in the list, built as the existing `article.event`: photograph, name, date, attendees, sponsors.
- Save photographs as WebP in two sizes, as the existing ones are, and load everything below the hero with `loading="lazy"`.
- Check at a wide window, at 820px and at 400px, with the keyboard, and with reduced motion on.
- The page carries `noindex` while it is a preview. Remove that line, and update the `og:url` and `og:image` addresses, when it moves to its own domain.
- When the look changes with approval, change this file in the same pull request.

## Email: rules for both kinds

Mail programs drop much of what the website relies on. The values in this section and the next two that are marked **(email only)** are adaptations, not taken from the page.

- **Tables and inline styles.** Lay out with `<table role="presentation">`, and put every style on the element. No flexbox, grid, `rem`, `clamp()`, custom properties, `filter` or `backdrop-filter`. The glass menu does not appear in email.
- **Fonts.** Use `Raleway,'Helvetica Neue',Arial,sans-serif` on every cell that holds text. Many programs, Gmail and Outlook among them, will not load Raleway, so check the layout in Arial. Never set text as an image to keep the font.
- **Numerals.** Add `font-variant-numeric:lining-nums` for the programs that do show Raleway. The fallback fonts already have lining figures.
- **Solid lines.** Some programs ignore `rgba()`. Use `#3c3d3d` on ink and `#c3c0ba` on paper **(email only)**: the page's two line colours worked out against their backgrounds.
- **Images prepared in advance.** `filter` does not work, so export portraits in black and white and sponsor logos in white. Use JPG or PNG, not WebP or SVG, at twice the display size, with `width`, `height` and `alt` set.
- **Images off.** The message must make sense without any picture. The name, date, venue, sponsors and link are all live text.
- **Dark mode.** Some programs recolour a message whatever it asks for. Set text and background colours together on each cell, and never rely on a background image for contrast. Export white logos on a solid ink background, not a transparent one, so they survive if the background turns light.

## Email signatures

- Text only: no photograph, logo image, banner or quotation.
- Name, role, VREA, the full name, then contact details, separated by one hairline.
- No background colour, so that it sits in the reader's own light or dark window. Use ink for the name and text-on-paper for the rest; mail programs lighten both in dark mode.
- `16px` for the name and `14px` for the rest **(email only)**.
- Everything in square brackets below is a placeholder. Fill it in within the mail program, not in this repo.

```html
<table role="presentation" cellpadding="0" cellspacing="0" border="0">
  <tr>
    <td style="padding:0 0 12px;font-family:Raleway,'Helvetica Neue',Arial,sans-serif;font-size:14px;line-height:1.5;color:#45433f;">
      <span style="font-size:16px;font-weight:500;color:#111213;">[Name]</span><br>
      [Role]
    </td>
  </tr>
  <tr>
    <td style="padding:12px 0 0;border-top:1px solid #c3c0ba;font-family:Raleway,'Helvetica Neue',Arial,sans-serif;font-size:14px;line-height:1.5;color:#45433f;font-variant-numeric:lining-nums;">
      <span style="font-weight:500;letter-spacing:.02em;color:#111213;">VREA</span><br>
      Vaccaro Real Estate Associates<br>
      [Phone] &nbsp; [Email]<br>
      <a href="https://www.linkedin.com/company/vreaholdings/" style="color:#111213;text-decoration:underline;">LinkedIn</a>
    </td>
  </tr>
</table>
```

## Marketing emails

- **Width:** `600px` **(email only)**, one column, shrinking to fit a phone.
- **Order:** wordmark and full name, one photograph, heading, a short paragraph, the details, one button, sponsors, footer.
- **Colour:** ink background, white headings, `#c9c7c3` text. A paper block (`#f0ebe4`, ink headings, `#45433f` text) may break up a longer message.
- **Type, in fixed sizes:** wordmark `72px`, headings `32px`, both weight 300, and body `16px` with line height 1.7. These are the smallest sizes the page uses for each. Footer `15px`, as on the page.
- **Spacing:** `20px` at the sides, the page's smallest margin; `40px` between blocks **(email only)**.
- **Photograph:** black and white for New York, colour for a venue, as on the site. No text over it.
- **Sponsors:** list the names in text as well as showing any logos.
- **Subject line:** says what the message is, in sentence case, with no exclamation marks or emoji.
- **Footer:** the full name, "New York", a postal address and a working unsubscribe link. Commercial email needs both of the last two; get the address from Dylan.
- **Before sending:** test in Gmail, Outlook and Apple Mail, on a phone, with images off, and in dark mode.

The finished template is `email/campaign.html`: copy it for each campaign. Its structure, in short:

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="color-scheme" content="light dark">
<meta name="supported-color-schemes" content="light dark">
<title>[Subject]</title>
<!--[if mso]><style>td,a,h1,h2,p{font-family:Arial,sans-serif !important}</style><![endif]-->
</head>
<body style="margin:0;padding:0;background-color:#111213;">
<table role="presentation" width="100%" cellpadding="0" cellspacing="0" border="0" bgcolor="#111213" style="background-color:#111213;">
<tr><td align="center">
<!--[if mso]><table role="presentation" width="600" cellpadding="0" cellspacing="0" border="0"><tr><td><![endif]-->
<table role="presentation" width="100%" cellpadding="0" cellspacing="0" border="0" bgcolor="#111213" style="max-width:600px;background-color:#111213;">
  <tr>
    <td bgcolor="#111213" style="padding:40px 20px;background-color:#111213;font-family:Raleway,'Helvetica Neue',Arial,sans-serif;color:#ffffff;">
      <h1 style="margin:0;font-size:72px;line-height:.95;font-weight:300;letter-spacing:.02em;color:#ffffff;">VREA</h1>
      <p style="margin:16px 0 0;font-size:16px;line-height:1.4;letter-spacing:.02em;color:#ffffff;">Vaccaro Real Estate Associates</p>
    </td>
  </tr>
  <tr>
    <td bgcolor="#111213" style="background-color:#111213;font-family:Raleway,'Helvetica Neue',Arial,sans-serif;font-size:16px;color:#c9c7c3;">
      <img src="[https address of a JPG]" width="600" height="400" alt="[What the photograph shows]" style="display:block;width:100%;max-width:600px;height:auto;border:0;">
    </td>
  </tr>
  <tr>
    <td bgcolor="#111213" style="padding:40px 20px;background-color:#111213;font-family:Raleway,'Helvetica Neue',Arial,sans-serif;font-size:16px;line-height:1.7;color:#c9c7c3;font-variant-numeric:lining-nums;">
      <h2 style="margin:0 0 20px;font-size:32px;line-height:1.12;font-weight:300;letter-spacing:-.01em;color:#ffffff;">[Heading]</h2>
      <p style="margin:0 0 20px;">[One or two sentences.]</p>
      <p style="margin:0 0 40px;">[Date]<br>[Venue]</p>
      <table role="presentation" cellpadding="0" cellspacing="0" border="0">
        <tr>
          <td bgcolor="#111213" style="padding:16px 30px;border:1px solid #ffffff;background-color:#111213;font-family:Raleway,'Helvetica Neue',Arial,sans-serif;font-size:16px;">
            <a href="[Link]" style="font-weight:500;color:#ffffff;text-decoration:none;">[What the button does]</a>
          </td>
        </tr>
      </table>
    </td>
  </tr>
  <tr>
    <td bgcolor="#111213" style="padding:20px;border-top:1px solid #3c3d3d;background-color:#111213;font-family:Raleway,'Helvetica Neue',Arial,sans-serif;font-size:15px;line-height:1.7;color:#c9c7c3;font-variant-numeric:lining-nums;">
      Vaccaro Real Estate Associates<br>
      New York<br>
      [Postal address]<br>
      <a href="[Unsubscribe link]" style="color:#c9c7c3;text-decoration:underline;">Unsubscribe</a>
    </td>
  </tr>
</table>
<!--[if mso]></td></tr></table><![endif]-->
</td></tr>
</table>
</body>
</html>
```

To show Raleway in the programs that allow it, add an `@font-face` rule to the `<head>` with the full `https` address of the hosted `raleway.woff2`.
