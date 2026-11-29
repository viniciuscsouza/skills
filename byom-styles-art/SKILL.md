---
name: byom-styles-art
description: "Use quando o humano pedir uma imagem com estilo de arte: 'gere no estilo aquarela', 'faz em oil painting', 'aplica estilo risograph', 'quero com cara de foto bokeh', 'estilos de arte'. Monta o prompt de estilo (meio, material, fotografia, luz, paleta) a partir do catálogo de 70+ estilos e entrega o prompt pronto para a skill byom-image."
license: MIT
metadata:
  author: Vinicius C. Souza
  version: "1.0.0"
---

# byom-styles-art

Escreve o **prompt de estilo** que faz a imagem sair com a cara que o humano pediu. Não chama o endpoint: quem gera é a skill `byom-image`, que tem o contrato de `POST /v1/images/generations`. Esta skill cuida do texto, da escolha do estilo e da iteração.

O vocabulário vem de duas fontes: [70+ AI art styles to use in your AI prompts](https://zapier.com/blog/ai-art-styles/) (Zapier, consultado em 29/11/2026), que organiza estilo em **meio**, **material**, **estilo fotográfico**, **luz** e **cor/paleta**, e [60 tipos de estilos de imagem para pedir a IA](https://conectividadeconsciente.com.br/60-tipos-de-estilos-de-imagem-para-pedir-a-ia/) (Conectividade Consciente, consultado em 29/11/2026), que acrescenta **movimentos e épocas**, **técnica digital**, **animação e quadrinhos** e **artistas e designers**. Catálogo completo, 125 estilos, em `references/catalogo.md`.

## Quando usar

- O humano nomeia um estilo: "aquarela", "óleo", "risograph", "bokeh", "neon", "golden hour".
- O humano descreve a sensação e quer uma direção: "algo artesanal", "cara de filme antigo", "brutal", "fofo".
- O humano pede variações de estilo da mesma imagem, ou pergunta quais estilos existem.

Não use para: prompt sem estilo nenhum (vai direto para `byom-image`), edição de imagem existente, e não use para inventar parâmetro de API. Contrato do endpoint é assunto de `byom-image`.

## A gramática do prompt

Cinco eixos de decisão. Um termo por eixo, dois ou três no total: mais que isso o modelo dilui tudo. O catálogo abre mais três seções (movimento e época, técnica digital, animação e quadrinhos) que entram **no lugar** do meio quando o pedido é de um movimento ou de um acabamento digital, não junto com ele.

```
<sujeito>, <meio ou material>, <termo de fotografia ou luz>, <paleta>
```

| Eixo | Como escreve | Exemplos |
|---|---|---|
| Sujeito | concreto, singular, com contexto e fundo | `a single red apple on a wooden table` |
| Meio | a técnica, isolada e no fim da cláusula | `watercolor`, `risograph`, `charcoal`, `oil painting` |
| Material | `made of <material>` quando o sujeito é feito dele | `made of light`, `made of crystals`, `porcelain`, `wood` |
| Fotografia / luz | o enquadramento e a luz, sem repetir uma na outra | `extreme close-up`, `low angle photograph`, `golden hour`, `volumetric lighting through fog` |
| Paleta | tom geral ou cor nomeada | `cool tones`, `jewel tones`, `saffron yellow`, `grayscale` |

Substitutos do eixo do meio, quando o pedido é outro:

| Em vez do meio | Use | Exemplos |
|---|---|---|
| movimento ou época | o nome do movimento, e às vezes ano e lugar | `art nouveau poster, 1900`, `ukiyo-e`, `cyberpunk` |
| técnica digital | o nome do acabamento digital | `pixel art`, `low poly`, `vector art`, `isometric`, `3D render` |
| animação ou quadrinho | o nome da escola | `Studio Ghibli style`, `comic book style`, `manga black and white` |
| autor | `in the style of <nome>`, no fim da frase | `in the style of Gustav Klimt`, `Basquiat style` |

Regras que valem para os dois catálogos:

- **Mantenha o termo em inglês.** `risograph` é termo, `risografia` não é. Traduzir a palavra de estilo quebra o efeito, porque o modelo aprendeu o rótulo em inglês.
- **Uma decisão por eixo.** Dois meios ao mesmo tempo (`watercolor` e `oil painting`) produzem uma média sem graça em vez de uma mistura; duas luzes fazem o modelo escolher uma ao acaso.
- **`made of X` é para material impossível**, não para material comum: `made of bubbles` funciona, `made of wood` soa como peça de marcenaria, e aí `wooden, carved` diz melhor.
- **Menos é mais.** Dois termos bons vencem cinco termos medianos. Se a imagem sair fraca, troque um termo, não acrescente três.

## Fluxo

1. **Sujeito primeiro.** Se o pedido não diz o que aparece, pergunte antes de escolher estilo: estilo sem sujeito não tem onde aplicar.
2. **Uma rodada de perguntas**, três itens, recomendação primeiro:
   - **Direção de estilo** com três opções concretas do catálogo, por exemplo `watercolor` (leve, artesanal) · `risograph` (impresso, vibrante) · `bokeh photograph` (fotográfico, suave).
   - **Paleta ou luz** que combine com a direção, ou "o padrão do estilo".
   - **Ocasião**: uso na tela, impressão, capa, ícone. Muda resolução e contraste, e a resolução quem resolve é `byom-image`.
3. **Monte o prompt** e mostre a versão final ao humano, em uma linha, antes de gastar GPU: geração custa de 45 s a 2 min.
4. **Gere pela `byom-image`**: ela pergunta resolução, passos e guidance, chama o endpoint, decodifica o PNG e entrega o arquivo.
5. **Itere por um eixo só.** Se não agradou, mude uma coisa e diga o que mudou: `made it risograph instead of watercolor` ou `same prompt, golden hour instead of neon`. Trocar tudo de uma vez apaga a informação de qual termo funcionou.
6. **Registre o que funcionou** no fim: prompt final, estilo, parâmetros. É o que permite repetir a série depois.

## Escolher por intenção

| O humano quer | Puxar de |
|---|---|
| produto, foto de catálogo | material (`porcelain`, `glass`, `metal`) + luz (`softbox lighting`, `studio lighting`) |
| retrato com clima | fotografia (`high key`, `low key`, `extreme close-up`) + luz (`chiaroscuro`, `golden hour`) |
| pôster, capa, identidade | meio (`risograph`, `screen-print`-like via `stencil`, `collage`) + paleta (`jewel tones`, `primary colors`) |
| algo surreal ou impossível | material (`made of light`, `made of bubbles`, `made of crystals`) |
| cena com história, cinema | fotografia (`dutch angle`, `low angle`) + luz (`volumetric lighting through fog`, `backlighting`) |
| textura tátil, artesanal | meio (`charcoal`, `ink wash`, `quilling`, `marker illustration`, `stippling`) |
| cara de época ou movimento | movimento (`art nouveau`, `art deco`, `baroque`, `ukiyo-e`) |
| referência a um artista | `in the style of <nome>`, um só, e o estilo geral do movimento junto |
| jogo, ícone, interface | técnica digital (`pixel art`, `low poly`, `vector art`, `isometric`, `flat design`) |
| cara de desenho animado | `Studio Ghibli style`, `Pixar style`, `comic book style`, `manga black and white` |
| minimalismo | `stencil` ou `black and white photography` + `grayscale` |

## Armadilhas

- **Estilo não conserta sujeito ruim.** "a beautiful thing" com `oil painting` continua vago: o modelo precisa de algo concreto para pintar.
- **Texto na imagem continua ruim.** Se o pedido envolve letra, palavra ou número, avise que o modelo erra ortografia e ofereça gerar sem texto e compor depois.
- **Não empilhe termo de meio com termo de render.** `3D render` e `watercolor` juntos brigam pelo acabamento; escolha um.
- **O mesmo termo rende diferente em cada gerador.** O artigo testou em Midjourney; aqui o motor é o `sd-server` do byom, e alguns termos rendem menos. Se um termo não pegar, troque por um vizinho do mesmo eixo antes de desistir do estilo.
- **Um movimento por imagem.** `baroque` e `cyberpunk` juntos não viram fusão, viram genérico: escolha a época e use luz e cor para dar o tempero.
- **Nome de artista vivo**: o gerador pode recusar e o uso é eticamente discutível. Descreva o traço (`sans-serif, negative space, two flat colors`) em vez do nome. Artista morto e histórico funciona como atalho (`van Gogh style`), mas imita o traço, não a obra: peça "no estilo de", não "a Noite Estrelada".
- **Designer gráfico puxa tipografia**, e o modelo escreve texto errado. Se o pedido é um cartaz de designer, gere a imagem com espaço reservado e componha o texto depois.
- **Técnica digital e meio tradicional brigam** (`pixel art` + `watercolor`, `low poly` + `oil painting`): o acabamento de um apaga o outro, como na tabela de conflitos de `references/composicao.md`.
- **Estilo fora do catálogo** pode ser usado, mas diga que é extensão: nome do movimento (art nouveau, bauhaus) e uma palavra de meio costumam bastar.
- **Não invente parâmetro.** `--style`, `--stylize`, `--ar` são flags de outro produto, não deste contrato.

## Detalhes

- `references/catalogo.md`: 125 estilos de arte das duas fontes, em 8 seções (meio, material, fotografia, luz, cor, movimento/época/autor, técnica digital, animação), com o exemplo original quando existe e uma linha de efeito prático em cada um.
- `references/composicao.md`: receitas prontas por tipo de imagem, tabela de combinações que brigam, protocolo de iteração e checklist antes de mandar gerar.
