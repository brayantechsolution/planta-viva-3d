# Planta Viva 3D

Site de vendas: projetos 3D navegáveis a partir da planta da casa.

- `index.html` — página de vendas (3D do projeto real, vitrine de fotos, passos, pagamento, pedido pelo WhatsApp, dúvidas).
- `casa3d.html` — visualizador 3D do projeto real (abre à noite). Aceita `?v=` para abrir num lugar: piscina, piscinafesta, sala, painel, gourmet, cozinha, suite, quarto, jantar, caminho, planta. No computador abre sozinho no topo do site; no celular, em tela cheia ao tocar.
- `casa/cena-recorte.bin` e `casa/cena-liso.bin` — dados do 3D (gzip), um para cada opção de teto.
- Selo do Netlify: fica no canto inferior direito. Manter 60 px livres embaixo no 3D e nada clicável ali.
- `fotos/` — imagens da vitrine (troca a cada 2 s; ordem em `SLIDES` e tempo em `TROCA`, no `index.html`).
- WhatsApp: constante `WHATSAPP` no fim do `index.html` (55 + DDD + número).
- Hospedagem estática, sem build (Netlify: plantavida3d.netlify.app).
- `fotos/celular/` — fotos em pé (1080 × 1350) do topo do site no celular; lista em `TOPO`, no `index.html`.
