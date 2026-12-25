# Skills

Repositório pessoal de agent skills: uma pasta por skill, na raiz, com um `SKILL.md` dentro. Cada skill é auto-contida e pode ser instalada sozinha em Hermes, OpenCode, Claude Code, Codex, Cursor ou qualquer alvo que o `skills` CLI conheça.

**6 skills** em 4 categorias — pesquisa e análise, design e frontend, mídia e geração, documentação e escrita.

---

## Instalar

```sh
npx skills add viniciuscsouza/skills -s <nome-da-skill> -a <agente>
```

- `<nome-da-skill>`: o nome da pasta, igual ao `name` do frontmatter. Está no bloco de cada skill abaixo.
- `<agente>`: `hermes-agent`, `opencode`, `claude-code`, `codex`, `cursor`, `gemini-cli`, `github-copilot` ou `universal`.
- Sem `-a`, o `skills` instala no agente que ele detectar. Com `-g`, instala global em vez de no projeto.

Sem o CLI, copie a pasta para o diretório de skills do agente:

| Agente | Onde a pasta vai |
|---|---|
| Hermes | `.hermes/skills/<nome>/` (o que o `skills` CLI cria com `-a hermes-agent`) ou `.agents/skills/<nome>/`; no perfil, `$HERMES_HOME/skills/<nome>/` |
| OpenCode | `.agents/skills/<nome>/`, `.claude/skills/<nome>/` ou `~/.config/opencode/skills/<nome>/` |
| Claude Code | `.claude/skills/<nome>/` |
| Codex | `~/.codex/skills/<nome>/` |

---

## Catálogo

### Pesquisa e análise

#### `deep-research`

- **O que faz.** Pesquisa profunda com vários subagentes em paralelo: decompõe o tema em sub-questões que não se sobrepõem, dispara um subagente por ângulo, verifica cada afirmação na fonte primária e sintetiza tudo em um relatório com citações clicáveis, resumo de duas frases e seção de pontos não resolvidos.
- **Quando usar.** Levantamento amplo, comparação exaustiva, investigação por vários ângulos, relatório que precisa citar fonte. Não use para fato pontual, pergunta simples ou lookup de um número.
- **Instalar.** `npx skills add viniciuscsouza/skills -s deep-research -a <agente>`

### Design e frontend

#### `gemini-frontend-design`

- **O que faz.** Projeta e constrói sites e apps web com direção visual declarada: paleta, tipografia, proporção, imagem e movimento servindo a página, navegação em uma linha, hierarquia de três tamanhos de corpo, e verificação visual do resultado renderizado em desktop e em `390x844` antes de considerar pronto.
- **Quando usar.** Criar ou redesenhar interface web, landing page, portfólio, app de uma tela; quando o visual precisa ter ponto de vista e não pode sair como template. Também serve para auditar uma página existente atrás de colisão de texto, overflow e tipografia fraca.
- **Instalar.** `npx skills add viniciuscsouza/skills -s gemini-frontend-design -a <agente>`

### Mídia e geração

#### `byom-image`

- **O que faz.** Ensina o contrato dos dois endpoints de imagem do byom no `sd-server` atrás do proxy local: `POST /v1/images/generations` (JSON) e `POST /v1/images/edits` (multipart, com imagem de referência e máscara opcional). Cobre campos aceitos, resolução, passos, guidance, o bloco de parâmetros do motor, resposta em base64 e erro por status. Pergunta resolução e parâmetros antes de chamar, executa e entrega o arquivo com caminho e tempo.
- **Quando usar.** Pedido de "gere uma imagem" apontando para o endpoint do byom, ou de editar uma imagem existente ("troque o fundo dessa foto", "deixe de noite"), numa sessão com runtime `image` ativa. Não serve para chat nem para geração em lote.
- **Instalar.** `npx skills add viniciuscsouza/skills -s byom-image -a <agente>`

#### `byom-styles-art`

