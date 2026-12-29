# Arquitetura — <nome>

## Modelo mental

[CUSTOMIZE] Em linguagem simples: o que o sistema faz, os conceitos principais, o que sempre
vale (invariantes) e por que ele se comporta assim.

## Componentes e dados

[CUSTOMIZE] Serviços, módulos, bancos e integrações, e como se encaixam.

## Fluxos

[CUSTOMIZE] Um diagrama por caminho importante, marcando onde há validação e autorização.

```mermaid
flowchart LR
  Usuario --> Aplicacao --> Banco[(Banco)]
```

## Fronteiras de confiança

[CUSTOMIZE] O que entra sem confiança, onde é validado e quem pode ver o quê.
