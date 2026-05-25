# Hanna Pilates — Site institucional (one-pager)

**Data:** 2026-05-25
**Tipo:** Site institucional / landing page de captação
**Estado:** Design aprovado — pronto para virar plano de implementação

---

## 1. Contexto

Hanna Pilates é um estúdio de pilates em Fazenda Rio Grande (PR) conduzido por uma fisioterapeuta. Atende público de 16 a 60 anos. Hoje a presença digital é apenas o Instagram `@hannapilates.fisioterapia`. O site é a primeira tentativa de uma plataforma própria — uma página única que apresente o trabalho e direcione o visitante para iniciar conversa via WhatsApp.

A pessoa que está pedindo o site (parceiro/responsável técnico) tem acesso direto à Hanna e vai validar com ela em uma call os textos densos e refinamentos de copy depois da primeira versão.

## 2. Objetivos

**Primário:** Fazer o visitante ter vontade de conhecer o estúdio e iniciar conversa pelo WhatsApp.

**Secundários:**
- Mostrar credibilidade (fisioterapeuta + estúdio equipado)
- Apresentar as modalidades (solo, aparelhos, aéreo)
- Facilitar o "como chegar" (mapa + endereço clicável)
- Funcionar bem no celular (a maioria do tráfego virá do Instagram)

**Não é objetivo:** vender pacotes online, agendar aulas pelo site, manter blog, hospedar conteúdo educativo extenso.

## 3. Decisões consolidadas

| Tópico | Decisão | Razão |
|---|---|---|
| Posicionamento | Híbrido | Hero acolhedor + seção Sobre destaca a credencial de fisioterapeuta. Cobre quem busca tratamento E quem busca bem-estar sem comprometer nenhum dos públicos. |
| Direção visual | Orgânico botânico | Fundo papel off-white, traços de folhas/lótus inspirados na parede do estúdio, tipografia serifada. Bate forte com o briefing "traços suaves e elegantes que transmitam paz". |
| Captura de lead | Só WhatsApp | Botão flutuante + CTAs múltiplos ao longo da página, todos com mensagem pré-preenchida. Sem formulário (menos fricção, conversão maior). |
| Modalidades | Solo, Aparelhos, Aéreo | Confirmadas pelas fotos do Instagram. Especializações (gestantes, pós-cirúrgico, etc.) entram como placeholders em "Para quem é" e serão refinadas após call com a Hanna. |
| Fotos | Instagram como placeholder | Selecionar 4-6 melhores fotos do feed atual para nomear como assets. Trocar por sessão profissional no futuro sem mexer no layout. |
| Tech | HTML/CSS/JS estático | One-pager sem necessidade de CMS. Sem custos mensais, sem manutenção, deploy direto. |
| Hospedagem | Netlify ou Vercel (free tier) | Deploy via drag-and-drop ou git. Suporta domínio próprio quando a Hanna quiser. |

## 4. Identidade visual

**Paleta:**
- `#0F4F4A` — teal escuro (texto principal, CTAs, headings)
- `#2A9D8F` — verde-petróleo (acentos, links, detalhes do logo)
- `#E9F3F1` — verde claro / fundo de bloco secundário
- `#FDFBF7` — off-white / fundo principal (sensação papel)
- `#1A3733` — quase preto (texto longo)
- `#5A6F6B` — cinza esverdeado (texto secundário)

**Tipografia:**
- Headings: serifada elegante — `Cormorant Garamond` ou `Playfair Display` (Google Fonts, peso 400/500)
- Body: sans-serif limpa — `Inter` ou `Nunito` (peso 300/400)
- Labels/etiquetas: caixa alta com tracking, sans-serif

**Motivo gráfico recorrente:** traços botânicos em SVG (folhas, ramos finos, lótus estilizado) em opacidade baixa como decoração de fundo das seções. Inspirado na parede do estúdio.

**Tom de voz:** Acolhedor, direto, sem jargão clínico. Frases curtas. Pode usar primeira pessoa do plural ("aqui no estúdio...") em alguns momentos.

