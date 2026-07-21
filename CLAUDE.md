---
title: "Adaptador do Claude Code"
description: "Conecta o mecanismo de instruções do Claude Code ao acordo operacional canônico do repositório."
version: "0.1.1"
status: "approved"
authors:
  - "Mantenedores do AEK"
reviewers:
  - "algadejesus"
owner: "Mantenedores do AEK"
created: "2026-07-21"
updated: "2026-07-21"
category: "guide"
profile: "compact"
language: "pt-BR"
tags:
  - "claude"
  - "adaptador"
  - "instrucoes"
---

# Adaptador do Claude Code

@AGENTS.md

## Propósito

Este arquivo permite que o Claude Code carregue as [instruções canônicas para agentes](AGENTS.md). O conteúdo importado é a fonte operacional compartilhada; este adaptador não a redefine.

## Escopo

- Importação do acordo operacional canônico pelo mecanismo nativo do Claude Code.
- Registro futuro de limitações estritamente específicas do Claude, quando demonstradas.

Este arquivo não contém política canônica, preferências pessoais, segredos ou cópias de regras superiores.

## Diretrizes

- O conteúdo de `AGENTS.md` MUST ser aplicado conforme a hierarquia nele definida.
- Regras compartilhadas MUST ser alteradas em `AGENTS.md`, não duplicadas aqui.
- Instruções específicas do Claude MAY ser adicionadas somente quando necessárias e MUST NOT alterar a semântica canônica.
- Preferências locais devem permanecer fora do controle de versão.

## Critérios de aceitação

- [x] `AGENTS.md` é importado por caminho relativo.
- [x] Nenhuma regra canônica foi duplicada.
- [x] O adaptador permanece específico ao mecanismo de descoberta do Claude Code.
- [x] A importação foi revisada em uma sessão do Claude Code.
- [x] O mantenedor humano `algadejesus` revisou e aprovou a versão 0.1.1.

## Referências

- [Instruções canônicas para agentes](AGENTS.md)
- [Constituição do AEK](.aek-core/constitution/constitution.md)
- [Arquitetura do núcleo](.aek-core/README.md)

## Histórico de versões

| Versão | Data | Autor | Resumo da mudança |
| --- | --- | --- | --- |
| 0.1.1 | 2026-07-21 | Mantenedores do AEK | Validação da importação de `AGENTS.md` no Claude Code 2.1.206 e aprovação por `algadejesus`. |
| 0.1.0 | 2026-07-21 | Mantenedores do AEK | Rascunho inicial do adaptador do Claude Code. |
