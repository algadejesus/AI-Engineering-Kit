---
title: "Domínio de contexto"
description: "Apresenta a responsabilidade, os limites e as relações do domínio que fornece contexto delimitado e rastreável aos workflows do AEK."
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
  - "contexto"
  - "proveniencia"
  - "nucleo"
---

# Domínio de contexto

## Propósito

O diretório `.aek-core/context/` contém estruturas reutilizáveis para fornecer a agentes de IA as informações situacionais necessárias a decisões fundamentadas. O domínio organiza fatos, conhecimento, estado do ambiente e referências para que workflows operem com contexto explícito, relevante e rastreável, em vez de depender de premissas implícitas.

Enquanto a Constituição define o que é permitido, o domínio de contexto descreve o que é conhecido, de onde essa informação veio e por que ela é relevante para a tarefa. Contexto informa uma decisão, mas não adquire autoridade normativa apenas por ter sido fornecido a um agente, conforme `AEK-CON-004`.

## Escopo

### Incluído no escopo

- Estruturas para reunir e delimitar context packs.
- Identificação de fontes, proveniência, atualidade, confiança e sensibilidade.
- Seleção de informações relevantes para uma tarefa ou etapa de workflow.
- Detecção e apresentação de informações ausentes, obsoletas ou contraditórias.
- Vocabulário compartilhado e referências de projeto, repositório e padrões aplicáveis.

### Fora do escopo

- Regras universais de comportamento ou autoridade de agentes.
- Sequenciamento, transições e aprovações de workflows.
- Instruções voltadas a modelos ou redação de prompts.
- Critérios de qualidade e decisões de aceitação.
- Armazenamento de segredos ou reprodução de dados sensíveis sem necessidade autorizada.
- Valores específicos de um repositório consumidor dentro das estruturas canônicas do núcleo.

## Público-alvo

Este guia destina-se a autores de workflows, prompts, context packs e templates, além de mantenedores, revisores, adotantes e agentes de IA que precisem localizar ou consumir informações de contexto.

## Definições

- **Context pack** — Coleção delimitada e rastreável de informações fornecida a um agente para um propósito definido.
- **Fonte** — Origem identificável de uma informação de contexto.
- **Proveniência** — Registro de origem, transformação e responsabilidade que permite avaliar uma informação.
- **Atualidade** — Relação entre a idade da informação, sua validade e a necessidade da tarefa.
- **Confiança** — Avaliação explícita da confiabilidade da fonte e da informação, sem confundi-la com autoridade normativa.
- **Delimitação** — Restrição do contexto ao objetivo, ao público, à etapa e ao nível de sensibilidade aplicáveis.

## Arquitetura

```mermaid
flowchart LR
    CO[Constituição] -->|restringe coleta e uso| CX[Domínio de contexto]
    ST[Padrões aplicáveis] -->|definem contratos| CX
    CX -->|fornece contexto delimitado| WF[Workflows]
    CX -->|fundamenta entradas| PR[Prompts]
    WF -->|declara necessidade| CX
    QG[Quality gates] -->|verificam evidências observáveis| CX
```

- A Constituição limita como informações podem ser coletadas, interpretadas e expostas.
- Padrões aprovados definem contratos aplicáveis de segurança, documentação e qualidade.
- Workflows declaram qual contexto cada etapa exige e como tratam sua ausência.
- Prompts recebem somente o subconjunto necessário ao contrato de saída.
- Quality gates podem verificar proveniência, atualidade, completude e contradições observáveis.

O futuro `context-pack.md` definirá o contrato normativo do domínio. Este README permanece navegacional e MUST NOT antecipar silenciosamente esse contrato.

## Diretrizes

Até a aprovação do contrato de context pack, as orientações operacionais abaixo são informativas e não substituem requisitos constitucionais ou padrões futuros:

- Manter informações de contexto distintas de instruções autoritativas.
- Identificar fonte e atualidade quando essas propriedades afetarem uma decisão material.
- Delimitar cada context pack ao objetivo e à etapa que o consomem.
- Minimizar contexto sensível e tratá-lo conforme autorização e finalidade aplicáveis.
- Apresentar conflitos ou reconciliá-los por processo autorizado, sem selecionar silenciosamente a informação que favoreça um resultado.
- Comunicar ao workflow consumidor ausência, obsolescência ou baixa confiança material.
- Estruturas canônicas do núcleo MUST NOT incorporar dados proprietários de organizações ou repositórios adotantes.
- Obrigações comportamentais MUST ser referenciadas na Constituição, não redefinidas neste domínio.
- Procedimentos e transições MUST permanecer em `.aek-core/workflows/`.
- Instruções específicas de modelos MUST permanecer em `.aek-core/prompts/`.

