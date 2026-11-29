# Composição e receitas

Como transformar a escolha de estilo em prompt pronto para a skill `byom-image`.

## Molde

```
<sujeito concreto>, <contexto ou fundo>, <meio ou material>, <fotografia ou luz>, <paleta>
```

Preencha da esquerda para a direita e corte do fim: se o prompt ficar com mais de ~25 palavras, o sujeito já está perdido no meio.

## Receitas prontas

Troque o que está entre colchetes. O resto vai como está.

### Produto, foto de catálogo

```
a [product] on a plain [color] background, studio lighting, softbox lighting, sharp focus, no text
```

Estilo: material + luz. Sem paleta forte, para não competir com o produto.

### Retrato com clima

```
a [person description] in [setting], extreme close-up, low key photograph, chiaroscuro, [palette]
```

Estilo: fotografia + luz. `high key photograph` no lugar de `low key` inverte o clima.

### Pôster, capa, identidade

```
a [subject] as a poster, risograph, primary colors, paper grain, bold flat shapes
```

Estilo: meio + paleta. `stencil` ou `collage` trocam o acabamento sem sair do cartaz.

### Cena surreal

```
a [object] made of [light / bubbles / crystals / water], [setting], volumetric lighting, [palette]
```

Estilo: material impossível + luz. Um material só: dois viram sopa.

### Foto de viagem com história

```
a [scene] in [place], low angle photograph, golden hour, warm tones
```

Estilo: enquadramento + luz natural. `blue hour` e `cool tones` dão a versão fria.

### Textura artesanal

```
a study of [subject], ink wash, [charcoal / quilling], heavy paper texture, grayscale
```

Estilo: meio + paleta neutra, para a textura aparecer.

### Ícone ou ilustração de interface

```
a [object] icon, stencil, two colors, flat, centered, plain background
```

Estilo: meio chapado. Peça fundo liso: ícone com cena atrás não recorta. A versão digital direta: `a [object] icon, flat design, vector art, two colors`.

### Cara de época

```
a [subject], [movement], [year or place], [photography or lighting term], [palette]
```

Exemplo: `a woman in a long coat, art nouveau poster, 1900, Paris, muted earth tones`. O ano ancora o figurino e o enquadramento junto com a estética.

### Referência de artista

```
a [subject], in the style of [artist], [lighting term], [palette]
```

Um artista só, e no fim da frase. `in the style of Gustav Klimt, gold leaf ornament` funciona; dois nomes na mesma frase produzem uma média de traços. Se o artista for vivo, descreva o traço em vez do nome.

### Jogo, pixel e 3D

```
a [object] as a [game asset / isometric room / low poly prop], [lighting], [palette]
```

`pixel art` pede resolução pequena: peça `32x32 sprite style` no prompt e resolução baixa ao gerar. `isometric` e `low poly` funcionam melhor com sujeito simples, sem detalhe fino.

### Arquitetura e interior

```
an interior of [room], [style of furniture], natural lighting, [earth tones / jewel tones], wide shot
```

Estilo: luz natural + paleta. `warm tones` para casa, `cool tones` para escritório.

## Mesma imagem, cinco estilos

Use quando o humano pedir variações. Mantenha sujeito e parâmetros iguais, troque só o termo de estilo:

| Variação | Prompt |
|---|---|
| 1 | `a single red apple on a wooden table, watercolor` |
| 2 | `a single red apple on a wooden table, oil painting, chiaroscuro` |
| 3 | `a single red apple on a wooden table, risograph, primary colors` |
| 4 | `a single red apple on a wooden table, porcelain` |
| 5 | `a single red apple on a wooden table, bokeh photograph, natural lighting` |

Cada variação é uma geração separada, uma por vez.

## Combinações que brigam

| Não combine | Por quê |
|---|---|
| `watercolor` + `oil painting` | dois meios de pintura: o modelo faz uma média sem textura |
| `3D render` + qualquer meio tradicional | briga de acabamento; um dos dois desaparece |
| `high key` + `low key` | opostos: a luz vira aleatória |
| `cool tones` + `warm tones` | idem no eixo cor |
| `studio lighting` + `candlelight` | duas fontes de luz incompatíveis |
| `extreme close-up` + `wide shot` | enquadramentos que se cancelam |
| `stencil` + `bokeh` | um pede chapado, o outro pede profundidade de campo |
| `made of X` + `made of Y` | material duplo: o sujeito perde a forma |
| dois movimentos (`baroque` + `cyberpunk`) | a média vira genérico sem época |
| dois artistas na mesma frase | traços diferentes se anulam |
| `pixel art` + `watercolor` (ou qualquer meio tradicional) | acabamento digital contra acabamento manual |
| `low poly` + `extreme close-up` | o polígono precisa de plano largo para ler |
| `flat design` + `volumetric lighting` | sem sombra e com feixe de luz não coexistem |
| `manga black and white` + `vibrant` | a paleta cancelada pede cor que o traço não tem |

Se o humano pedir a mistura de propósito, avise em uma linha o que costuma acontecer e faça: às vezes o acidente é o resultado.

## Iteração

1. Gere a primeira versão e mostre o arquivo com uma frase de leitura: o que pegou, o que ficou fraco.
2. Mude **um eixo** por rodada, e diga qual: `troquei watercolor por risograph` / `mesma coisa, agora com golden hour`.
3. Duas rodadas sem melhora: o problema é o sujeito, não o estilo. Volte ao sujeito e reescreva com mais concreto.
4. Três estilos testados e nenhum serve: ofereça uma direção diferente de eixo (era meio, tente luz), em vez de um quarto meio.
5. Feche com o prompt final e os parâmetros usados, para a série ser reproduzível.

## Checklist antes de gerar

- [ ] O sujeito está concreto, no singular, com fundo ou cenário.
- [ ] Há no máximo um termo por eixo, e no máximo três eixos.
- [ ] Os termos de estilo estão em inglês, com o nome exato do catálogo.
- [ ] Nenhum par de termos está na tabela de conflitos.
- [ ] Pedido com texto na imagem foi avisado (o modelo erra ortografia).
- [ ] Resolução, passos e guidance combinados, e o tempo estimado dito ao humano.
- [ ] O prompt final foi mostrado antes de gastar GPU.
