# API Oficial do WhatsApp · 2026 — Prisme Sales × Faz q Vende

Apresentação interativa (deck de 15 slides em HTML único) sobre a nova precificação da API oficial do WhatsApp a partir de 01/10/2026: datas, tarifas, simulador de custo e plano de ação.

**Produção:** [Prisme Sales](https://prismeapp.com.br) · [Faz q Vende](https://www.youtube.com/@fazqvende)

**URL:** https://apioficial.prismeapp.com.br

## Stack

- HTML/CSS/JS puro, arquivo único (`index.html`), sem dependências de runtime
- Navegação por teclado (setas, espaço, Home/End), swipe no celular e hash routing (`#1`–`#15`)
- Simulador de custo com escala logarítmica, sincronizado com o comparador de estratégias
- Cena animada de chat (digitação, mensagens, tarifas somando) com `prefers-reduced-motion` respeitado
- Fallback sem JavaScript: vira documento rolável

## Deploy

GitHub Pages (branch `main`, raiz) com domínio custom via `CNAME` + DNS na Cloudflare.

## Fontes dos dados

Tabela pública da Meta: [developers.facebook.com — WhatsApp pricing](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing). Material educativo, sem afiliação com a Meta Platforms, Inc.
