# Mandart Studio: landing page

Página única do studio de cílios e sobrancelhas da Amanda Lima, em Taguatinga Sul, DF. Ela tem um objetivo: a cliente tocar em um botão do WhatsApp. Pense primeiro no celular.

Fale com o Caio em português do Brasil.

## Como o projeto funciona

- Site estático, sem build e sem dependências. HTML, CSS e JavaScript ficam em `index.html`.
- O GitHub Pages publica a branch `main`. **Tudo que entra na `main` vai para o ar.** Trabalhe em outra branch, mostre o que mudou e só junte ou envie depois do ok do Caio.
- Endereço: https://ca1o777.github.io/mandart-studio/
- Para ver no computador: `npx serve .` e abra o endereço que aparecer.

## Arquivos

| Arquivo | O que é |
|---|---|
| `index.html` | A página inteira |
| `images/hero.jpg` | Retrato da Amanda, na abertura |
| `images/resultado-*.jpg` | Resultados de clientes |
| `images/olho.webp` | Base do olho interativo do visagismo; os cílios são desenhados pelo JavaScript |
| `fonts/` | Letras do site, com a licença de cada uma. São os arquivos do Google Fonts, guardados aqui para a página não esperar por ele |
| `compartilhar.jpg` | Imagem que aparece quando alguém envia o link (1200 × 630) |
| `ig/index.html` | Atalho da bio do Instagram. Não ponha o Google Analytics aqui, senão a visita conta duas vezes |

## Não mude sem pedido do Caio

- Textos, preços, horários, telefone e mensagens do WhatsApp. Foram conferidos em 23/12/2026.
- Cores, fontes e fotos. Não use foto de banco de imagens nem gerada por IA, e não retoque cílio, pele ou olho.
- Não invente avaliação, número, prazo, promoção nem vaga.

### Preços conferidos

- **Cílios:** Volume brasileiro R$ 145 · Volume egípcio R$ 145 · Efeito sirena R$ 150 · Volume brasileiro marrom R$ 155 · Mega egípcio R$ 160 · Fox Eyes R$ 170 · Fox Eyes marrom R$ 175 · Efeito Kim R$ 180 · Brasileirão, maior durabilidade (+30 dias) R$ 210 · Mega egípcio, maior durabilidade (+30 dias) R$ 210 · Mega Fox R$ 210
- **Sobrancelhas:** Design de sobrancelha R$ 35 · Design com henna R$ 50 · Brow lamination R$ 120
- **Curso Lash Designer:** Básico, sem material, R$ 900 · Completo, com kit de material, R$ 1.400

### Cores e fontes

As cores são variáveis no começo do CSS. Use as variáveis, não códigos soltos.

| Uso | Cor |
|---|---|
| `--fundo` | `#f7f0ea` |
| `--texto` e `--texto-suave` | `#2b1d1e` e `#5c4a45` |
| `--destaque` | `#8c5f52` |
| `--realce` | `#e8c4bb` |
| `--painel` | `#241718` |
| `--whatsapp-botao` | `#15803f`, só nos botões do WhatsApp |
| `--preto` e `--ouro` | `#0e0b0b` e `#debf8a`, só na seção do curso |

Títulos em Cormorant Garamond e textos em Karla.

### Visual

- O retrato da Amanda abre a página, porque é ela quem atende.
- Os cílios desenhados (topo, fim da página e olho do visagismo) e as cores acima ficam. A troca de visual pedida em 24/12/2026 vale só para os stories.
- Cada seção tem forma e tamanho próprios. Não volte com o que saiu por parecer genérico: etiqueta em maiúsculas acima do título, ✦, cartões iguais lado a lado, moldura em arco, números 1-2-3, brilho e sombra.
- Itálico só em "Studio", na assinatura e em frases inteiras.

## O que muda com o tempo, e onde trocar

| Mudou | Troque em |
|---|---|
| Preço | Seção `#precos` (ou `#curso`) e a lista deste arquivo. Se for o menor ou o maior preço dos serviços, também o `priceRange` nos dados para o Google |
| Horário | `.horas`, no fechamento, e `openingHoursSpecification` nos dados para o Google |
| Telefone | Os 4 links `wa.me` e `telephone` nos dados para o Google |
| Nota e total do Google | `.nota`, na seção `#avaliacoes` |
| Próxima turma do curso | Modelo em comentário, na seção `#curso` |
| Endereço do site | `canonical`, `og:url`, `og:image`, dados para o Google e `ig/index.html` |

## Google Analytics

- Etiqueta `G-8N4GVZJDB7`, só no `index.html`.
- Cada clique em botão do WhatsApp envia o evento `clique_whatsapp` com o parâmetro `local`: `topo`, `curso`, `final` ou `barra_fixa`. O valor vem do `data-local` do botão, então todo botão novo precisa do seu.

## Confira antes de entregar

- 320, 390, 768, 1280 e 1920 px de largura, sem rolagem para o lado.
- O botão fixo do celular some quando outro botão do WhatsApp está na tela.
- O olho do visagismo funciona por toque, pelas setas do teclado e com movimento reduzido.
- Contraste mínimo de 4,5:1 no texto e 3:1 em letra grande, foco visível e texto alternativo nas fotos.

## Para usar esta página como modelo de outro cliente

Crie outro repositório. Troque textos, preços, fotos, cores, telefone, mensagens, etiqueta do Analytics, dados para o Google, `canonical`, `compartilhar.jpg` e o atalho `ig/`. Não leve fotos, avaliações, retrato nem nome do Mandart Studio.
