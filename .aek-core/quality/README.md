---
title: "Domínio de qualidade"
description: "Apresenta a responsabilidade, os limites e as relações do domínio que avalia evidências e controla a progressão de workflows no AEK."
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
  - "qualidade"
  - "quality-gates"
  - "nucleo"
---

# Domínio de qualidade

## Propósito

O diretório `.aek-core/quality/` contém mecanismos reutilizáveis de avaliação que determinam se um artefato ou resultado pode avançar, precisa de correção, exige revisão humana ou deve ser bloqueado. O domínio transforma requisitos de fontes autoritativas em verificações observáveis e evidências revisáveis.

Padrões públicos definem o que constitui qualidade. Workflows determinam quando a avaliação ocorre. O domínio de qualidade mantém como critérios aplicáveis são verificados e como os resultados da avaliação são comunicados, sem produzir o trabalho avaliado.

## Escopo

### Incluído no escopo

- Quality gates reutilizáveis e checklists de revisão.
- Critérios observáveis derivados de padrões e contratos aprovados.
- Classificação de severidade e impacto de achados.
- Evidências de verificação e resultados de avaliação.
- Comportamentos de bloqueio, correção, nova verificação, exceção autorizada e escalonamento.
- Definition of Done do framework e pontos de extensão por perfil.
- Separação entre verificações determinísticas, avaliação assistida por IA e julgamento humano.

### Fora do escopo

- Criação de padrões públicos de engenharia, segurança, arquitetura, UX ou documentação.
- Produção do conteúdo, código ou decisão avaliada.
- Orquestração completa de etapas de workflow.
- Redação de prompts de produção.
- Concessão de autorização ou aceitação autônoma de risco.
- Garantia de correção baseada somente em avaliação por IA.

## Público-alvo

Este guia destina-se a autores e revisores de quality gates, checklists, workflows, padrões, prompts e templates, além de mantenedores, adotantes e agentes de IA que produzam ou avaliem evidências de qualidade.

## Definições

- **Quality gate** — Ponto de verificação que decide se o trabalho avança, retorna para correção, pausa ou exige escalonamento.
- **Verificação determinística** — Avaliação reproduzível cujo resultado decorre de regra objetiva e entrada definida.
- **Avaliação assistida por IA** — Julgamento produzido por modelo e tratado como evidência não determinística, sujeito a limitações declaradas.
- **Julgamento humano** — Decisão realizada por pessoa autorizada quando contexto, responsabilidade ou risco não podem ser delegados.
- **Achado** — Desvio sustentado por evidência em relação a requisito ou critério aplicável.
- **Severidade** — Classificação do impacto e da urgência de um achado conforme contrato aprovado.
- **Correção** — Ação destinada a resolver um achado antes de nova avaliação.
- **Definition of Done** — Conjunto governado de condições necessárias para considerar uma categoria de trabalho concluída.

## Arquitetura

```mermaid
flowchart TD
    CO[Constituição] -->|estabelece limites| ST[Padrões aprovados]
    ST -->|define requisitos| QG[Domínio de qualidade]
    CX[Contexto] -->|fornece evidências| QG
    WF[Workflows] -->|invocam gates| QG
    PR[Prompts] -->|produzem resultados| QG
    QG --> D{Resultado}
    D -->|aceito| A[Avançar]
    D -->|corrigível| R[Retornar para correção]
    D -->|incerto ou consequente| E[Escalonar]
    D -->|proibido| B[Bloquear]
```

- Constituição e padrões são fontes de requisitos; o domínio de qualidade não os redefine.
- Workflows controlam quando um gate é executado e como o fluxo responde ao resultado.
- Contexto fornece evidências e informações necessárias à avaliação.
- Prompts podem produzir resultados ou avaliações assistidas por IA, sem autoridade para aprovar o próprio trabalho.
- Pessoas mantêm decisões de aceitação de risco e aprovações consequentes.

Os futuros contratos de quality gate e Definition of Done definirão campos, severidades, evidências e transições normativas. Este README permanece navegacional e MUST NOT antecipar silenciosamente esses contratos.

## Diretrizes

Até a aprovação dos contratos de qualidade, as orientações operacionais abaixo são informativas:

- Vincular cada verificação a requisito ou critério identificável.
- Preferir verificações determinísticas quando representarem o requisito com fidelidade.
- Declarar limitações e variabilidade de avaliações assistidas por IA.
- Manter evidência suficiente para reproduzir ou revisar o resultado.
- Definir resposta explícita para aprovação, falha, incerteza e indisponibilidade da verificação.
- Posicionar gates onde o custo de detectar uma falha tarde seja material.
- Separar a pessoa ou mecanismo que produz o trabalho daquele que o avalia quando o risco justificar independência.
- Tornar mensagens de falha acionáveis, indicando requisito, evidência e correção esperada.

As seguintes fronteiras arquiteturais são normativas:

- Padrões normativos transversais MUST permanecer em `docs/standards/`.
- Gates e checklists reutilizáveis MUST permanecer em `.aek-core/quality/`.
- O domínio de qualidade MUST NOT produzir o trabalho que avalia.
- Um resultado de avaliação por IA MUST NOT ser tratado isoladamente como aprovação humana.
- Exceções e aceitação de risco MUST exigir a autoridade definida pelo contrato superior aplicável.
- Workflows MUST permanecer responsáveis pela orquestração e pelas transições entre gates.
- Prompts de avaliação MUST permanecer em `.aek-core/prompts/` e referenciar os gates que implementam.