- **O que faz.** Monta o prompt de estilo a partir de um catálogo de 125 estilos de arte (meio, material, fotografia, luz, cor, movimento e época, técnica digital, animação, além de 20 artistas e designers): escolhe o termo certo, combina no máximo três eixos, evita combinação que briga e itera trocando um eixo por rodada. Entrega o prompt pronto para a `byom-image` gerar.
- **Quando usar.** Pedido de imagem com estilo nomeado ("aquarela", "óleo", "risograph", "bokeh", "golden hour"), pedido de variações de estilo da mesma imagem, ou pergunta sobre quais estilos existem.
- **Instalar.** `npx skills add viniciuscsouza/skills -s byom-styles-art -a <agente>`

### Documentação e escrita

#### `technical-writing`

- **O que faz.** Padrão de escrita técnica em camadas: estrutura Diátaxis (tutorial, how-to, reference, explanation), frases no estilo Google developer, regras de instrução do STE e sintaxe de Global English. Manda escolher o modo do documento antes de escrever, corta palavra que não trabalha e exige que símbolo, arquivo, flag e comando apareçam pelo nome real. Vale também para RFC, README, descrição de PR e mensagem de commit.
- **Quando usar.** Ao escrever ou revisar documento técnico, README, RFC, descrição de PR ou mensagem de commit. Cita `unslop` como dependência obrigatória para todo documento que toca.
- **Instalar.** `npx skills add viniciuscsouza/skills -s technical-writing -a <agente>`

#### `unslop`

- **O que faz.** Catálogo de padrões de texto de IA, com números de regra estáveis que as outras skills citam pelo número: vocabulário genérico, enchimento, hedge, travessão, negrito em nome próprio, conclusão vazia, frase que o leitor precisa reler.
- **Quando usar.** Na revisão de qualquer texto recém-escrito, em especial o que passou por `technical-writing`.
- **Instalar.** `npx skills add viniciuscsouza/skills -s unslop -a <agente>`

---

## Adicionar uma skill

Skill nova entra por pedido, uma de cada vez. O checklist:

1. **Pasta na raiz**, com o nome da skill: minúsculas, hífens simples, igual ao `name` do frontmatter. Nada de pasta dentro de pasta para agrupar: categoria é assunto de README, não de diretório.
2. **`SKILL.md`** com frontmatter mínimo:

   ```yaml
   ---
   name: nome-da-skill
   description: "Use quando ... <o gatilho, em uma frase>"
   license: MIT
   ---
   ```

3. **`description` é o gatilho**, não o sumário: é a única linha que o agente lê antes de decidir carregar a skill. Diga quando usar, com as palavras que o dono usaria. Uma frase, até ~300 caracteres.
4. **Corpo curto e imperativo**: o que fazer, em passos, e o critério de pronto. O que for detalhe, exemplo longo, tabela de referência ou template vai para `references/`; código executável para `scripts/`; imagem, fonte ou dado de apoio para `assets/`.
5. **Caminhos relativos à pasta da skill.** Uma skill não lê arquivo de outra.
6. **Nada de segredo**, token, chave, caminho absoluto de máquina ou dado pessoal.
7. **Atualize este README**: bloco da skill na categoria certa, com o que faz, quando usar e o comando. Categoria nova entra quando a primeira skill dela entra.
8. **Skill de fora**: copie a pasta inteira sem editar, mantenha a licença de origem no frontmatter, e registre em [`CREDITS.md`](CREDITS.md) a origem, o commit, a licença e o que foi mudado (o padrão é nada).
9. **Commit** com escopo: `feat(deep-research): adiciona skill de pesquisa multiagente`.

### Tipos aceitos

| Tipo | Estrutura | Quando |
|---|---|---|
| Arquivo único | `SKILL.md` | a skill cabe em uma página de instruções |
| Com referências | `SKILL.md` + `references/*.md` | há checklist, template, rubrica ou tabela longa que só se lê quando a skill já está carregada |
| Com scripts | `SKILL.md` + `scripts/*` | há passo determinístico que script faz melhor que prosa |
| Com assets | `SKILL.md` + `assets/*` | fonte, imagem, dado de exemplo ou boilerplate |

---

## Licenças

- Conteúdo deste repositório: MIT, veja [`LICENSE`](LICENSE).
- Skill de terceiro mantém a licença de origem, declarada no frontmatter dela e em [`CREDITS.md`](CREDITS.md). Textos de licença de terceiros em [`LICENSES/`](LICENSES/).
