---
title: "Domínio de workflows"
description: "Apresenta a responsabilidade, os limites e as relações do domínio que organiza processos de engenharia repetíveis no AEK."
version: "0.2.0"
status: "approved"
authors:
  - "Mantenedores do AEK"
reviewers:
  - "algadejesus"
owner: "Mantenedores do AEK"
created: "2026-07-20"
updated: "2026-07-20"
category: "guide"
profile: "compact"
language: "pt-BR"
tags:
  - "workflows"
  - "orquestracao"
  - "nucleo"
---

# Domínio de workflows

## Propósito

O diretório `.aek-core/workflows/` contém processos reutilizáveis que transformam objetivos autorizados em resultados revisáveis. O domínio organiza etapas, estados, decisões, transferências, aprovações, quality gates, evidências e condições de encerramento para tornar o trabalho de engenharia repetível e auditável.

Enquanto a Constituição estabelece o que é permitido e o domínio de contexto fornece o que é conhecido, workflows descrevem o que acontece, em qual ordem e sob quais condições. Eles coordenam artefatos de autoridade equivalente ou inferior, mas não criam exceções a contratos superiores.

## Escopo

### Incluído no escopo

- Processos ordenados e transições de estado.
- Entradas, saídas e transferências entre etapas ou participantes.
- Pontos de decisão, repetição, falha, retomada e encerramento.
- Solicitação e consumo de contexto delimitado.
- Invocação de prompts vinculados a etapas.
- Posicionamento de quality gates, revisão humana e escalonamento.
- Fluxo de evidências necessário à revisão e à aceitação.

### Fora do escopo

- Regras comportamentais universais ou exceções constitucionais.
- Definição canônica de fatos e estruturas de contexto.
- Redação específica de prompts ou adaptação a fornecedores.
- Critérios internos mantidos pelo domínio de qualidade.
- Implementação de plataforma geral para execução de agentes.
- Procedimentos específicos de organizações apresentados como requisitos universais.

## Público-alvo

Este guia destina-se a autores e revisores de workflows, context packs, prompts, quality gates e templates, além de mantenedores, adotantes e agentes de IA que executem processos governados pelo AEK.

## Definições

- **Workflow** — Processo versionado que coordena estados, etapas, decisões, evidências e controles para alcançar um resultado definido.
- **Etapa** — Unidade delimitada de trabalho com propósito, entradas, saídas e condições de conclusão.
- **Transição** — Mudança explícita entre estados ou etapas provocada por condição ou decisão definida.
- **Transferência** — Passagem rastreável de responsabilidade e artefatos entre participantes ou etapas.
- **Gate** — Ponto de verificação que determina se o fluxo avança, retorna, pausa ou exige escalonamento.
- **Escalonamento** — Encaminhamento acionável a pessoa autorizada quando autoridade, contexto ou julgamento necessário exceder os limites do fluxo autônomo.

## Arquitetura

```mermaid
flowchart TD
    CO[Constituição] -->|restringe| WF[Domínio de workflows]
    ST[Padrões aprovados] -->|definem contratos| WF
    CX[Contexto] -->|fundamenta etapas| WF
    WF -->|invoca| PR[Prompts]
    WF -->|submete resultados| QG[Quality gates]
    QG -->|aprova, retorna ou escalona| WF
    TP[Templates] -->|fornecem estrutura| WF
    WF -->|produz evidências| RV[Revisão humana]
```

- Constituição e padrões estabelecem os limites que todo workflow deve respeitar.
- O domínio de contexto fornece informações delimitadas requeridas por cada etapa.
- Prompts implementam instruções voltadas a modelos dentro de uma etapa definida.
- Quality gates avaliam resultados sem assumir a produção do trabalho.
- Templates fornecem forma documental, mas não autoridade ou lógica de execução.

O futuro contrato de workflow definirá campos, estados e interfaces normativos. Este README permanece navegacional e MUST NOT antecipar silenciosamente esse contrato.

## Diretrizes

Até a aprovação do contrato de workflow, as orientações operacionais abaixo são informativas:

- Tornar visíveis objetivo, estado inicial, etapas, decisões e condições de encerramento.
- Manter cada etapa com uma responsabilidade principal e resultado observável.
- Identificar entradas, saídas e responsabilidade em cada transferência.
- Posicionar revisão, aprovação e escalonamento de forma proporcional ao risco.
- Representar caminhos de falha, repetição, interrupção e verificação incompleta.
- Preservar evidências suficientes para reconstruir decisões e resultados materiais.
- Solicitar somente o contexto necessário a cada etapa.
- Separar avaliação determinística, avaliação assistida por IA e julgamento humano.

As seguintes fronteiras arquiteturais são normativas:

- Workflows MUST referenciar cláusulas constitucionais e padrões aplicáveis em vez de redefini-los.
- Exceções constitucionais MUST NOT ser criadas por lógica de workflow.
- Estruturas de contexto canônicas MUST permanecer em `.aek-core/context/`.
- Instruções voltadas a modelos MUST permanecer em `.aek-core/prompts/`.
- Critérios e gates reutilizáveis MUST permanecer em `.aek-core/quality/`.
- Um workflow específico de fornecedor MUST NOT alterar a semântica do contrato neutro em relação a modelos.

