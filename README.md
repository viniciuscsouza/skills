# Skills

Repositório pessoal de agent skills.

**Estado atual: vazio.** A suíte antiga (fluxo SDD orquestrado) foi removida em 29/11/2026 e continua acessível pelo histórico do git. As skills novas entram a pedido, uma de cada vez.

## Como uma skill entra aqui

Uma pasta por skill na raiz do repositório, com `SKILL.md` dentro:

```
<nome-da-skill>/
├── SKILL.md            obrigatório: frontmatter + corpo
├── references/         opcional: detalhe que não cabe no SKILL.md
├── assets/             opcional: arquivos de apoio
└── scripts/            opcional: código executável
```

O `SKILL.md` abre com frontmatter YAML:

```yaml
---
name: nome-da-skill          # igual ao nome da pasta, minúsculo, hífens simples
description: "Use when ..."  # o gatilho pelo qual o agente escolhe a skill
license: MIT
---
```

Regras que o repositório segue:

- `name` é igual ao nome da pasta. É por ele que o agente carrega a skill.
- `description` é a única coisa que o agente lê antes de decidir carregar a skill. Diz quando usar, não o que ela contém.
- Caminhos dentro da skill são relativos à pasta dela. Uma skill não lê arquivo de outra.
- Nada de segredo, token ou caminho de máquina dentro de uma skill.

## Como as skills são carregadas

- **Hermes**: `.agents/skills/<nome>/SKILL.md` no projeto, ou `$HERMES_HOME/skills/` no perfil. Skills de projeto pedem `hermes skills trust` uma vez por repositório.
- **OpenCode**: lê `.agents/skills/`, `.claude/skills/` e `~/.config/opencode/skills/` sem configuração.
- **Instalação avulsa**: `npx skills add <owner>/<repo>` copia as pastas daqui.

## Licença

MIT.
