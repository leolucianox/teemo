# TEEMO — O Explorador Veloz

Landing page single-page temática do campeão Teemo de League of Legends.
Construída com **Astro 4**, **GSAP + ScrollTrigger** e CSS puro com Design System próprio.

---

## Início rápido

```bash
npm install
npm run dev
```

Acesse [http://localhost:4321](http://localhost:4321) no navegador.

### Outros comandos

| Comando           | Ação                                 |
|-------------------|--------------------------------------|
| `npm run dev`     | Inicia servidor de desenvolvimento   |
| `npm run build`   | Gera build de produção em `dist/`    |
| `npm run preview` | Pré-visualiza o build de produção    |

---

## Estrutura do projeto

```
teemo-landing/
├── public/
│   └── images/
│       ├── teemo/      ← arte base e splash do campeão
│       ├── mapas/      ← imagens do Summoner's Rift
│       └── skins/      ← imagens das skins
├── src/
│   ├── styles/
│   │   └── tokens.css  ← Design System centralizado
│   ├── components/
│   │   ├── Navbar.astro
│   │   ├── Hero.astro
│   │   ├── Overview.astro
│   │   ├── Abilities.astro
│   │   ├── Gallery.astro
│   │   ├── Lore.astro
│   │   └── Footer.astro
│   ├── layouts/
│   │   └── Layout.astro
│   └── pages/
│       └── index.astro
├── astro.config.mjs
└── package.json
```

---

## Gerenciar imagens

As imagens são servidas diretamente da pasta `public/images/` e organizadas em **três categorias**:

### Pasta `public/images/teemo/`
Arte base e splash art do campeão Teemo, além dos ícones das habilidades.

**Arquivos esperados (já incluídos):**
- `teemo-base.jpg` — arte base oficial
- `teemo-lol.png` — splash art principal (usada no Hero)
- `teemo-p.png` — ícone da passiva (Camuflagem)
- `teemo-q.png` — ícone do Q (Dardo Cegante)
- `teemo-w.png` — ícone do W (Mover-se Rápido)
- `teemo-e.png` — ícone do E (Toxibolinha)
- `teemo-r.png` — ícone do R (Cogumelo Nefasto)

### Pasta `public/images/mapas/`
Imagens do mapa Summoner's Rift / Fenda do Invocador.

**Arquivos incluídos:**
- `mapa.jpg`, `mapa2.jpg`, `mapa3.webp`

### Pasta `public/images/skins/`
Imagens das skins do Teemo. Exibidas na galeria com filtro de abas e marquee horizontal.

**Arquivos incluídos:**
- `teemo-capeteemo.jpg`, `teemo-skins.png`, `teemo-skins-2.png`

### Como adicionar novas imagens

1. Coloque o arquivo na pasta correspondente dentro de `public/images/`.
2. Edite o componente `src/components/Gallery.astro`.
3. Encontre o objeto `images` no frontmatter e adicione a entrada:

```ts
// Exemplo: adicionar nova skin
skins: [
  // ...existentes...
  { src: '/images/skins/nova-skin.jpg', alt: 'Teemo Nova Skin', caption: 'Nova Skin' },
],
```

4. Para imagens da galeria de Teemo, edite `images.teemo`.
5. Para mapas, edite `images.mapas`.

**Formatos recomendados:** `.webp` (melhor compressão), `.jpg` (fotos), `.png` (arte com transparência).

---

## Design System

Todos os tokens de design estão centralizados em `src/styles/tokens.css`.

**Principais tokens:**

| Token | Valor | Uso |
|-------|-------|-----|
| `--teemo-gold` | `#C9A23B` | Títulos, bordas nobres |
| `--teemo-red` | `#C0392B` | CTA principal |
| `--magic-poison` | `#7FB539` | Ícones de habilidades, ênfase |
| `--bg-forest-deep` | `#0F1410` | Fundo principal |
| `--text-primary` | `#F2EFE4` | Texto sobre fundo escuro |

**Tipografia:**
- Títulos (H1/H2): **Cinzel** em dourado
- Subtítulos/Botões (H3/H4): **Oswald**
- Corpo: **Inter**

---

## Animações (GSAP)

As animações são configuradas em `src/pages/index.astro` via `<script>`:

- **Parallax do Hero**: a splash art do Teemo se move suavemente no scroll
- **Reveals on-scroll**: elementos com classe `.reveal` entram com fade + translateY
- **Stagger cards**: habilidades e cards de visão geral animam em cascata
- **Marquees**: skins (Galeria) e fatos (Lore) rodam em loop infinito via CSS

Todas as animações respeitam `prefers-reduced-motion`.

---

## Tecnologias

- [Astro 4](https://astro.build/) — framework SSG/SSR
- [GSAP 3](https://gsap.com/) + ScrollTrigger — animações
- Google Fonts — Cinzel, Oswald, Inter
- CSS puro com variáveis (sem frameworks de UI)

---

*© 2024 Teemo Fan Page. Não afiliado à Riot Games. League of Legends é marca registrada da Riot Games, Inc.*
