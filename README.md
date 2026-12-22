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
│   ├── fonts/            Cormorant Garamond and its license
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

[Cormorant Garamond](https://fonts.google.com/specimen/Cormorant+Garamond) is used under the [SIL Open Font License](assets/fonts/cormorant-garamond/OFL.txt).
