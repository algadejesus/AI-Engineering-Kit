---
title: "Arquitetura de governança da contribuição"
description: "Define responsabilidades, limites de autoridade e o fluxo inicial para contribuições, conduta, segurança e decisões no AEK."
version: "0.1.4"
status: "approved"
authors:
  - "Mantenedores do AEK"
reviewers:
  - "algadejesus"
owner: "Mantenedores do AEK"
created: "2026-07-21"
updated: "2026-07-21"
category: "architecture"
profile: "full"
language: "pt-BR"
tags:
  - "contribuicao"
  - "governanca"
  - "seguranca"
  - "decisoes"
---

# Arquitetura de governança da contribuição

## Propósito

Esta arquitetura define como o AI Engineering Kit (AEK) organizará a participação de contribuidores humanos e agentes de IA sem dispersar autoridade, misturar políticas com procedimentos ou expor relatos sensíveis. Ela estabelece os limites e as relações dos futuros artefatos comunitários antes de sua implementação.

O objetivo imediato é permitir que cada política futura tenha responsabilidade única, autoridade reconhecível e um caminho de evolução compatível com GitHub. Este documento não abre ainda um processo público de contribuição.

## Escopo

### Incluído no escopo

- Papéis e limites de autoridade aplicáveis à contribuição.
- Classificação inicial de mudanças e respectivos caminhos de revisão.
- Responsabilidades dos futuros artefatos de contribuição, conduta, segurança e decisões.
- Fluxo mínimo entre proposta, revisão, aprovação humana e integração.
- Participação permitida de agentes de IA e evidências exigidas.

### Fora do escopo

- Texto definitivo das políticas comunitárias.
- Seleção de plataforma externa para relatos privados de vulnerabilidade.
- Templates de issues e pull requests, automações ou regras de proteção de branch.
- Contrato completo de ADR e RFC, planejado para a Fase 1.
- Processo de lançamento, suporte ou eleição de mantenedores.

## Público-alvo

Mantenedores, contribuidores, revisores, responsáveis por segurança e agentes de IA que precisem compreender como uma mudança poderá avançar no repositório.

## Contexto

O AEK já possui autoridade de produto, Constituição, padrão documental e instruções para agentes. Falta uma camada que traduza essas autoridades em uma superfície pública de colaboração. Criar diretamente vários arquivos comunitários sem definir seus limites aumentaria duplicação, conflitos normativos e manutenção.

Esta arquitetura separa primeiro as responsabilidades. Os artefatos operacionais serão criados em tarefas independentes e somente serão apresentados como políticas vigentes depois de revisão e aprovação humanas.

## Definições

- **Contribuição** — Proposta de alteração em código, documentação, configuração, automação ou governança do AEK.
- **Mudança material** — Alteração que afeta autoridade, comportamento normativo, compatibilidade, segurança, arquitetura pública ou consumidores existentes.
- **Triagem** — Classificação inicial de escopo, sensibilidade, impacto e caminho de revisão.
- **Aprovação** — Decisão humana explícita que autoriza uma proposta a avançar; resposta de agente de IA não constitui aprovação.
- **Relato sensível** — Informação cuja publicação pode aumentar risco, como vulnerabilidade ainda não corrigida ou dado pessoal.
- **Registro de decisão** — Evidência durável do contexto, alternativas e consequências de uma decisão material.

## Princípios

1. Uma responsabilidade normativa deve possuir uma fonte canônica.
2. Aprovação, aceitação de risco e aplicação de sanções permanecem humanas.
3. Segurança privada não deve depender de issue pública.
4. O rigor da revisão deve ser proporcional ao impacto e à reversibilidade.
5. Evidências verificáveis devem acompanhar alegações de conclusão.
6. Agentes de IA podem apoiar o processo, mas não representar identidade, consenso ou autoridade humana.
7. O processo inicial deve funcionar manualmente antes de ser automatizado.

## Arquitetura

### Superfície de governança planejada

