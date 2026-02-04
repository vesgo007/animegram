# 🌸 Animegram

A rede social definitiva para a comunidade otaku.

## Features

- **Feed Cronológico** - Sem algoritmo escondendo posts
- **Anime List Integrado** - Sua lista de animes direto no perfil
- **Reações Temáticas** - Sugoi! Nani?! Kawaii!
- **Comunidades** - Encontre sua tribo otaku
- **Watch Parties** - Assista junto com amigos
- **Marketplace** - Compre e venda merchandise

## Stack

- HTML5
- CSS3 (Variables, Flexbox, Grid)
- Vanilla JavaScript
- Google Fonts (Inter, Outfit)

## Design

- Dark mode por padrão
- Cores: Rosa Sakura (#ff6b9d) + Roxo Cósmico (#7c5cff)
- Mobile-first responsive
- Animações suaves

## Deploy

### Hostinger (Hosting Estático)

1. Acesse o painel da Hostinger
2. Vá em **File Manager** ou use FTP
3. Navegue até `public_html/`
4. Faça upload de todos os arquivos deste projeto
5. Pronto! O site estará no ar.

### GitHub Pages

1. Crie um repositório no GitHub
2. Faça push deste código
3. Vá em Settings > Pages
4. Selecione a branch `main` e pasta `/` (root)
5. O site estará em `https://seu-usuario.github.io/animegram`

## Estrutura

```
animegram/
├── index.html          # Página principal
├── css/
│   ├── variables.css   # Design tokens
│   ├── base.css        # Reset e tipografia
│   ├── components.css  # Botões, cards, badges
│   ├── layout.css      # Navbar, hero, sections
│   └── animations.css  # Keyframes e transições
└── js/
    └── main.js         # Interatividade
```

## Roadmap

- [ ] Sistema de autenticação
- [ ] Banco de dados (Prisma/PostgreSQL)
- [ ] Upload de imagens (Cloudinary)
- [ ] Sistema de posts/feed
- [ ] Anime List com API (AniList/MAL)
- [ ] Mensagens em tempo real
- [ ] Watch parties

## Licença

MIT © 2026 Animegram
