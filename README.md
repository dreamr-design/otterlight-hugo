<p align="center"><!-- theme:hero --><img src=".github/assets/hero.gif" width="100%" alt="Scrolling through the Otterlight Dental Studio home page"><!-- /theme:hero --></p>

<!-- theme:title --><h1 align="center">Otterlight</h1><!-- /theme:title -->

<p align="center"><!-- theme:tagline -->A modern dental clinic: calm, friendly, treatment plans<!-- /theme:tagline --></p>

<!-- theme:badges -->
<p align="center">
  <a href="https://dreamrdesign.com/websites/otterlight/preview"><img src="https://img.shields.io/badge/demo-live-0e4f4b" alt="demo: live"></a>
  <a href="https://github.com/dreamr-design/otterlight-hugo"><img src="https://img.shields.io/badge/format-Hugo-0e4f4b" alt="format: Hugo"></a>
  <img src="https://img.shields.io/badge/version-0.1.0-0e4f4b" alt="version: 0.1.0">
  <a href="LICENSE.md"><img src="https://img.shields.io/badge/license-free-0e4f4b" alt="license: free"></a>
  <a href="https://dreamrdesign.com"><img src="https://img.shields.io/badge/more%20themes-Dreamr-0e4f4b" alt="more themes: Dreamr"></a>
</p>
<!-- /theme:badges -->

Otterlight Dental Studio, a fictional eleven-person dental studio on Alder Street in Burlington, Vermont, selling calm general, restorative and kids' care, written treatment plans with every price on them, and four membership plans for patients without insurance (Little Otters, Everyday, Gum Care, Household). The site is soft and unclinical: warm enamel and sea-foam grounds, deep tide green, apricot pebble shapes that breathe on a slow cycle, and a readable treatment plan where a stock clinic would put a smiling photo.

Live demo: https://dreamrdesign.com/websites/otterlight/preview

Source repo: https://github.com/dreamr-design/otterlight-hugo

<!-- theme:callout -->

> [!NOTE]
> This theme is free to use on any site, personal or commercial. The "Free theme by Dreamr" credit in the footer stays; to remove it, get a [credit-removal license](https://dreamrdesign.com/license).

<!-- /theme:callout -->

## Quick start

Clone this repo into a folder named `otterlight`, then preview the example site from inside it:

```
hugo server -s exampleSite --themesDir ../..
```

Or use it in your own site: put the folder at `themes/otterlight` and set `theme = "otterlight"` in your `hugo.toml`. The settings live in the `[params]` table of `exampleSite/hugo.toml`; copy that table into your own config. Pages pick their layout with `layout:` in their front matter, as the files in `exampleSite/content/` do. Blog posts live in `exampleSite/content/blog/`, one HTML file per post; the section list (`layouts/blog/list.html`) pages them and `layouts/blog/single.html` shows one. Copy the `[pagination]` and `[security]` tables of `exampleSite/hugo.toml` into your own config too: Hugo builds HTML posts only where `allowContent` lets it.

## Contents

- [Pages](#pages)
- [Settings](#settings)
- [Built-in services](#built-in-services)
- [Design DNA](#design-dna)
- [Fonts](#fonts)
- [License](#license)

## Pages

- `/` Otterlight Dental Studio
- `/pricing/` Pricing and membership
- `/about/` About the studio
- `/contact/` Contact and booking
- `/blog/` The Otterlight journal

The pages show the email address support@dreamrdesign.com: replace it with your own.

## Settings

- `chatsy_agent_id`: Chatsy agent id. Create a free AI chat agent at https://chatsy.ai, paste its id here, and a chat button appears on every page. Leave empty for no chat button.
- `slapform_form_id`: Slapform form id. Create a free form at https://slapform.com and paste its id here; every form on the site then delivers to your inbox with spam protection.

## Built-in services

### AI chat with Chatsy

Set `chatsy_agent_id` and a chat button in the theme's accent color appears on every page. Create an agent free at [chatsy.ai](https://chatsy.ai): it answers visitors from your own knowledge base.

### Working forms with Slapform

Set `slapform_form_id` and every form on the site (contact) delivers to your inbox. Create a form free at [slapform.com](https://slapform.com); no server needed. A form's `data-slapform-success` attribute sets its thank-you text.

## Design DNA

[DESIGN.md](DESIGN.md) describes the palette, type, spacing and signature moves so a designer or an AI assistant can extend the site in the same voice. An AI agent that reads `AGENTS.md` finds `DESIGN.md` by itself.

## Fonts

Google Fonts: Lexend, Young Serif.

## License

The `free` license: use it on any site and keep the footer credit. See `LICENSE.md`.

---

A free theme by [Dreamr](https://dreamrdesign.com). More themes: https://dreamrdesign.com
