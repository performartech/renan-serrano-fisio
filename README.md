# Renan Serrano — Site Profissional

Landing page profissional para Renan Serrano, fisioterapeuta especialista em Distúrbios do Movimento e Reabilitação Neurológica.

## Como rodar

Não há dependências, build ou servidor necessário. Basta abrir `index.html` no navegador.

Para desenvolvimento local com live-reload, use a extensão **Live Server** no VS Code.

## Estrutura de arquivos

```
renan-serrano/
│
├── index.html                          # Página principal (único HTML)
├── manifest.json                       # PWA manifest
├── sitemap.xml                         # Sitemap para indexação
├── robots.txt                          # Instruções para crawlers
│
├── assets/
│   ├── favicon.svg                     # Ícone da aba (Lucide brain, azul)
│   └── img/
│       ├── renan-jaleco.png            # Foto original
│       └── renan-jaleco-tratada.png    # Foto com fundo removido (em uso)
│
├── renan-serrano-curriculo.md          # Currículo Lattes convertido para Markdown
│                                       # Fonte de dados canônica para conteúdo do site
│
├── CLAUDE.md                           # Guia para IAs colaborando no projeto
└── README.md                           # Este arquivo
```

## Seções do site

| Âncora | Conteúdo |
|---|---|
| `#sobre` | Bio, credenciais e filiações científicas |
| `#especialidades` | 6 cards de especialidades clínicas |
| `#formacao` | Timeline acadêmica + projetos de pesquisa |
| `#palestras` | 6 palestras recentes com CTA para convite |
| `#atendimento` | Domiciliar (Centro/Zona Sul RJ) e Videoconferência |

## Tecnologias

- **HTML5** semântico puro
- **CSS** com custom properties (sem pré-processador)
- **JavaScript** vanilla
- **Lucide Icons** via CDN (ícones gerais)
- **SVGs inline** para ícones de redes sociais (Instagram, LinkedIn, Facebook, WhatsApp)

## SEO / AEO

- JSON-LD estruturado: `Person`, `MedicalBusiness`, `FAQPage`
- Open Graph e Twitter Card
- `sitemap.xml` + `robots.txt`
- HTML semântico com `<main>`, `<article>`, ARIA labels
- Imagens com `alt` descritivo e `loading="lazy"`
- Script Lucide carregado no final do `<body>` (não bloqueia renderização)

## Antes de publicar

- [ ] Confirmar o domínio real e substituir `renanserrano.com.br` em:
  - `<link rel="canonical">` no `index.html`
  - Tags `og:url` e `og:image`
  - JSON-LD (`@id`, `url`)
  - `sitemap.xml`
- [ ] Gerar imagem OG dedicada (1200×630px) e atualizar `og:image`
- [ ] Adicionar foto real do profissional (substituir placeholder)
- [ ] Configurar headers de cache no servidor (recomendado: 1 ano para assets com hash, `no-cache` para HTML)
- [ ] Ativar HTTPS
- [ ] Registrar no Google Search Console e submeter sitemap
