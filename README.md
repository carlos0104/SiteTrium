# Site Trium

Landing page de lançamento do CRM Trium (janeiro de 2027).

- Arquivo único: `index.html` (sem build). Bibliotecas por CDN: Three.js r128, GSAP 3.12.5 + ScrollTrigger.
- Fontes: Plus Jakarta Sans (títulos e logo) e Inter (texto), as mesmas do CRM.
- Responsivo para iPhone e Android.

## Antes de publicar no domínio

- Preencher `[E-MAIL DE CONTATO]` e `[CNPJ]` no rodapé.
- Ligar a lista de espera: definir `FORM_ENDPOINT` no script (POST JSON). Vazio, o formulário só confirma na tela e não salva os dados.

## Publicar

GitHub Pages: Settings → Pages → Deploy from a branch → `main` / raiz. Depois, apontar o domínio no DNS.
