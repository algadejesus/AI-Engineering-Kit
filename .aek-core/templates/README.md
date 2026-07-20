---
title: "Templates"
description: "Explica responsabilidade, autoridade e uso correto dos templates reutilizáveis do AEK."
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
profile: "full"
language: "pt-BR"
tags:
  - "templates"
  - "documentacao"
---

# Templates

## Propósito

O diretório `.aek-core/templates/` fornece estruturas reutilizáveis e neutras de conteúdo para documentos e artefatos do núcleo do AEK. Templates reduzem omissões e esforço de revisão sem assumir a autoridade dos padrões que os governam.

## Escopo

### Incluído no escopo

- Templates canônicos e especializados para artefatos do AEK.
- Responsabilidade, precedência, ciclo de vida, localização e regras de extensão.
- Orientação para selecionar, copiar e manter templates.

### Fora do escopo

- Conteúdo específico de projeto ou artefatos concluídos.
- Requisitos normativos pertencentes a standards ou à Constituição.
- Pacotes de adoção destinados a outros repositórios, que pertencem a `templates/` na raiz.
- Variáveis de prompts e payloads de contexto, salvo contrato especializado futuro.

## Público-alvo

Este guia destina-se a mantenedores, contribuidores, revisores e agentes de IA que criam ou evoluem artefatos do AEK.

## Definições

- **Template canônico** — Estrutura geral mínima para documento governado.
- **Template especializado** — Estrutura de um tipo como ADR, RFC, workflow ou context pack.
- **Instância** — Artefato preenchido a partir de um template.
- **Proveniência do template** — Identidade e versão exclusivas da fonte, removidas depois da cópia.
- **Padrão governante** — Documento autoritativo que define os requisitos representados pelo template.

## Princípios

1. Templates fornecem estrutura, não autoridade.
2. Templates permanecem neutros e reutilizáveis.
3. Templates especializados estendem o contrato canônico sem enfraquecê-lo.
4. Orientação deve prevenir omissões sem incentivar preenchimento artificial.
5. Mudanças são versionadas porque afetam artefatos futuros.
6. Conteúdo humano canônico é escrito em português do Brasil.

## Arquitetura

```mermaid
flowchart TD
    S[Padrão de documentação] -->|governa| C[Template documental canônico]
    C -->|base para| ST[Templates especializados]
    C -->|origina| D[Documentos gerais]
    ST -->|originam| A[Artefatos especializados]
    Q[Quality gates futuros] -->|validam| C
    Q -->|validam| ST
    Q -->|validam| D
    Q -->|validam| A
```

O [Padrão de documentação do AEK](../../docs/standards/documentation-standard.md) é autoritativo. O [template documental canônico](document-template.md) expressa sua estrutura geral. Templates especializados podem adicionar metadados ou seções, mantendo compatibilidade com o padrão.

## Diretrizes

- Autores MUST iniciar documentos gerais a partir de `document-template.md` até existir template especializado aprovado.
- Autores MUST ler o padrão governante antes de usar ou alterar um template.
- Autores MUST substituir `category` e `profile` da fonte pelos valores da instância.
- Instâncias MUST reiniciar em `version: "0.1.0"`, `status: "draft"` e `language: "pt-BR"`.
- Autores MUST substituir autoria e responsabilidade, limpar `reviewers` e definir datas da instância.
- Autores MUST remover `template_id`, `template_version`, `template_updated` e o histórico exclusivo da fonte.
- Comentários de orientação, placeholders e seções condicionais não aplicáveis MUST ser removidos antes da revisão.
- Templates MUST NOT conter decisões específicas, fatos reais sensíveis, credenciais ou dados de projeto.
- Template especializado MUST identificar padrão governante e categoria pretendida.
- Template MUST NOT enfraquecer requisito de autoridade superior.
- Mudança da fonte MUST atualizar `version`, `template_version`, `template_updated` e o histórico da fonte.
- Referência relativa MUST ser placeholder ou recalculada a partir do destino da instância.
- Documento existente MUST NOT ser migrado automaticamente apenas porque o template mudou; é necessária avaliação de compatibilidade.

## Boas práticas

- Escolher o template aprovado mais específico para o artefato.
- Manter orientações curtas e acionáveis.
- Preferir uma representação canônica a templates quase duplicados.
- Revisar mudanças contra ao menos um exemplo realista.
- Automatizar somente depois de o contrato estar suficientemente estável.

## Exemplos

### Criação de documento geral

1. Copie `document-template.md` para o destino usando filename lowercase kebab-case.
2. Substitua metadados, título e placeholders.
3. Selecione `full` ou `compact` e preencha as seções aplicáveis.
4. Recalcule referências relativas a partir do arquivo de destino.
5. Remova proveniência e histórico da fonte, comentários e seções não aplicáveis.
6. Verifique critérios e avance para `in-review` quando estiver pronto.

### Escolha de template especializado

Uma decisão arquitetural deve usar um template ADR aprovado quando ele existir. Na ausência dele, o template canônico pode ser usado, desde que contexto, alternativas, resultado e consequências sejam registrados.

## Dependências

- [Padrão de documentação do AEK](../../docs/standards/documentation-standard.md), versão 0.2.0, aprovado.
- [Template documental canônico](document-template.md), versão 0.2.0, aprovado.

## Riscos e trade-offs

- **Proliferação:** templates sobrepostos aumentam escolha e manutenção; novos tipos exigem contrato recorrente distinto.
- **Falsa conformidade:** preencher headings não garante qualidade; revisão deve avaliar significado.
- **Deriva:** templates podem ficar atrás dos padrões; o padrão prevalece.
- **Migração:** mudanças estruturais podem afetar muitos documentos e exigem avaliação explícita.
- **Vocabulário híbrido:** identificadores técnicos em inglês permanecem necessários, mesmo com experiência humana em português.

## Impacto futuro

O diretório deverá receber templates especializados para ADRs, RFCs, workflows, context packs, prompts e quality gates. Sua relação estável com padrões permitirá scaffolding e validação sem acoplar o AEK a um modelo de IA.

## Critérios de aceitação

- [x] Responsabilidade e autoridade dos templates são explícitas.
- [x] Papéis canônico e especializado estão separados.
- [x] Proveniência da fonte e metadados da instância estão separados.
- [x] Referências copiadas são relativas ao destino.
- [x] Regras de uso e extensão seguem o padrão documental `0.2.0`.
- [x] Idioma humano e identificadores técnicos têm regras distintas.
- [x] Riscos, migração e evolução futura estão documentados.
- [x] A aprovação da versão inglesa `0.1.0` permanece no histórico.
- [x] A migração semântica para `pt-BR` foi revisada integralmente.
- [x] O mantenedor humano `algadejesus` aprovou a versão `0.2.0`.

## Referências

- [Padrão de documentação do AEK](../../docs/standards/documentation-standard.md)
- [Template documental canônico](document-template.md)
- [Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html)

## Histórico de versões

| Versão | Data | Autor | Resumo da mudança |
| --- | --- | --- | --- |
| 0.2.0 | 2026-07-20 | Mantenedores do AEK | Migração canônica para português do Brasil. |
| 0.1.0 | 2026-07-20 | AEK maintainers | Primeira versão em inglês, aprovada por `algadejesus`. |