| Artefato | Responsabilidade exclusiva | Autoridade | Estado atual |
| --- | --- | --- | --- |
| `CONTRIBUTING.md` | Porta de entrada, preparação, fluxo de proposta, revisão e critérios para pull requests. | Política aprovada de contribuição e documentos superiores. | Aprovado `0.1.0`. |
| `CODE_OF_CONDUCT.md` | Comportamento comunitário esperado, aplicação, canais e atribuições. | Política comunitária aprovada e autoridade humana responsável. | Planejado. |
| `SECURITY.md` | Escopo de segurança, versões suportadas, canal privado e expectativas de resposta. | Política de segurança aprovada e responsável humano designado. | Rascunho `0.1.0`; canal ainda inativo. |
| `docs/decisions/` | Registros de decisões materiais aprovadas e suas substituições. | Futuro padrão de ADR/RFC da Fase 1. | Reservado; não criar ADRs antes do padrão. |
| `.github/` | Formulários, templates e automação que implementam políticas aprovadas. | Artefatos canônicos acima; nunca cria política própria. | Adiado até regras estáveis. |

`CONTRIBUTING.md` deve orientar e referenciar as outras políticas, sem copiar seu conteúdo. `CODE_OF_CONDUCT.md` e `SECURITY.md` devem manter seus próprios canais e responsáveis. Registros de decisão explicam decisões materiais, mas não substituem padrões ou políticas vigentes.

### Fluxo de contribuição

```mermaid
flowchart TD
    P[Proposta] --> T[Triagem humana]
    T --> C{Classificação}
    C -->|Rotineira e reversível| R[Revisão proporcional]
    C -->|Material| D[Análise de decisão e impacto]
    C -->|Segurança sensível| S[Canal privado de segurança]
    C -->|Conduta| E[Canal de aplicação de conduta]
    D --> R
    R --> V[Verificações e evidências]
    V --> A{Aprovação humana}
    A -->|Aprovada| I[Integração]
    A -->|Alterações solicitadas| P
    A -->|Rejeitada| F[Encerramento com justificativa pública adequada]
    S --> H[Tratamento por responsável autorizado]
    E --> H
```

Relatos sensíveis saem deliberadamente do fluxo público. O resultado publicável deve conter somente informação segura e necessária, respeitando privacidade, investigação e eventual coordenação de correção.

### Classificação inicial de mudanças

| Classe | Exemplos | Revisão mínima pretendida |
| --- | --- | --- |
| Rotineira | Correção editorial, link, exemplo sem efeito normativo. | Escopo, consistência, links e verificação proporcional. |
| Material | Nova regra, mudança arquitetural, compatibilidade, contrato público. | Motivação, alternativas, trade-offs, riscos, impacto futuro e aprovação humana explícita. |
| Segurança | Vulnerabilidade, segredo, abuso de permissão ou exposição de dados. | Canal privado, acesso mínimo, responsável autorizado e divulgação coordenada. |
| Comunitária | Conduta, moderação, conflito de interesse ou sanção. | Confidencialidade proporcional, imparcialidade humana e processo definido na política de conduta. |

A triagem pode reclassificar uma proposta quando novas evidências surgirem. Urgência não elimina registro, verificação ou revisão posterior.

### Papéis e autoridade

| Papel | Pode | Não pode |
| --- | --- | --- |
| Contribuidor | Propor mudanças, fornecer evidências e responder à revisão. | Aprovar a própria mudança em nome do projeto quando revisão independente for exigida. |
| Autor | Delimitar escopo, explicar decisões, verificar e corrigir a proposta. | Ocultar incerteza, falha de verificação ou impacto conhecido. |
| Revisor humano | Solicitar mudanças, avaliar evidências e recomendar decisão. | Declarar consenso inexistente ou ignorar conflito de interesse relevante. |
| Mantenedor autorizado | Priorizar, aprovar, integrar, rejeitar e aceitar risco dentro de sua autoridade. | Delegar aprovação ou aceitação de risco a um agente de IA. |
| Responsável por segurança ou conduta | Tratar relatos restritos conforme a política aplicável. | Expor informação sensível sem necessidade e autorização. |
| Agente de IA | Analisar, redigir, implementar, verificar e relatar sob autorização explícita. | Aprovar, aceitar risco, aplicar sanção, representar identidade humana ou ampliar escopo por conta própria. |

