# Arsenal Definitivo do Dia dos Pais — Build de Produção

## Conteúdo
- `index.html` — página completa e autossuficiente (~6,8 MB). Todas as imagens estão embutidas em base64 dentro do próprio arquivo, então não há pasta de assets separada nem outros arquivos para subir.

## Dependências externas (carregadas via internet, não precisam de upload)
- Google Fonts (Fraunces, Work Sans, Caveat) via `fonts.googleapis.com` / `fonts.gstatic.com`
- Meta Pixel (fbevents.js) via `connect.facebook.net`, ID `1525381955458705`
- Botões de checkout apontando para `pay.cakto.com.br` (Kit Básico e Kit Completo)

## Como hospedar
Basta subir o `index.html` para qualquer hospedagem de arquivo estático:
- **Netlify / Vercel**: arraste a pasta `dist` inteira na área de deploy manual.
- **Hostinger / cPanel / FTP**: envie `index.html` para a pasta pública (`public_html` ou `www`) do domínio.
- **GitHub Pages / Cloudflare Pages**: faça commit da pasta `dist` e aponte o build output para ela (sem etapa de build, é estática).

Não é necessário nenhum passo de build adicional — o arquivo já está pronto para produção.
