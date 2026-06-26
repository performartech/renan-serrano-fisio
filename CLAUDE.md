# CLAUDE.md — Renan Serrano Website

Guia de referência para IAs colaborando neste projeto.

## Sobre o projeto

Landing page profissional para **Renan Serrano**, fisioterapeuta especialista em Distúrbios do Movimento e Reabilitação Neurológica.

Fonte de dados canônica: `renan-serrano-curriculo.md`

## Stack

- HTML5 semântico puro (sem framework)
- CSS custom properties (vars em `:root`)
- JavaScript vanilla (sem bibliotecas além do Lucide)
- Ícones: **Lucide Icons** (CDN) — exceto redes sociais no rodapé, que usam SVGs inline (Lucide removeu ícones de marcas)

## Informações de contato (não alterar sem confirmação)

| Campo | Valor |
|---|---|
| WhatsApp | +55 21 99719-9338 |
| Instagram | https://www.instagram.com/renansserrano/ |
| LinkedIn | https://www.linkedin.com/in/renansilvaserrano/ |
| Facebook | https://www.facebook.com/renansserrano |
| Lattes | http://lattes.cnpq.br/9265149525343877 |
| ORCID | https://orcid.org/0000-0001-8543-573X |

## Domínio

Placeholder atual: `https://renanserrano.com.br`
Antes de publicar, confirmar o domínio real e atualizar:
- `<link rel="canonical">` em index.html
- Todas as tags `og:url` e `og:image`
- `sitemap.xml`
- JSON-LD (`@id` e `url`)

## Decisões técnicas importantes

### CTAs
**Todos** os CTAs apontam para WhatsApp. Cada seção tem uma mensagem contextualizada diferente (consulta geral, domiciliar, videoconferência, palestra).

### Logo do navbar
O tamanho da fonte de "Renan Serrano" é ajustado dinamicamente via JS (`fitLogoName()`) para igualar a largura exata de "Fisioterapeuta Neurofuncional". Não altere o `font-size` base sem retestar.

### Ícones Lucide
O Lucide converte `<i data-lucide="nome">` em `<svg>` via `lucide.createIcons()`. Seletores CSS devem cobrir ambos: `i, svg`. Ex: `.tl-dot i, .tl-dot svg { ... }`.

A CDN do Lucide está carregada no final do `<body>` (não no `<head>`) para não bloquear renderização.

### Imagem do profissional
Arquivo: `assets/img/renan-jaleco-tratada.png` (fundo transparente — PNG com recorte).
Usar `object-fit: contain` (não `cover`) para preservar o recorte.

### Seções e ordem
1. Hero
2. Stats
3. Sobre (`#sobre`)
4. Especialidades (`#especialidades`)
5. Formação (`#formacao`)
6. Palestras (`#palestras`)
7. Atendimento (`#atendimento`)
8. CTA final
9. Footer

### Paleta de cores
```
--primary:       #1d4ed8
--primary-dark:  #1e3a8a
--primary-light: #dbeafe
--secondary:     #0891b2
--whatsapp:      #25d366
--whatsapp-dark: #128c4f
--text-dark:     #0f172a
--text-mid:      #334155
--text-light:    #64748b
--bg:            #ffffff
--surface:       #f8fafc
--border:        #e2e8f0
```

## SEO / AEO

- JSON-LD com schemas: `Person`, `MedicalBusiness`, `FAQPage` — em `<head>`
- Meta tags completas: description, keywords, OG, Twitter Card
- HTML semântico: `<main>`, `<nav aria-label>`, `<article>`, `<address>`
- `sitemap.xml` e `robots.txt` na raiz
- `manifest.json` para PWA

## O que NÃO fazer

- Não adicionar frameworks (React, Vue, etc.) sem necessidade clara
- Não usar `scaleX` em texto — afeta proporções; usar `font-size` dinâmico
- Não colocar scripts de terceiros no `<head>` sem `defer`/`async`
- Não mover CTAs para outro canal além do WhatsApp
- Não remover o `fitLogoName()` sem reimplementar o alinhamento do logo