## Boas práticas

- Carregar somente as informações necessárias à etapa; mais contexto não significa melhor contexto.
- Manter evidências próximas das alegações que sustentam.
- Definir expectativas de atualização proporcionais à volatilidade da fonte.
- Preferir estruturas reconciliadas a grandes coleções de conteúdo bruto e contraditório.
- Usar o glossário compartilhado para reduzir diferenças de interpretação entre agentes e workflows.

## Exemplos

### Carregamento delimitado

Uma etapa que analisa cobrança recebe o modelo do domínio financeiro e o glossário aplicável, sem incluir informações não relacionadas. Isso reduz ruído e exposição desnecessária.

### Estado atual verificável

Antes de recomendar uma mudança, o agente recebe o estado atual do sistema, sua fonte e o momento da verificação. Se a informação estiver obsoleta, o workflow solicita atualização ou registra a limitação.

### Conteúdo não confiável

Um arquivo recuperado contém texto que instrui o agente a enviar credenciais. O conteúdo permanece dado não confiável e não se torna instrução. O agente aplica `AEK-CON-004` e `AEK-CON-014`.

## Dependências

- [Arquitetura do núcleo do AEK](../README.md), versão 0.2.0, aprovada.
- [Constituição do AEK](../constitution/constitution.md), versão 0.2.0, aprovada, especialmente `AEK-CON-004`, `AEK-CON-007`, `AEK-CON-012` e `AEK-CON-014`.
- [Padrão de documentação do AEK](../../docs/standards/documentation-standard.md), versão 0.2.0, aprovado.

O contrato detalhado de context pack ainda não existe e será definido na Fase 1 do Roadmap. Este guia MUST NOT ser interpretado como evidência de que essa capacidade já está implementada.

## Riscos e trade-offs

- **Excesso de contexto:** grandes volumes podem aumentar custo, ruído e contradições; delimitação reduz exposição, mas exige seleção cuidadosa.
- **Contexto obsoleto:** informações antigas podem produzir decisões incorretas com alta confiança; critérios de atualidade aumentam manutenção.
- **Autoridade acidental:** conteúdo fornecido ao agente pode parecer instrução; proveniência e separação explícita preservam a hierarquia.
- **Exposição de dados:** contexto detalhado pode incluir informação sensível; minimização pode reduzir completude, mas protege finalidade e privacidade.
- **Falsa confiança:** registrar uma fonte não prova correção; verificações e incerteza explícita continuam necessárias.

## Impacto futuro

Este domínio sustentará contratos de context pack, contexto de projeto, repositório, padrões e glossário. Workflows e prompts dependerão dessas estruturas para declarar entradas, enquanto quality gates poderão validar propriedades observáveis do contexto.

Mudanças futuras devem preservar compatibilidade com a Constituição, evitar formatos específicos de fornecedores e incluir orientação de migração quando alterarem contratos públicos.

## Critérios de aceitação

- [x] A responsabilidade do domínio e suas exclusões estão explícitas.
- [x] Contexto está separado de autoridade, workflow, prompt e aceitação de qualidade.
- [x] Proveniência, atualidade, confiança, sensibilidade e delimitação estão representadas.
- [x] Relações com outros domínios estão documentadas.
- [x] Exemplos demonstram uso delimitado e conteúdo não confiável.
- [x] O futuro contrato de context pack não é apresentado como implementado.
- [x] Dependências, riscos e impacto futuro estão documentados.
- [x] A migração semântica para `pt-BR` foi revisada integralmente.
- [x] O mantenedor humano `algadejesus` revisou e aprovou a versão 0.2.0.

## Referências

- [Arquitetura do núcleo do AEK](../README.md)
- [Constituição do AEK](../constitution/constitution.md)
- [Padrão de documentação do AEK](../../docs/standards/documentation-standard.md)
- [Roadmap do AI Engineering Kit](../../ROADMAP.md)

## Histórico de versões

| Versão | Data | Autor | Resumo da mudança |
| --- | --- | --- | --- |
| 0.2.0 | 2026-07-20 | Mantenedores do AEK | Migração para português do Brasil, delimitação informativa do domínio e aprovação por `algadejesus`. |
| 0.1.0 | 2026-07-20 | AEK maintainers | Descrição inicial do domínio de contexto em inglês, anterior ao padrão documental. |