## 5. Estrutura da página

Página única, 8 seções na ordem abaixo, com âncoras para navegação suave.

### 5.1 Hero
- Logo Hanna Pilates no topo
- Headline serifada grande: "Movimento que respira com você." (placeholder, refinar com a Hanna)
- Sub-headline: "Pilates conduzido por fisioterapeuta em Fazenda Rio Grande."
- CTA primário: "Agendar uma conversa" → abre WhatsApp
- Imagem de destaque: foto do estúdio com logo na parede (do Instagram)
- Decoração: traços botânicos sutis no fundo

### 5.2 Sobre a Hanna
- Layout duas colunas (no mobile, empilha)
- Foto vertical da Hanna (placeholder)
- Texto curto: formação como fisioterapeuta + filosofia do trabalho + anos de experiência. **Conteúdo virá da call.**
- Selo visual: "Fisioterapia + Pilates"

### 5.3 Modalidades
- Três cards em grid (no mobile, empilha em 1 coluna)
- Cards: **Pilates Solo**, **Pilates com Aparelhos**, **Pilates Aéreo**
- Cada card: foto + nome + 2-3 linhas de descrição + ícone botânico
- Descrições com placeholders genéricos honestos, refinar após call

### 5.4 Para quem é
- Grid de 4-6 "indicações" como cards leves
- Placeholders: postura, dor crônica, gestantes, pós-cirúrgico, mobilidade/idosos, força e flexibilidade
- **Conteúdo a confirmar com a Hanna** — não inventar especialidades que ela não atende

### 5.5 Por que pilates
- Bloco educativo curto: 3-4 benefícios principais
- Placeholders: postura, força profunda (core), consciência corporal, alívio de dor
- Cada benefício com mini-ícone botânico/SVG
- Texto curto (1-2 linhas por item)

### 5.6 Galeria do estúdio
- Grid de 4-6 fotos do espaço
- Sugestões de seleção: parede botânica, equipamentos (Cadillac/Reformer), tiras aéreas turquesa, plano geral do estúdio
- Lightbox opcional (não bloqueante — pode ficar pra v2)

### 5.7 Como chegar
- Layout duas colunas (mobile empilha)
- Coluna esquerda: endereço completo, CTA "Abrir no Google Maps", referências curtas (sala 9, bairro Iguaçu)
- Coluna direita: Google Maps embed (iframe)
- Endereço oficial: **R. Manoel Claudino Barbosa, 1934 — Sala 9 — Iguaçu, Fazenda Rio Grande — PR, 83833-080**

### 5.8 Contato final
- Headline curto reforçando convite ("Vem conhecer o estúdio.")
- Três blocos clicáveis:
  - WhatsApp: `https://wa.me/5541999020565?text=Oi%20Hanna%2C%20vi%20seu%20site%20e%20queria%20conhecer%20o%20est%C3%BAdio`
  - Instagram: `https://www.instagram.com/hannapilates.fisioterapia/`
  - Telefone: `tel:+5541999020565` — exibido como (41) 99902-0565
- Rodapé minimalista: endereço resumido + © Hanna Pilates

### 5.9 Persistente — botão flutuante WhatsApp
- Canto inferior direito, presente em todas as seções
- Verde WhatsApp (`#25D366`) com ícone
- Mesma URL do CTA do hero (com mensagem pré-preenchida)
- Acessível por teclado, com `aria-label`

## 6. Arquitetura técnica

**Stack:** HTML5 + CSS3 (sem framework) + JS vanilla mínimo (smooth scroll, lightbox opcional, animações de entrada leves).

**Estrutura de arquivos:**

