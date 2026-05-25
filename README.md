# Hanna Pilates — site institucional

Site single-page do estúdio Hanna Pilates (Fazenda Rio Grande, PR).

## Stack
HTML5 + CSS3 + JS vanilla. Sem build step.

## Como rodar local
Abrir `index.html` em qualquer navegador. Para um servidor local (recomendado pra testar fonts/embed):

```bash
npx serve .
```

## Como trocar fotos
Substituir os arquivos em `assets/images/` mantendo o mesmo nome. O HTML não precisa ser editado.

| Arquivo | O que é | Tamanho mínimo |
|---|---|---|
| `hero-studio.jpg` | Hero — estúdio com logo na parede | 1600px de largura |
| `hanna-portrait.jpg` | Retrato da Hanna (vertical) | 1200x1500 |
| `modalidade-solo.jpg` | Card — pilates solo | 1000x1000 |
| `modalidade-aparelhos.jpg` | Card — aparelhos (Cadillac/Reformer) | 1000x1000 |
| `modalidade-aereo.jpg` | Card — pilates aéreo (tiras) | 1000x1000 |
| `gallery-01.jpg` ... `gallery-06.jpg` | Galeria do estúdio | 800x800 |

Formato recomendado: JPG ou WebP otimizados (<200KB cada).

Arquivos `.placeholder.txt` podem ser deletados após colocar as fotos reais.

## Como editar textos
Todo o conteúdo está em `index.html`. As decisões de design vivem em `assets/css/tokens.css` (cores, fontes, espaçamento).

## Deploy

### Opção 1 — Netlify (drag and drop)
1. Acessar https://app.netlify.com/drop
2. Arrastar a pasta inteira do projeto
3. Pronto — URL gerada automaticamente

### Opção 2 — Netlify (via git)
1. Subir o repositório no GitHub
2. Netlify → "Add new site" → "Import from git" → escolher repo
3. Build settings: deixar vazio (não há build). Publish directory: `.`

### Opção 3 — Vercel
1. `npx vercel` na raiz do projeto
2. Aceitar os defaults

## Domínio
Comprar em registro.br ou similar. Apontar para Netlify/Vercel via DNS conforme instruções do provedor.

## Decisões de design
Spec completo em `docs/superpowers/specs/2026-05-25-hanna-pilates-design.md`.

## Conteúdo pendente
Após call com a Hanna, refinar:
- Headline do hero
- Texto da seção "Sobre"
- Descrições das modalidades
- Lista real de "Para quem é"
- Quais 4-6 fotos exatas usar na galeria
