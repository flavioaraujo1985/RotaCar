# RotaCar — Caronas, Leilão, Encomendas & Segurança

Aplicativo web de caronas compartilhadas com **Google Maps automático**, motor real de **trechos parciais (`segments[]`)**, **leilão reverso**, **pagamento direto via Pix** (zero cartões) e **encomendas**.

## Estrutura de pastas sugerida
```text
rotacar/
├── index.html
├── manifest.json
├── README.md
└── assets/
    ├── rotacar-logo-light.svg
    ├── rotacar-logo-dark.svg
    ├── rotacar-icon.svg
    └── favicon.svg
```

## Google Maps API (opcional)
Sem chave, o **Google Maps real já abre automaticamente via Embed**. Para ativar a **Google Maps JavaScript API oficial** (DirectionsService, Places e camada de trânsito):
1. No Google Cloud, ative *Maps JavaScript API*, *Directions API* e *Places API*.
2. Restrinja a chave por *HTTP referrer*: `https://SEU-USUARIO.github.io/*`.
3. Cole a chave no botão **🔑 API** do app ou em `DEFAULT_GOOGLE_MAPS_API_KEY` dentro do `index.html`.

## Publicar no GitHub Pages
1. Suba os arquivos acima na branch `main`.
2. Vá em **Settings → Pages → Deploy from a branch (`main`, `/root`)**.
