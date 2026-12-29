# 0002. Cada papel de governança tem um único lugar

- **Date**: 2026-12-29
- **Status**: Accepted
- **Deciders**: Diogo
- **Tags**: governance, documentation

## Context

A referência "Vibe Coding: 15 Essential Files Before Your Next Project" lista 15 arquivos para
trabalhar com assistentes de IA. Parte dos papéis já existe aqui com outro nome (AGENTS.md, ADRs,
Backlog.md, NOTES.md, git).

## Decision

Mapeamos os 15 papéis para um lugar cada e criamos só o que falta:

| Papel | Onde vive |
| :--- | :--- |
| CONSTRAINTS | `CONSTRAINTS.md` |
| ARCHITECTURE, FLOW, MENTAL-MODEL | `docs/ARCHITECTURE.md` |
| Instruções de agente | `AGENTS.md` |
| DECISIONS | `docs/adr/` ou `backlog decision` |
| HANDOVER | `NOTES.md` |
| ROADMAP, BUGS | Backlog.md |
| CHECKLIST | `make verify` e Definition of Done |
| ROLLBACK | `RUNBOOK.md` |
| DEPENDENCIES | manifest, lockfile, audit e `CONSTRAINTS.md` |
| ENV.template | `.env.example` comentado |
| DIFFS | `git log` e PRs |
| MODELS | trailer do commit, onde permitido |

`new-project` e `retrofit` criam `CONSTRAINTS.md` e `docs/ARCHITECTURE.md` a partir de
`templates/governance/`, sem sobrescrever, e o mapa vai no bloco gerenciado do `AGENTS.md`.

## Consequences

### Positive

- Nenhuma informação mantida à mão em dois lugares.

### Negative

- Quem procura pelos nomes da referência precisa do mapa.
- Um repo retrofitado ganha um `CONSTRAINTS.md` com marcadores `[CUSTOMIZE]` a preencher.

## Alternatives considered

Os 15 arquivos literais: dois lugares para decisões, roadmap e hand-off.

Os 15 nomes com parte gerada por script: exige criar e manter o gerador.

## References

- <https://app.notion.com/p/4419c98acf4881bd9998ebd264b28b86>
