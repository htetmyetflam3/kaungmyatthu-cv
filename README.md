# Kaung Myat Thu — Résumé

This repo is my resume and portfolio, published on GitHub Pages.

- CV → https://htetmyetflam3.github.io/kaungmyatthu-cv/
- Portfolio → https://htetmyetflam3.github.io/kaungmyatthu-cv/portfolio.html
- 321 work record → https://htetmyetflam3.github.io/kaungmyatthu-cv/work-record.html

## Running it locally

```bash
npm install
npm run dev        # http://localhost:5173 — reads src/, reloads on save
npm run build      # writes dist/
npm run preview    # serves dist/ exactly as Pages will
```


```bash
npm run build && cd dist && python3 -m http.server 8080
```

Opening `dist/index.html` straight off the disk will not work — the pages are
ES modules, and browsers block module scripts on `file://`.