No estágio atual, `algadejesus` exerce o papel humano de mantenedor e aprovador documentado. A futura ampliação da equipe deverá definir delegação, substituição, conflitos de interesse e quórum sem depender de conhecimento informal.

### Decisão inicial de relato de segurança

- **Canal exclusivo:** GitHub Private Vulnerability Reporting.
- **Responsável inicial:** `algadejesus`.
- **Contingência pública:** nenhuma; e-mail pessoal ou dedicado não será publicado nesta etapa.
- **Pré-requisito operacional:** o projeto deve possuir um repositório público no GitHub e o recurso de relato privado deve ser habilitado por pessoa com permissão administrativa.
- **Estado atual:** decisão aprovada, canal ainda indisponível porque este repositório local não possui remoto GitHub configurado.

`SECURITY.md` MUST NOT declarar o canal como disponível antes de sua habilitação ser verificada no repositório público. Depois da ativação, `algadejesus` deve habilitar notificações adequadas e confirmar acesso aos relatos antes da aprovação da política.

## Diretrizes

- Cada política futura MUST possuir propósito, escopo, responsável, canal aplicável, ciclo de revisão e histórico de versões.
- `CONTRIBUTING.md` MUST ser a entrada pública para propostas e MUST referenciar as fontes canônicas relevantes.
- `CONTRIBUTING.md` MUST NOT duplicar regras de conduta, segurança, Constituição ou padrões técnicos.
- `SECURITY.md` MUST fornecer um caminho privado antes que relatos de vulnerabilidade sejam solicitados publicamente.
- `CODE_OF_CONDUCT.md` MUST identificar como relatar ocorrências e quem possui autoridade para tratá-las antes de avançar para `approved`.
- Mudança material MUST documentar motivação, alternativas, trade-offs, riscos, impacto futuro e critérios de aceitação.
- Aprovação e aceitação de risco MUST ser registradas por pessoa autorizada.
- Agente de IA MUST declarar verificações executadas, limitações e qualquer etapa que dependa de julgamento humano.
- Automação futura MUST implementar política aprovada e MUST NOT inferir autorização ausente.
- Dados pessoais, credenciais e detalhes exploráveis de vulnerabilidades MUST NOT ser registrados em artefatos públicos.

## Boas práticas

- Começar com processos manuais curtos e adicionar automação somente após repetição demonstrada.
- Manter pull requests pequenos, com uma mudança coerente e vínculos para decisões aplicáveis.
- Separar comentários obrigatórios de revisão de sugestões opcionais.
- Registrar rejeições materiais com justificativa suficiente para evitar repetição, sem divulgar informação sensível.
- Preferir revisão independente quando houver mais de um mantenedor disponível.

## Exemplos

### Correção editorial

Uma pessoa corrige um link quebrado sem alterar significado normativo. A proposta é classificada como rotineira, inclui verificação do destino e pode seguir revisão proporcional sem ADR.

### Mudança constitucional

Uma proposta altera limites de autonomia de agentes. Ela é material, deve seguir o processo de emenda constitucional, apresentar alternativas e impacto, e exige aprovação humana explícita. Um agente de IA pode preparar a análise, mas não ratificá-la.

### Vulnerabilidade não corrigida

Um pesquisador identifica forma de um workflow expor segredos. O relato não deve ser aberto em issue pública; seguirá o canal privado definido em `SECURITY.md` depois que a política for aprovada e o recurso estiver ativo. A publicação ocorre somente quando houver informação segura e decisão humana apropriada.

## Dependências

