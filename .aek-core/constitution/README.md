---
title: "Domínio constitucional"
description: "Apresenta a responsabilidade, a autoridade, os limites e o modelo de manutenção do domínio constitucional do AEK."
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
  - "constituicao"
  - "governanca"
---

# Domínio constitucional

## Propósito

O diretório `.aek-core/constitution/` contém as regras comportamentais de maior autoridade definidas dentro do AEK. Sua [Constituição](constitution.md) governa como agentes de IA interpretam autoridade, exercem autonomia, protegem pessoas e sistemas, relatam evidências, resolvem conflitos e escalonam decisões.

A Constituição é estável, mas não imutável. Ela pode mudar somente por emendas explícitas, versionadas e governadas por pessoas.

## Escopo

### Incluído no escopo

- Navegação dos artefatos do domínio constitucional.
- Limites entre regras constitucionais e artefatos de autoridade inferior.
- Orientação para classificar propostas de cláusulas e emendas.
- Dependências e modelo de manutenção do domínio.

### Fora do escopo

- Redefinição ou duplicação das cláusulas de [constitution.md](constitution.md).
- Procedimentos de tarefas, prompts, instruções de ferramentas e contratos de saída.
- Padrões específicos de domínios e políticas específicas de organizações.
- Fatos de contexto ou estado do ambiente de execução.
- Implementação de quality gates.
- Concessão de capacidades, acesso a sistemas ou permissões.

## Público-alvo

Este guia destina-se a mantenedores, adotantes, autores de workflows e prompts, revisores, partes interessadas em segurança e agentes de IA que navegam pelo núcleo do AEK.

## Definições

- **Regra constitucional** — Requisito comportamental universal identificado por um ID estável de cláusula.
- **Autoridade superior** — Fonte legítima cujos requisitos restringem camadas inferiores.
- **Emenda** — Mudança revisada e versionada no significado constitucional.
- **Ratificação** — Aprovação humana explícita que permite a uma versão constitucional avançar para `approved`.

## Arquitetura

```mermaid
flowchart TD
    PC[Carta do projeto] -->|define limites estratégicos| C[Constituição]
    C -->|restringe| CX[Contexto]
    C -->|restringe| W[Workflows]
    C -->|restringe| P[Prompts]
    C -->|define requisitos para| Q[Qualidade]
    T[Templates] -->|fornecem somente estrutura| C
    Q -->|verifica conformidade observável| C
```

A Carta do Projeto define o que é o AEK. A Constituição define o comportamento universal permitido dentro desses limites de produto. Padrões, decisões arquiteturais, workflows, contratos de contexto, quality gates, prompts, templates e instruções de tarefas operam abaixo da Constituição.

## Diretrizes

- Obrigações universais de agentes MUST ser definidas em [constitution.md](constitution.md), não neste guia.
- Uma cláusula proposta MUST ser aplicável entre modelos, workflows, repositórios e domínios de engenharia.
- Regras específicas de tarefa ou domínio MUST ser colocadas no padrão ou workflow de nível inferior apropriado.
- Cláusulas constitucionais MUST utilizar identificadores estáveis para rastreabilidade.
- Artefatos de nível inferior MUST referenciar as cláusulas aplicáveis em vez de redefini-las.
- Emendas MUST seguir o processo de emenda da Constituição e o Padrão de documentação do AEK.
- Somente pessoas autorizadas MAY ratificar uma versão constitucional.
- Este README MUST permanecer informativo e MUST NOT criar autoridade constitucional própria.

## Boas práticas

- Manter a Constituição menor e mais estável do que as camadas que ela governa.
- Testar cláusulas propostas em workflows diversos antes de tratá-las como universais.
- Preferir declarações aplicáveis a linguagem meramente aspiracional.
- Usar exemplos para esclarecer limites sem incorporar procedimentos às cláusulas.
- Mapear futuros quality gates para os identificadores das cláusulas constitucionais.

## Exemplos

### Regra que pertence à Constituição

“Um agente não pode fabricar resultados de testes.” Essa regra é universal, independentemente de modelo, repositório, ferramenta ou workflow. A formulação normativa canônica permanece em `AEK-CON-005`.

### Regra que não pertence à Constituição

“Uma mudança em Python deve passar pelo Ruff.” Esse é um requisito de qualidade específico de tecnologia e pertence a um padrão de engenharia ou perfil de qualidade aplicável.

### Emenda em vez de exceção no ambiente de execução

Se evidências recorrentes de adoção demonstrarem que um limite constitucional está incorreto, os mantenedores propõem e revisam uma emenda. Um prompt não pode enfraquecer silenciosamente o limite para uma única tarefa.

## Dependências

- [Constituição do AEK](constitution.md), versão 0.2.0, aprovada.
- [Carta do projeto AI Engineering Kit](../../PROJECT_CHARTER.md), versão 0.2.2, aprovada.
- [Padrão de documentação do AEK](../../docs/standards/documentation-standard.md), versão 0.2.0, aprovado.

## Riscos e trade-offs

- **Centralização excessiva:** mover regras comuns de engenharia para a Constituição a tornaria instável; o teste de universalidade protege os limites do domínio.
- **Especificação insuficiente:** regras muito abstratas podem variar entre modelos; identificadores estáveis, exemplos e controles de nível inferior reduzem a ambiguidade.
- **Falsa aplicação:** documentação isolada não garante comportamento; workflows, permissões, gates e revisão humana devem aplicar requisitos observáveis.
- **Emendas lentas:** governança deliberada aumenta o custo de mudança, mas protege os artefatos dependentes contra incompatibilidades casuais.

## Impacto futuro

Este domínio será a principal fonte de rastreabilidade para requisitos de comportamento de agentes. Futuros workflows, prompts, contratos de contexto, quality gates e adaptadores de fornecedores devem declarar quais cláusulas constitucionais implementam ou verificam.

Mudanças neste domínio podem afetar todo o framework e devem incluir análise de compatibilidade e planejamento de migração.

## Critérios de aceitação

- [x] A responsabilidade e a autoridade do domínio estão explícitas.
- [x] Estabilidade governada está diferenciada de imutabilidade.
- [x] Assuntos constitucionais e de níveis inferiores estão separados.
- [x] Ratificação e responsabilidade por emendas permanecem humanas.
- [x] Os exemplos esclarecem o limite de universalidade.
- [x] As dependências refletem as versões aprovadas atuais.
- [x] Riscos e impacto futuro estão documentados.
- [x] A migração semântica para `pt-BR` foi revisada integralmente.
- [x] O mantenedor humano `algadejesus` revisou e aprovou a versão 0.2.0.

## Referências

- [Constituição do AEK](constitution.md)
- [Carta do projeto AI Engineering Kit](../../PROJECT_CHARTER.md)
- [Padrão de documentação do AEK](../../docs/standards/documentation-standard.md)

## Histórico de versões

| Versão | Data | Autor | Resumo da mudança |
| --- | --- | --- | --- |
| 0.2.0 | 2026-07-20 | Mantenedores do AEK | Migração para português do Brasil, alinhamento constitucional e aprovação por `algadejesus`. |
| 0.1.0 | 2026-07-20 | AEK maintainers | Guia inicial do domínio constitucional em inglês; não aprovado. |
