# personal-dossier

The source for [ranjan.ca](https://ranjan.ca), written in plain HTML and CSS with no build step.

## Structure

```
.
├── index.html            Homepage
├── 404.html              Shown for missing pages
├── assets/
│   ├── css/
│   │   ├── fonts.css       Font loading
│   │   ├── theme.css       Colors
│   │   ├── typography.css  Text and link styles
│   │   └── layout.css      Page width and spacing
│   ├── fonts/            STIX Two Text and its license
│   ├── icons/            Browser tab and home screen icons
│   └── images/           Logo
├── CNAME                 Custom domain
├── robots.txt
└── sitemap.xml
```

## Running locally

```bash
python3 -m http.server 8000
```

Then open [localhost:8000](http://localhost:8000).

## Deployment

GitHub Pages publishes every push to `main`.

## Font license

[STIX Two Text](https://github.com/stipub/stixfonts) is used under the [SIL Open Font License](assets/fonts/stix-two-text/OFL.txt).
