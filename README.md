# Planta Viva 3D

Site de vendas: projetos 3D navegáveis a partir da planta da casa.

- `index.html` — página de vendas (3D do projeto real, vitrine de fotos, passos, pagamento, pedido pelo WhatsApp, dúvidas).
- `casa3d.html` — visualizador 3D do projeto real (abre à noite), carregado no topo do site.
- `casa/scene.bin` — dados do 3D (gzip).
- `fotos/` — imagens da vitrine (troca a cada 3 s).
- WhatsApp: constante `WHATSAPP` no fim do `index.html` (55 + DDD + número).
- Hospedagem estática, sem build (Netlify: plantavida3d.netlify.app).
