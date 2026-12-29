# CONSTRAINTS.md — <nome>

O que nenhuma IA faz neste repositório sem pedido explícito do dono. Ler antes de editar.
Regra nova entra aqui com o motivo; convenção de código vai no `AGENTS.md`.

## Áreas protegidas

- `.env*`, chaves e credenciais: nunca ler, imprimir ou commitar.
- Migrations já aplicadas: não editar; corrigir com uma nova.
- [CUSTOMIZE] pastas, arquivos e contratos que não podem mudar, e por quê.

## Mudanças proibidas

- Deploy de produção fora do pipeline.
- Alterar banco ou infraestrutura à mão pelo console.
- Desligar teste, lint ou scanner para ficar verde.
- [CUSTOMIZE] regras de negócio e de segurança não negociáveis.

## Dependências

- Dependência nova só com justificativa no PR: o que resolve e por que o que já existe não basta.
- Versão fixada; o lockfile é o registro da versão resolvida.