```
hanna-pilates/
├── index.html
├── assets/
│   ├── css/
│   │   └── style.css
│   ├── js/
│   │   └── main.js
│   ├── images/
│   │   ├── hero-studio.jpg          (substituir pela foto real)
│   │   ├── hanna-portrait.jpg       (substituir)
│   │   ├── modalidade-solo.jpg
│   │   ├── modalidade-aparelhos.jpg
│   │   ├── modalidade-aereo.jpg
│   │   ├── gallery-01.jpg ... gallery-06.jpg
│   │   └── logo.svg                 (ou .png se não tiver vetor)
│   └── svg/
│       └── botanical-*.svg          (decorações reutilizáveis)
├── docs/
│   └── superpowers/specs/2026-05-25-hanna-pilates-design.md
├── .gitignore
├── README.md
└── netlify.toml (ou vercel.json, definir no plano)
```

**Razões para essa organização:**
- `assets/` separa o que é binário/estilo do `index.html` que é o "ponto de entrada"
- Nomes de imagens descritivos pra Hanna conseguir substituir sem perder o que é cada arquivo
- Sem build step — abrir `index.html` no navegador roda 100% do site (favorece dev e debug)

**Bibliotecas externas (CDN, leves):**
- Google Fonts (Cormorant Garamond + Inter)
- Nenhuma outra. Sem jQuery, sem framework CSS, sem analytics no primeiro deploy (pode entrar depois)

## 7. Comportamento e responsividade

**Mobile-first.** Quebras principais:
- ≤640px: layout em coluna única, hero com altura otimizada (sem cortar foto)
- 641–1024px: tablets — grids de 2 colunas quando aplicável
- ≥1025px: desktop — grids de 3 colunas em modalidades e galeria

**Performance:**
- Imagens em formato moderno (WebP com fallback JPG) ou pelo menos JPG otimizado <200KB cada
- `loading="lazy"` em imagens abaixo do hero
- Fontes carregadas com `font-display: swap`
- Sem JS bloqueante no <head>

**Acessibilidade (mínimo):**
- Contraste AA em texto (paleta já atende em teal escuro sobre off-white)
- `alt` em todas as imagens
- Ordem de heading lógica (h1 único no hero)
- WhatsApp flutuante com `aria-label="Conversar pelo WhatsApp"`

**SEO básico:**
- `<title>` e meta description em português
- Open Graph tags pra preview no Instagram/WhatsApp
- Schema.org `LocalBusiness` com endereço e telefone
- Sitemap simples + robots.txt

## 8. Conteúdo pendente da call com a Hanna

Itens com placeholder no código que devem ser revisados antes do deploy final:

1. Headline do hero
2. Texto da seção "Sobre a Hanna" (formação, anos, filosofia)
3. Descrição de cada modalidade
4. Lista real de "Para quem é"
5. Benefícios em "Por que pilates" (validar quais ressoam mais com a comunicação dela)
6. Quais 4-6 fotos exatas usar na galeria
7. Confirmação se há horário fixo de atendimento a exibir (ou se prefere deixar de fora)

## 9. Fora do escopo (v1)

Coisas que não entram nesta versão, mas podem ser v2:
- Depoimentos/avaliações de alunos
- Tabela de preços/planos
- Blog ou artigos
- FAQ
- Formulário de contato (decidimos só WhatsApp)
- Página de agendamento online
- Pixel de Facebook ou Google Analytics (entra após primeiro deploy validado)

## 10. Critérios de "pronto"

A v1 está pronta quando:
- [ ] Todas as 8 seções renderizam corretamente em mobile (iPhone SE até iPhone 15 Pro Max) e desktop
- [ ] Botão flutuante de WhatsApp abre conversa com mensagem pré-preenchida em iOS, Android e desktop
- [ ] Mapa embed mostra o endereço correto e o link "Abrir no Google Maps" funciona
- [ ] Lighthouse: Performance ≥85, Accessibility ≥90, SEO ≥90 (mobile)
- [ ] Site funciona com JavaScript desabilitado (degradação graciosa — CTAs ainda são links válidos)
- [ ] Placeholders de imagens substituíveis sem editar HTML (só trocar arquivo na pasta)
- [ ] Deploy de teste no Netlify/Vercel acessível por URL pública