## Boas práticas

- Preferir etapas pequenas e componíveis a processos monolíticos.
- Nomear transições pela condição que as aciona.
- Colocar gates antes de efeitos difíceis de reverter ou de alto impacto.
- Tornar explícita a diferença entre pausa, falha, cancelamento e conclusão parcial.
- Usar Mermaid quando ramificações ou estados forem mais claros visualmente.
- Validar manualmente um workflow antes de automatizar sua execução.

## Exemplos

### Progressão controlada

Uma etapa produz um rascunho e o encaminha a um quality gate. O resultado só avança quando o gate registra aceitação; uma falha retorna à etapa de correção com evidências acionáveis.

### Escalonamento humano

Uma verificação detecta que a mudança exige aceitação de risco não autorizada. O workflow pausa, preserva o estado e apresenta condição impeditiva, evidências e decisão mínima necessária, conforme `AEK-CON-002`, `AEK-CON-012` e `AEK-CON-028`.

### Verificação incompleta

Um serviço externo necessário ao teste está indisponível. O workflow registra a verificação como inconclusiva e segue o caminho de conclusão parcial ou escalonamento, sem alegar sucesso completo, conforme `AEK-CON-008` e `AEK-CON-022`.

### Transferência entre participantes

Uma etapa de análise entrega saída estruturada à implementação. A transferência identifica artefato, estado, premissas e responsabilidade, permitindo revisão posterior sem reconstruir toda a sessão.

## Dependências

- [Arquitetura do núcleo do AEK](../README.md), versão 0.2.0, aprovada.
- [Constituição do AEK](../constitution/constitution.md), versão 0.2.0, aprovada.
- [Guia do domínio de contexto](../context/README.md), versão 0.2.0, aprovado.
- [Padrão de documentação do AEK](../../docs/standards/documentation-standard.md), versão 0.2.0, aprovado.
- [Roadmap do AI Engineering Kit](../../ROADMAP.md), versão 0.2.0, aprovado.

O contrato detalhado de workflow ainda não existe e será definido na Fase 1 do Roadmap. Este guia MUST NOT ser interpretado como evidência de que workflows de planejamento, arquitetura, implementação, revisão ou lançamento já estão implementados.

## Riscos e trade-offs

- **Rigidez excessiva:** fluxos detalhados demais podem impedir julgamento apropriado; estados e limites explícitos devem permitir variação controlada.
- **Orquestração implícita:** lógica escondida em prompts reduz auditabilidade; o workflow deve manter a sequência e as decisões.
- **Explosão de caminhos:** modelar toda possibilidade aumenta complexidade; caminhos materiais de sucesso, falha e escalonamento devem ter prioridade.
- **Automação prematura:** automatizar contratos instáveis consolida erros; validação manual inicial aumenta esforço, mas reduz retrabalho.
- **Transferência incompleta:** transferências sem contrato perdem premissas e evidências; estrutura adicional melhora rastreabilidade com custo de manutenção.
- **Autoridade acidental:** um workflow pode parecer conceder permissão; autorização legítima continua vindo de fontes superiores.

## Impacto futuro

Este domínio sustentará workflows de planejamento, arquitetura, implementação, revisão e lançamento. Seus contratos serão consumidos por prompts, quality gates, exemplos, automação e pacotes de adoção.

Mudanças futuras devem preservar identificadores, compatibilidade de estados e rastreabilidade. Alterações incompatíveis exigirão versionamento, análise de impacto e orientação de migração para workflows e adaptadores dependentes.

## Critérios de aceitação

- [x] A responsabilidade do domínio e suas exclusões estão explícitas.
- [x] Workflows estão separados de Constituição, contexto, prompts e critérios de qualidade.
- [x] Estados, etapas, decisões, transferências, gates, evidências e escalonamento estão representados.
- [x] Relações com outros domínios estão documentadas.
- [x] Exemplos abrangem aceitação, escalonamento, verificação incompleta e transferência.
- [x] O futuro contrato de workflow não é apresentado como implementado.
- [x] Orientação informativa está separada das fronteiras arquiteturais normativas.
- [x] Dependências, riscos e impacto futuro estão documentados.
- [x] A migração semântica para `pt-BR` foi revisada integralmente.
- [x] O mantenedor humano `algadejesus` revisou e aprovou a versão 0.2.0.

## Referências

- [Arquitetura do núcleo do AEK](../README.md)
- [Constituição do AEK](../constitution/constitution.md)
- [Guia do domínio de contexto](../context/README.md)
- [Padrão de documentação do AEK](../../docs/standards/documentation-standard.md)
- [Roadmap do AI Engineering Kit](../../ROADMAP.md)

## Histórico de versões

| Versão | Data | Autor | Resumo da mudança |
| --- | --- | --- | --- |
| 0.2.0 | 2026-07-20 | Mantenedores do AEK | Migração para português do Brasil, formalização dos limites e aprovação por `algadejesus`. |
| 0.1.0 | 2026-07-20 | AEK maintainers | Descrição inicial do domínio de workflows em inglês, anterior ao padrão documental. |
