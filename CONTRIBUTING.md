# Fluxo de contribuição

Vale para DeaG e Gusesba. Toda mudança entra por pull request; ninguém faz commit direto em `main` nem altera código nas VPS.

## Branches

| Branch | Uso |
|---|---|
| `main` | Código revisado. É a base de todo branch novo e a origem das releases. |
| `feat/ora-NNN-descricao` | Funcionalidade, configuração versionada ou addon. |
| `fix/ora-NNN-descricao` | Correção. |
| `docs/ora-NNN-descricao` | Só documentação. |
| `chore/ora-NNN-descricao` | Infra, dependências, pinagem OCA. |

`NNN` é o número da task ORA. A descrição fica curta, em minúsculas, com hífens, sem acentos. Exemplo: `feat/ora-041-fefo-reserva`.

Os branches são curtos: um por task, apagados depois do merge.

## Commits

- Em português, com o verbo no presente: "Inclui…", "Corrige…", "Configura…".
- O título tem até 72 caracteres. O corpo explica o porquê, quando isso não for óbvio.
- A última linha referencia a issue: `Refs #N`.
- Um commit por mudança lógica. Não misture reformatação com funcionalidade.

## Pull requests

- O destino é sempre `main`. O título traz o ID da task: `… (ORA-NNN)`.
- A descrição diz o que muda, como foi validado e o que fica em aberto.
- O outro dev revisa. Ninguém faz merge do próprio PR sem aprovação.
- Use squash merge, para que cada task vire um commit em `main`.
- Antes do PR, rode o mínimo: `docker compose config --quiet` para infra e os testes do addon alterado (`--test-tags /<addon>`).

## Do board ao ambiente

| Coluna | Situação no Git | Ambiente |
|---|---|---|
| Backlog / Ready | Só a issue | — |
| DEV | Branch aberto, PR em revisão ou já em `main` | Máquina local de cada dev |
| QAS | Tag de release instalada na homologação | VPS de homologação (`ora_pop_hml`) |
| PRD | A mesma tag e o mesmo digest de imagem aprovados em QAS | VPS de produção (`ora_pop_prod`) |

As releases são tags anotadas em `main`, no formato `18.0-NNN`, com sequência de três dígitos (`18.0-001`, `18.0-002`…):

```bash
git switch main && git pull
git tag -a 18.0-001 -m "Release 18.0-001: <resumo>"
git push origin 18.0-001
```

A homologação e a produção sempre clonam ou atualizam para uma **tag**, nunca para um branch. Só vai para PRD o que passou em QAS, sem novo commit no meio. Correção urgente em produção segue o mesmo caminho: `fix/…` → PR → nova tag → QAS → PRD.

Configurações feitas pela interface ficam no banco, não no Git. Registre na issue o menu, o campo e o valor de cada uma, para repetir em QAS e PRD.

## Odoo e OCA

- O Odoo entra pela imagem Docker e a OCA pelos submódulos em `oca/` (veja `oca/README.md`). **Nenhum dos dois é forkado nem editado no lugar.**
- Ajustes vão em módulos próprios em `custom-addons/` (`ora_pop_*`), por dependência e herança.
- Atualizar a pinagem da OCA é um PR próprio (`chore/…`), validado no DEV.

## Horas

Ao concluir um bloco de trabalho, registre as horas na issue correspondente. Use os campos **Horas DeaG1** e **Horas gusesba** do Project (o valor acumula) e um comentário `⏱️ Registro de horas — DD/MM/AAAA — atividade: @pessoa X h`.