## Boas práticas

- Usar nomes de gates que indiquem o objeto e a decisão produzida.
- Manter verificações pequenas, independentes e combináveis.
- Evitar métricas substitutas que não representem o risco real.
- Testar verificações determinísticas com casos aprovados e reprovados.
- Registrar verificações ignoradas, indisponíveis e inconclusivas.
- Revisar severidades e limites quando evidências reais demonstrarem classificação inadequada.

## Exemplos

### Gate antes da progressão

Um workflow submete um documento ao gate de revisão documental. Falhas obrigatórias retornam ao autor com evidências; o fluxo avança somente depois de nova verificação bem-sucedida ou exceção autorizada.

### Verificação determinística e revisão semântica

Um validador confirma YAML, links e headings de forma determinística. Uma revisão separada avalia coerência e significado. Passar na primeira verificação não substitui a segunda.

### Avaliação assistida por IA

Um prompt identifica possíveis riscos arquiteturais e apresenta evidências. O resultado auxilia o revisor, mas não registra aprovação humana nem aceita risco, conforme `AEK-CON-021`, `AEK-CON-022` e `AEK-CON-027`.

### Verificação indisponível

Um teste obrigatório não pode ser executado. O gate registra estado inconclusivo e impede alegação de verificação completa, conforme `AEK-CON-008` e `AEK-CON-022`.

## Dependências

- [Arquitetura do núcleo do AEK](../README.md), versão 0.2.0, aprovada.
- [Constituição do AEK](../constitution/constitution.md), versão 0.2.0, aprovada.
- [Guia do domínio de contexto](../context/README.md), versão 0.2.0, aprovado.
- [Guia do domínio de workflows](../workflows/README.md), versão 0.2.0, aprovado.
- [Padrão de documentação do AEK](../../docs/standards/documentation-standard.md), versão 0.2.0, aprovado.
- [Roadmap do AI Engineering Kit](../../ROADMAP.md), versão 0.2.0, aprovado.

Os contratos detalhados de quality gate e Definition of Done ainda não existem e serão definidos na Fase 1 do Roadmap. Este guia MUST NOT ser interpretado como evidência de que os gates planejados já estão implementados.

## Riscos e trade-offs

- **Falsa garantia:** muitos gates podem parecer prova de correção; verificações cobrem somente requisitos e evidências declarados.
- **Excesso de controles:** gates em cada etapa podem aumentar custo sem reduzir risco; posicionamento deve ser proporcional.
- **Métricas inadequadas:** números fáceis de medir podem desviar do resultado desejado; critérios precisam manter vínculo com requisitos reais.
- **Variabilidade da IA:** avaliações por modelos podem divergir; evidência, calibração e revisão independente reduzem, mas não eliminam a incerteza.
- **Acoplamento ao workflow:** gates específicos demais perdem reutilização; generalização excessiva perde contexto.
- **Exceções silenciosas:** ignorar falhas enfraquece confiança; toda exceção precisa de autoridade e rastreabilidade adequadas.

## Impacto futuro

Este domínio sustentará Definition of Done, revisão documental, revisão arquitetural, revisão de código e prontidão para lançamento. Workflows, prompts, automação e perfis de adoção dependerão de seus contratos e resultados.

Mudanças futuras em severidade, estados ou evidências podem alterar decisões de progressão. Contratos públicos devem ser versionados e mudanças incompatíveis devem incluir análise de impacto e orientação de migração.

## Critérios de aceitação

- [x] A responsabilidade do domínio e suas exclusões estão explícitas.
- [x] Padrões públicos estão separados de gates e checklists operacionais.
- [x] Produção, orquestração e avaliação possuem responsabilidades distintas.
- [x] Verificações determinísticas, avaliação assistida por IA e julgamento humano estão diferenciados.
- [x] Resultados de aceitação, correção, escalonamento e bloqueio estão representados.
- [x] Exemplos demonstram composição de verificações e limitações da IA.
- [x] Contratos futuros e gates planejados não são apresentados como implementados.
- [x] Dependências, riscos e impacto futuro estão documentados.
- [x] A migração semântica para `pt-BR` foi revisada integralmente.
- [x] O mantenedor humano `algadejesus` revisou e aprovou a versão 0.2.0.

## Referências

- [Arquitetura do núcleo do AEK](../README.md)
- [Constituição do AEK](../constitution/constitution.md)
- [Guia do domínio de contexto](../context/README.md)
- [Guia do domínio de workflows](../workflows/README.md)
- [Padrão de documentação do AEK](../../docs/standards/documentation-standard.md)
- [Roadmap do AI Engineering Kit](../../ROADMAP.md)

## Histórico de versões

| Versão | Data | Autor | Resumo da mudança |
| --- | --- | --- | --- |
| 0.2.0 | 2026-07-20 | Mantenedores do AEK | Migração para português do Brasil, correção dos limites e aprovação por `algadejesus`. |
| 0.1.0 | 2026-07-20 | AEK maintainers | Descrição inicial do domínio de qualidade em inglês, anterior ao padrão documental. |
