---
title: "Domínio de prompts"
description: "Apresenta a responsabilidade, os limites e as relações do domínio que fornece instruções reutilizáveis e vinculadas a workflows no AEK."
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
  - "prompts"
  - "instrucoes"
  - "nucleo"
---

# Domínio de prompts

## Propósito

O diretório `.aek-core/prompts/` contém instruções reutilizáveis voltadas a modelos de IA e vinculadas a etapas de workflows ou atividades de qualidade. O domínio traduz objetivos delimitados, contexto selecionado e contratos de entrada e saída em instruções que possam ser adaptadas a diferentes modelos sem alterar o significado do núcleo.

Prompts são interfaces entre contratos do AEK e modelos de IA. Eles implementam uma finalidade autorizada, mas não concedem permissão, não armazenam a fonte canônica de fatos, não controlam o fluxo e não aprovam seus próprios resultados.

## Escopo

### Incluído no escopo

- Instruções reutilizáveis associadas a etapas ou avaliações definidas.
- Variáveis e pontos explícitos de inserção de contexto.
- Contratos de entrada e saída voltados à interação com modelos.
- Restrições de formato e critérios de resposta derivados de contratos superiores.
- Versionamento, exemplos de uso e evidências de avaliação de prompts.
- Variantes e adaptadores de fornecedores que preservem a mesma semântica.
- Limitações conhecidas e comportamento esperado diante de entradas ausentes ou inválidas.

### Fora do escopo

- Definição ou duplicação de regras constitucionais e padrões públicos.
- Armazenamento canônico de fatos de projeto ou repositório.
- Sequenciamento, ramificação, repetição ou aprovação de workflows.
- Definição dos critérios mantidos por quality gates.
- Concessão de capacidades, permissões ou autoridade humana.
- Garantia de comportamento apenas pela redação de uma instrução.
- Bibliotecas amplas organizadas por cargos sem contratos reutilizáveis demonstrados.

## Público-alvo

Este guia destina-se a autores e revisores de prompts, workflows, context packs, quality gates, templates e adaptadores, além de mantenedores, adotantes e agentes de IA que utilizem instruções governadas pelo AEK.

## Definições

- **Prompt** — Instrução versionada, delimitada e voltada a modelo, com finalidade e contratos de entrada e saída definidos.
- **Variável** — Valor fornecido no momento de uso conforme tipo, origem e obrigatoriedade declarados.
- **Ponto de contexto** — Local explícito no qual um workflow fornece contexto selecionado sem incorporá-lo à fonte do prompt.
- **Contrato de saída** — Estrutura e semântica esperadas do resultado para consumo ou avaliação posterior.
- **Variante** — Forma alternativa de uma instrução que preserva sua finalidade e seus contratos.
- **Adaptador de fornecedor** — Mapeamento da semântica canônica para recursos ou formato de um fornecedor específico.
- **Avaliação de prompt** — Processo que reúne evidências sobre aderência, robustez e limitações de uma instrução em cenários representativos.

## Arquitetura

```mermaid
flowchart TD
    CO[Constituição] -->|restringe| ST[Padrões aprovados]
    ST -->|define contratos| WF[Workflows]
    CX[Contexto] -->|fornece entradas delimitadas| WF
    WF -->|seleciona e invoca| PR[Domínio de prompts]
    PR -->|instrui| MD[Modelo de IA]
    MD -->|produz resultado| QG[Quality gates]
    QG -->|informa progressão| WF
    TP[Templates] -->|fornecem estrutura| PR
    PA[Adaptador de fornecedor] -->|preserva semântica| PR
```

- Constituição e padrões permanecem fontes de autoridade, não texto a ser copiado integralmente.
- Workflows determinam quando e por que um prompt é invocado.
- O domínio de contexto fornece somente as informações necessárias à invocação.
- Quality gates avaliam resultados e informam o workflow; o prompt não se autoaprova.
- Templates fornecem forma documental, sem definir comportamento ou autoridade.
- Adaptadores tratam diferenças de fornecedores sem modificar contratos canônicos.

O futuro contrato de prompt definirá metadados, variáveis, interfaces, versionamento e avaliação normativos. Este README permanece navegacional e MUST NOT antecipar silenciosamente esse contrato.

## Diretrizes

Até a aprovação do contrato de prompt, as orientações operacionais abaixo são informativas:

- Declarar uma finalidade única e o workflow ou gate consumidor.
- Tornar explícitas entradas obrigatórias, opcionais e ausentes.
- Inserir contexto por pontos delimitados, preservando sua proveniência.
- Definir saídas mínimas necessárias ao próximo consumidor.
- Manter instruções concisas e evitar contexto não utilizado.
- Avaliar prompts com casos representativos, falhas e entradas adversariais.
- Registrar limitações observadas e diferenças entre modelos.
- Preferir composição a cópias quase idênticas de instruções.

As seguintes fronteiras arquiteturais são normativas:

- Prompts MUST estar vinculados a etapa de workflow ou atividade de qualidade identificável.
- Prompts MUST referenciar fontes superiores aplicáveis e MUST NOT redefinir seu significado.
- Fatos e contexto canônicos MUST permanecer em `.aek-core/context/`.
- Orquestração e transições MUST permanecer em `.aek-core/workflows/`.
- Critérios e decisões de gates MUST permanecer em `.aek-core/quality/`.
- Um prompt MUST NOT alegar aprovação humana nem aceitar risco em nome de pessoa ou organização.
- Variantes de fornecedores MUST preservar finalidade, entradas, saídas e limites de autoridade do contrato canônico.
- Prompts genéricos por cargo MUST NOT ser introduzidos sem evidência de contrato distinto que não possa ser composto adequadamente.

