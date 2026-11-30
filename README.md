# Portfólio — Gabriel Sales

Site de portfólio feito com **HTML, CSS e JavaScript puro** (sem framework, sem build).
Sou Luciano Gabriel Sales, estudante de Ciência da Computação na CESAR School, em Recife.

## Páginas

| Página | O que tem |
| --- | --- |
| `index.html` | Apresentação, animação de maré no canvas, relógio de Recife e faixa de tecnologias |
| `projetos.html` | Lista de projetos que abrem e fecham (sonder., Bancada Rítmica, EduSkill e LeveMente, App de finanças, Quiz 404, Amalfi Club) |
| `sobre.html` | Texto sobre mim com palavras que acendem ao rolar |
| `contato.html` | E-mail (com botão de copiar), Instagram, LinkedIn e GitHub |
| `404.html` | Página de erro |

## Requisitos atendidos

- **Layout:** Flexbox e CSS Grid em `css/style.css`.
- **Tags semânticas:** `header`, `nav`, `main`, `section`, `footer`, `address`, `h1`/`h2`, `ul`, `button`, `img`.
- **Navegação:** `projetos.html`, `sobre.html` e `contato.html`, além do `index.html`.
- **JavaScript:** `js/script.js` (relógio, canvas, projetos que abrem/fecham, revelação de texto, copiar e-mail e mais).
- **Marcação válida:** conferida no [Markup Validation Service](https://validator.w3.org/).
- **Acessibilidade:** respeita `prefers-reduced-motion`, tem `alt` nas imagens e `aria-*` nos botões.

## Estrutura

```
.
├── index.html
├── projetos.html
├── sobre.html
├── contato.html
├── 404.html
├── css/style.css
├── js/script.js
├── fonts/      (Unbounded e Instrument Sans)
└── img/        (logo da sonder.)
```

## Como rodar

Abra o `index.html` no navegador, ou sirva a pasta:

```bash
python3 -m http.server 8000
```

Depois acesse http://localhost:8000.

## Publicação

GitHub Pages: **Settings → Pages → Deploy from a branch → `main` / `(root)`**.

## Tecnologias

HTML5, CSS3 (Flexbox, Grid, animações), JavaScript (Canvas 2D, IntersectionObserver, Intl).