- [Carta do Projeto](../../PROJECT_CHARTER.md), versão `0.2.3`, aprovada.
- [Constituição do AEK](../../.aek-core/constitution/constitution.md), versão `0.2.0`, aprovada.
- [Padrão de documentação do AEK](../standards/documentation-standard.md), versão `0.2.0`, aprovado.
- [Instruções canônicas para agentes](../../AGENTS.md), versão `0.1.0`, aprovadas.
- [Roadmap do AEK](../../ROADMAP.md), versão `0.2.11`, aprovado.

O padrão de ADR/RFC ainda não existe. Esta arquitetura reserva seu limite, mas não define identificadores, estados ou processo de substituição que pertencem à Fase 1.

## Riscos e trade-offs

- **Fragmentação:** políticas separadas exigem navegação entre arquivos; responsabilidade única reduz conflitos e permite evolução independente.
- **Processo manual:** a ausência inicial de automação aumenta esforço; evita codificar regras ainda instáveis.
- **Mantenedor único:** decisões podem sofrer gargalo e pouca independência; a arquitetura registra o risco sem inventar uma equipe inexistente.
- **Canal de segurança ainda indisponível:** o canal foi definido, mas depende de repositório público e ativação administrativa no GitHub; `SECURITY.md` não pode apresentá-lo como operacional antes dessa verificação.
- **Classificação ambígua:** mudanças podem atravessar classes; triagem humana e reclassificação explícita reduzem tratamento inadequado.
- **Documentação antes da prática:** o fluxo ainda não possui evidência de contribuições externas; futuras políticas devem ser ajustadas com uso real.

## Impacto futuro

Esta arquitetura aprovada orienta a criação independente de `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md` e `SECURITY.md`. A Fase 1 adicionará o contrato de ADR/RFC; somente depois disso registros formais de decisão deverão ser produzidos em `docs/decisions/`.

Templates e automações em `.github/` deverão declarar qual versão das políticas implementam. Mudanças futuras de papéis, canais ou autoridade exigirão análise de migração para links, templates, proteção de branch e expectativas públicas já adotadas.

## Critérios de aceitação

- [x] As responsabilidades de contribuição, conduta, segurança e decisões estão separadas.
- [x] Autoridade humana e limites de agentes de IA estão explícitos.
- [x] O fluxo diferencia mudanças rotineiras, materiais e relatos sensíveis.
- [x] Artefatos planejados não são apresentados como políticas disponíveis.
- [x] Dependências e adiamentos da Fase 1 estão registrados.
- [x] Exemplos, riscos, trade-offs e impacto futuro estão documentados.
- [x] Canal privado e responsável inicial por relatos de segurança foram definidos por decisão humana.
- [x] O mantenedor humano `algadejesus` revisou e aprovou a versão `0.1.0`.

## Referências

- [Carta do Projeto](../../PROJECT_CHARTER.md)
- [Constituição do AEK](../../.aek-core/constitution/constitution.md)
- [Arquitetura do núcleo](../../.aek-core/README.md)
- [Roadmap do AEK](../../ROADMAP.md)
- [Padrão de documentação](../standards/documentation-standard.md)
- [Instruções para agentes](../../AGENTS.md)

## Histórico de versões

| Versão | Data | Autor | Resumo da mudança |
| --- | --- | --- | --- |
| 0.1.4 | 2026-07-21 | Mantenedores do AEK | Registro da política de segurança em rascunho. |
| 0.1.3 | 2026-07-21 | Mantenedores do AEK | Definição do GitHub Private Vulnerability Reporting como canal exclusivo e de `algadejesus` como responsável inicial. |
| 0.1.2 | 2026-07-21 | Mantenedores do AEK | Registro da aprovação de `CONTRIBUTING.md`. |
| 0.1.1 | 2026-07-21 | Mantenedores do AEK | Registro do estado inicial de `CONTRIBUTING.md`. |
| 0.1.0 | 2026-07-21 | Mantenedores do AEK | Arquitetura inicial de governança da contribuição aprovada por `algadejesus`. |