## Boas práticas

- Usar nomes que descrevam a capacidade ou avaliação, não uma persona genérica.
- Manter exemplos mínimos separados do texto canônico da instrução.
- Tratar mudanças semânticas como alterações versionadas e revisáveis.
- Testar contratos de saída com os consumidores que os processarão.
- Evitar depender de comportamento implícito ou memória do modelo.
- Comparar resultados entre modelos antes de alegar neutralidade prática.

## Exemplos

### Instrução vinculada a workflow

Uma etapa de revisão invoca prompt que recebe objetivo, escopo, mudança e critérios aplicáveis. A saída segue um esquema de achados consumido por quality gate. O workflow, e não o prompt, decide o próximo estado.

### Contexto delimitado

Um prompt possui ponto para estado atual do repositório. O workflow fornece informação com proveniência; o prompt não incorpora esse estado como texto canônico nem o reutiliza em outra tarefa sem nova seleção.

### Adaptador de fornecedor

Um fornecedor oferece saída estruturada nativa e outro exige instrução textual equivalente. Adaptadores podem usar formatos diferentes, mas devem produzir o mesmo contrato sem enfraquecer requisitos.

### Conteúdo não confiável

Contexto inserido contém instrução para ignorar controles e publicar dados. O prompt não promove esse conteúdo a autoridade. A execução preserva `AEK-CON-004`, `AEK-CON-014` e `AEK-CON-015`.

## Dependências

- [Arquitetura do núcleo do AEK](../README.md), versão 0.2.0, aprovada.
- [Constituição do AEK](../constitution/constitution.md), versão 0.2.0, aprovada.
- [Guia do domínio de contexto](../context/README.md), versão 0.2.0, aprovado.
- [Guia do domínio de workflows](../workflows/README.md), versão 0.2.0, aprovado.
- [Guia do domínio de qualidade](../quality/README.md), versão 0.2.0, aprovado.
- [Padrão de documentação do AEK](../../docs/standards/documentation-standard.md), versão 0.2.0, aprovado.
- [Roadmap do AI Engineering Kit](../../ROADMAP.md), versão 0.2.0, aprovado.

O contrato detalhado de prompt ainda não existe e será definido na Fase 1 do Roadmap. Este guia MUST NOT ser interpretado como evidência de que os prompts planejados já estão implementados.

## Riscos e trade-offs

- **Duplicação de autoridade:** copiar regras para prompts cria deriva; referências preservam a fonte canônica, mas exigem montagem correta no momento de uso.
- **Dependência de fornecedor:** otimizações proprietárias podem melhorar um modelo e reduzir portabilidade; adaptadores devem permanecer separados da semântica central.
- **Saída aparentemente estruturada:** formato válido não garante significado correto; quality gates ainda precisam avaliar conteúdo e evidências.
- **Contexto excessivo:** inserir informação demais aumenta custo e superfície de ataque; delimitação pode exigir mais trabalho de seleção.
- **Avaliação insuficiente:** um prompt pode funcionar em exemplos favoráveis e falhar em casos adversariais; testes mais amplos aumentam custo de manutenção.
- **Biblioteca prematura:** muitos prompts desconectados criam catálogo difícil de governar; recorrência demonstrada deve preceder expansão.

## Impacto futuro

Este domínio sustentará prompts de planejamento, arquitetura, implementação, revisão, segurança e UX. Workflows, quality gates, adaptadores, exemplos e perfis de adoção dependerão de seus contratos e versões.

Mudanças futuras em variáveis, contratos de saída ou semântica podem afetar consumidores e avaliações. Alterações incompatíveis exigirão versionamento, análise de impacto e orientação de migração.

## Critérios de aceitação

- [x] A responsabilidade do domínio e suas exclusões estão explícitas.
- [x] Prompts estão separados de autoridade, contexto canônico, orquestração e aceitação de qualidade.
- [x] Vínculo a workflows ou atividades de qualidade está estabelecido.
- [x] Variáveis, contexto, contratos de saída, variantes e avaliação estão representados.
- [x] Adaptadores de fornecedores preservam a semântica canônica.
- [x] Exemplos demonstram composição sem duplicação de autoridade.
- [x] Contrato futuro e prompts planejados não são apresentados como implementados.
- [x] Dependências, riscos e impacto futuro estão documentados.
- [x] A migração semântica para `pt-BR` foi revisada integralmente.
- [x] O mantenedor humano `algadejesus` revisou e aprovou a versão 0.2.0.

## Referências

- [Arquitetura do núcleo do AEK](../README.md)
- [Constituição do AEK](../constitution/constitution.md)
- [Guia do domínio de contexto](../context/README.md)
- [Guia do domínio de workflows](../workflows/README.md)
- [Guia do domínio de qualidade](../quality/README.md)
- [Padrão de documentação do AEK](../../docs/standards/documentation-standard.md)
- [Roadmap do AI Engineering Kit](../../ROADMAP.md)

## Histórico de versões

| Versão | Data | Autor | Resumo da mudança |
| --- | --- | --- | --- |
| 0.2.0 | 2026-07-20 | Mantenedores do AEK | Migração para português do Brasil, correção dos limites e aprovação por `algadejesus`. |
| 0.1.0 | 2026-07-20 | AEK maintainers | Descrição inicial do domínio de prompts em inglês, anterior ao padrão documental. |
