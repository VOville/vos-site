# Site da VOS Desenvolvimento

Site institucional estático (HTML + CSS, sem build), publicado no GitHub Pages.

## Estrutura

```
index.html        página principal (Apresentação, Serviços, Sobre, Contato)
404.html          página de "não encontrado" (o GitHub Pages usa automaticamente)
css/style.css     estilos; cores e fontes nas variáveis do topo do arquivo
assets/           favicon e imagens
```

## Ver no computador

```powershell
python -m http.server 8090
```

Depois abra http://localhost:8090.

## Pendências (marcadas com `TODO` no código)

- Número do WhatsApp (botão comentado no index.html)
- CNPJ no rodapé
- Imagem de compartilhamento (`og:image`)
- Logo definitivo (hoje é logo em texto + favicon provisório)

## Publicação

Cada push na branch `main` publica o site no GitHub Pages, em https://vosdesenvolvimento.com.br (DNS na Cloudflare).
