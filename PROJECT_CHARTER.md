---
title: "Carta do projeto AI Engineering Kit"
description: "Define missão, limites do produto, partes interessadas, governança e critérios de sucesso do AI Engineering Kit."
version: "0.2.3"
status: "approved"
authors:
  - "Mantenedores do AEK"
reviewers:
  - "algadejesus"
owner: "Mantenedores do AEK"
created: "2026-07-20"
updated: "2026-07-21"
category: "charter"
profile: "full"
language: "pt-BR"
tags:
  - "governanca"
  - "projeto"
  - "estrategia"
---

# Carta do projeto AI Engineering Kit

## Propósito

Esta Carta estabelece o contrato estratégico do AI Engineering Kit (AEK). Ela define por que o AEK existe, a quem atende, o que será e o que não será, como sua evolução será governada e como seu sucesso será avaliado.

O AEK existe para tornar a engenharia de software assistida por IA consistente, revisável, repetível e independente de um único modelo ou fornecedor. O framework trata sistemas de IA como colaboradores de engenharia restritos por contratos explícitos de arquitetura, contexto, workflow e qualidade.

## Escopo

### Incluído no escopo

- Princípios neutros em relação a modelos para engenharia de software assistida por IA.
- Padrões versionados para arquitetura, documentação, segurança, qualidade e entrega.
- Workflows, prompts, context packs, templates, checklists e exemplos reutilizáveis.
- Quality gates e critérios de aceitação para trabalho produzido com assistência de IA.
- Supervisão humana, escalonamento, rastreabilidade e registro de decisões.
- Convenções de repositório e contribuição orientadas ao GitHub.
- Orientação interpretável por sistemas de IA atuais e futuros.

### Fora do escopo

- Construir ou hospedar um modelo fundacional.
- Substituir responsabilidade humana por decisões de produto, arquitetura, segurança ou lançamento.
- Fornecer ambiente de execução (`runtime`) ou plataforma de orquestração de agentes autônomos de uso geral.
- Exigir fornecedor, modelo, IDE, linguagem ou framework de aplicação específico.
- Armazenar segredos, credenciais, dados operacionais privados ou contexto proprietário de uma organização no framework público.
- Garantir correção, segurança ou conformidade jurídica somente por prompts ou revisão gerada por IA.
- Tornar-se uma coleção de prompts desconectados, sem contratos e controles de qualidade compartilhados.

## Público-alvo

O AEK destina-se a:

- Engenheiros de software que usam IA em análise, projeto, implementação, revisão, testes e manutenção.
- Arquitetos que estabelecem práticas repetíveis de engenharia assistida por IA.
- Líderes de engenharia responsáveis por qualidade, segurança e risco de entrega.
- Mantenedores que adaptam o AEK a equipes, repositórios ou ambientes regulados.
- Agentes de IA que precisam de acordos de trabalho explícitos e legíveis por máquina.
- Revisores e auditores que precisam reconstruir como um resultado foi produzido e aceito.

Espera-se que os leitores conheçam práticas básicas de entrega de software, controle de versão e revisão técnica. Artefatos especializados podem declarar pré-requisitos adicionais.

## Contexto

Modelos de IA podem produzir trabalho de engenharia útil, mas seu comportamento varia entre modelos, prompts, janelas de contexto, ferramentas e sessões. Sem metodologia compartilhada, equipes reconstroem instruções, perdem decisões, aplicam limites de qualidade inconsistentes e criam dependência de fornecedores individuais.

O AEK trata esse problema como uma questão de sistema. O framework separa princípios governantes estáveis de conhecimento contextual, workflows executáveis, prompts direcionados a modelos, estruturas reutilizáveis e quality gates. Essa separação permite que os componentes evoluam sem transformar um prompt na arquitetura acidental de todo o processo de engenharia.

## Definições

- **AEK** — O AI Engineering Kit e os artefatos versionados mantidos neste repositório.
- **Agente de IA** — Modelo de IA que opera com instruções, contexto, ferramentas e permissões para participar de uma tarefa de engenharia.
- **Responsabilidade humana** — Exigência de que pessoas mantenham responsabilidade por autorização, aceitação de risco e decisões consequentes.
- **Neutralidade entre modelos** — Capacidade de expressar contratos do AEK sem depender de comportamento proprietário exclusivo de um fornecedor.
- **Context pack** — Coleção delimitada e rastreável de informações fornecida a um agente para um propósito definido.
- **Quality gate** — Ponto de verificação que determina se o trabalho pode avançar, deve ser revisado ou exige escalonamento.
- **Núcleo** — Artefatos operacionais neutros em relação a modelos mantidos em `.aek-core/` que implementam a governança e os padrões do AEK.
- **Camada de adoção** — Artefatos específicos de repositório ou organização que aplicam o AEK sem redefinir os contratos do núcleo.

## Princípios

1. **Arquitetura precede implementação.** Mudanças materiais começam com objetivos, limites e dependências compreendidos.
2. **Pessoas permanecem responsáveis.** A IA pode recomendar ou executar trabalho autorizado, mas não assume risco nem autoridade de aprovação.
3. **Qualidade é projetada nos workflows.** Revisão, testes, evidências e critérios de aceitação não são atividades finais opcionais.
4. **Documentação é artefato de engenharia.** Decisões e contratos operacionais permanecem revisáveis após o encerramento de uma sessão.
5. **Contexto é explícito e delimitado.** Agentes recebem informação relevante e confiável, não acumulação descontrolada de contexto.
6. **Artefatos são componíveis.** Padrões, workflows, prompts, templates e gates possuem responsabilidades e interfaces claras.
7. **Neutralidade entre modelos é o padrão.** Adaptadores de fornecedor podem existir, mas o significado do núcleo permanece portável.
8. **Segurança e autoridade mínima são fundamentais.** Capacidades e acessos ficam limitados ao necessário para a tarefa.
9. **Simplicidade é atributo de qualidade.** O AEK adiciona estrutura somente quando melhora repetibilidade, segurança ou manutenção.
10. **Evolução é rastreável.** Decisões materiais, efeitos de compatibilidade e migrações são versionados e revisáveis.

## Arquitetura

O AEK é organizado como um núcleo governado, cercado por camadas de publicação, adoção, automação e exemplos.

```mermaid
flowchart TB
    G[Carta do projeto] --> C[Constituição]
    G --> D[Padrões e documentação pública]
    C --> D
    D --> CX[Contratos de contexto]
    D --> W[Workflows]
    D --> P[Prompts]
    D --> Q[Quality gates]
    T[Templates do núcleo] --> CX
    T --> W
    T --> P
    T --> Q
    CX --> W
    W --> P
    P --> Q
    D --> E[Exemplos]
    A[Automação] -->|aplica| Q
    R[Adoção no repositório] --> W
```

A Carta define intenção estratégica e limites do produto. A Constituição aprovada define autoridade comportamental universal dentro desses limites. Padrões públicos traduzem essa autoridade em contratos de engenharia. Contexto, workflows, prompts, templates e quality gates possuem responsabilidades distintas e referenciam contratos de autoridade superior em vez de duplicá-los.

### Limites pretendidos do repositório

| Local | Responsabilidade principal |
| --- | --- |
| `.aek-core/constitution/` | Princípios universais, autoridade, proibições e limites de escalonamento. |
| `.aek-core/context/` | Contratos de contexto, proveniência, atualidade e delimitação. |
| `.aek-core/workflows/` | Processos repetíveis, transições, transferências e controles. |
| `.aek-core/quality/` | Critérios de aceitação, verificações, gates e políticas de correção. |
| `.aek-core/prompts/` | Instruções reutilizáveis para modelos e contratos de saída. |
| `.aek-core/templates/` | Estruturas canônicas governadas pelos padrões do AEK. |
| `docs/` | Padrões, arquitetura, guias, decisões e referências publicadas. |
| `examples/` | Demonstrações revisáveis da adoção correta do framework. |
| `templates/` | Artefatos iniciais destinados a repositórios consumidores. |
| `scripts/` | Automação determinística de validação, geração de estruturas iniciais e manutenção. |
| `.github/` | Workflows de contribuição, revisão, GitHub Issues e lançamentos. |

## Diretrizes

### Direção do produto

- Uma capacidade proposta para o núcleo MUST apoiar engenharia de software assistida por IA repetível.
- Um artefato do núcleo MUST permanecer utilizável sem exigir fornecedor comercial específico.
- Orientação específica de fornecedor MAY existir como adaptador ou exemplo quando não redefinir a semântica do núcleo.
- O AEK MUST preferir contratos e evidências explícitos a memória de modelo ou comportamento implícito.
- Nova abstração MUST resolver problema recorrente demonstrado e identificar seu custo de manutenção.
- Funcionalidades próprias de ambiente geral de execução de agentes SHOULD integrar-se por limites documentados, em vez de expandir o AEK para uma plataforma desse tipo.

### Autoridade humana

- Pessoas MUST manter autoridade sobre operações destrutivas, exceções de segurança, aceitação de risco, lançamentos e aprovação de governança.
- Workflows MUST identificar pontos de escalonamento onde autorização ou julgamento não possam ser delegados com segurança.
- Artefatos gerados por IA MUST ser revisáveis por pessoa com contexto suficiente.
- O AEK MUST NOT descrever saída de IA como autoritativa apenas porque passou por revisão baseada em IA.

### Modularidade e compatibilidade

- Domínios do núcleo MUST manter limites claros de responsabilidade.
- Artefatos SHOULD referenciar fontes autoritativas em vez de duplicar regras.
- Contratos públicos MUST ser versionados; mudanças incompatíveis MUST incluir orientação de migração.
- Customização de adoção MUST NOT alterar silenciosamente o significado dos requisitos do núcleo.
- Extensões MAY adicionar controles mais rigorosos, mas MUST identificar divergências da linha de base.

### Evidência e qualidade

- Toda tarefa de implementação MUST definir critérios verificáveis antes de ser considerada concluída.
- Alegações de verificações aprovadas MUST identificar evidência ou comando utilizado quando viável.
- Exemplos MUST demonstrar comportamento suportado e ser mantidos durante a evolução.
- Verificações determinísticas SHOULD substituir avaliação subjetiva por IA quando forem confiáveis.

### Entrega orientada ao GitHub

- Artefatos do AEK MUST renderizar e permanecer revisáveis no GitHub.
- Mudanças SHOULD ser pequenas o suficiente para revisão focada em pull request.
- Decisões arquiteturais materiais MUST ser registradas em ADRs quando o padrão correspondente existir.
- Lançamentos MUST seguir Semantic Versioning após a declaração da linha de base pública inicial.

## Governança

### Papéis

| Papel | Responsabilidade |
| --- | --- |
| Mantenedor | Integridade do produto, priorização, aprovação, lançamento e ciclo de vida. |
| Autor | Correção, rastreabilidade, critérios de aceitação e autorrevisão da proposta. |
| Revisor | Avaliação independente de escopo, evidência, compatibilidade, risco e conformidade. |
| Consumidor | Adoção responsável, avaliação local de risco e feedback de uso real. |
| Agente de IA | Atuação dentro da autoridade concedida, exposição de premissas, preservação de evidência e escalonamento. |

Uma pessoa pode exercer vários papéis humanos, mas a autoaprovação SHOULD ser evitada quando houver mais de um mantenedor ativo.

### Hierarquia de decisão

```mermaid
flowchart TD
    H[Autoridade humana, jurídica, ética e do repositório] --> PC[Carta do projeto]
    PC --> CO[Constituição]
    CO --> ST[Padrões e políticas aprovados]
    ST --> AD[Decisões arquiteturais]
    AD --> WF[Workflows e quality gates]
    WF --> PR[Prompts, templates e exemplos]
    PR --> TI[Instruções específicas da tarefa]
```

Um nível inferior MUST NOT substituir um nível superior. Lei aplicável, políticas da plataforma e direção humana explicitamente autorizada permanecem fora e acima da hierarquia do repositório. Conflitos ou ambiguidades MUST ser escalados, não resolvidos pelo enfraquecimento de contratos superiores.

### Governança de mudanças

- Mudanças materiais MUST declarar motivação, alternativas, trade-offs, riscos, impacto de compatibilidade e critérios de aceitação.
- Mudanças MUST seguir o ciclo de vida definido pelo padrão aplicável.
- Aprovação de documentos fundamentais MUST permanecer decisão humana.
- Descontinuação SHOULD preceder remoção quando consumidores precisarem de migração.
- Mudança urgente de segurança MAY usar revisão acelerada, mas justificativa e revisão posterior MUST ser registradas.

## Medidas de sucesso

O AEK tem sucesso quando melhora resultados de engenharia sem impor custo desproporcional de processo.

| Resultado | Evidência inicial |
| --- | --- |
| Consistência | Tarefas equivalentes seguem workflows e contratos reconhecíveis entre modelos. |
| Revisabilidade | Revisores rastreiam objetivos, decisões, evidências e aceitação sem reconstruir uma sessão de IA. |
| Portabilidade | Workflows do núcleo funcionam com mais de um fornecedor sem reescrita semântica. |
| Qualidade | Gates definidos detectam defeitos relevantes antes da aceitação. |
| Adoção | Um repositório adota subconjunto documentado sem copiar todo o framework. |
| Manutenibilidade | Duplicações, artefatos obsoletos e incompatibilidades são identificados e geridos. |
| Eficiência | Controles possuem benefício declarado e evitam cerimônia desnecessária em trabalho de baixo risco. |

Metas quantitativas MUST ser introduzidas somente após existirem exemplos representativos e dados de adoção. Precisão inventada criaria alegações enganosas.

## Boas práticas

- Introduzir uma capacidade coerente por vez e validá-la com exemplo realista.
- Manter o núcleo pequeno e mover conteúdo de ambiente para orientação ou adaptadores.
- Avaliar propostas pelo valor imediato e pelo custo futuro de manutenção.
- Preferir limitações explícitas a alegações de aplicabilidade universal.
- Obter evidência de múltiplos modelos antes de declarar um workflow neutro em relação a modelos na prática.

## Exemplos

### Proposta incluída no escopo

Um workflow de revisão de pull request define contexto, etapas, severidade, evidência, escalonamento e aceitação. Ele utiliza conceitos neutros em relação a modelos e adaptadores opcionais. Isso pertence ao AEK porque padroniza processo recorrente de engenharia.

### Proposta fora do escopo

Um serviço hospedado agenda agentes autônomos, gerencia cobrança e fornece ambiente de execução proprietário. O AEK pode documentar a integração, mas construir o serviço está fora de sua missão.

### Extensão apropriada

Uma organização adiciona regras mais rígidas para infraestrutura de produção. A extensão referencia o workflow do AEK, identifica controles adicionais e não apresenta essas regras como requisitos universais.

## Dependências

- [Padrão de documentação do AEK](docs/standards/documentation-standard.md), versão 0.2.0, aprovado.
- [Template documental canônico](.aek-core/templates/document-template.md), versão 0.2.0, aprovado.
- [Constituição do AEK](.aek-core/constitution/constitution.md), versão 0.2.0, aprovada em português do Brasil, que implementa os limites desta Carta sem redefini-los.
- Semantic Versioning 2.0.0 para lançamentos e evolução dos artefatos.

## Riscos e trade-offs

- **Sobrecarga de governança:** contratos fortes podem atrasar trabalho de baixo risco; variantes leves devem ser proporcionais.
- **Expansão descontrolada:** ambições amplas podem transformar o AEK em catálogo sem foco; necessidade recorrente deve limitar capacidades.
- **Deriva de fornecedor:** funcionalidades específicas podem criar dependência de fornecedor; devem permanecer adaptadores quando não forem portáveis.
- **Falsa garantia:** prompts detalhados e revisão por IA podem parecer mais confiáveis do que são; verificações determinísticas e responsabilidade humana continuam necessárias.
- **Padrões obsoletos:** responsabilidade de manutenção, versionamento, descontinuação e revisão periódica precisam ser operacionalizados.
- **Abstração prematura:** projetar todos os artefatos antes de exemplos reais pode produzir contratos inutilizáveis.
- **Complexidade de adoção:** um framework abrangente pode intimidar equipes pequenas; serão necessários perfis modulares.
- **Vocabulário híbrido:** termos técnicos preservados em inglês melhoram interoperabilidade, mas exigem glossário consistente em `pt-BR`.

## Impacto futuro

Esta Carta restringe todas as futuras decisões de governança e produto do AEK. Constituição, Roadmap, padrões, templates, automação e exemplos devem permanecer compatíveis com sua missão e limites.

Mudanças materiais podem redefinir a identidade do projeto e, portanto, exigem análise de impacto, ampla revisão humana e orientação de migração. A governança futura deve definir limiares de aprovação quando o modelo de manutenção e contribuição estiver estabelecido.

## Critérios de aceitação

- [x] Missão e problema do projeto estão explícitos.
- [x] Público-alvo e partes interessadas estão identificados.
- [x] Limites incluídos e excluídos estão definidos.
- [x] Princípios estratégicos e neutralidade entre modelos estão documentados.
- [x] Arquitetura do núcleo e responsabilidades do repositório estão descritas.
- [x] Autoridade humana, hierarquia de decisão e governança de mudanças estão estabelecidas.
- [x] Medidas iniciais evitam alegações quantitativas sem evidência.
- [x] Exemplos esclarecem capacidades e extensões adequadas.
- [x] Riscos, trade-offs, dependências e impacto futuro estão documentados.
- [x] A Carta segue o Padrão de documentação do AEK `0.2.0`.
- [x] A aprovação da versão inglesa `0.1.0` não ocorreu e nenhum estado histórico incorreto foi criado.
- [x] A migração semântica para `pt-BR` foi revisada integralmente.
- [x] O mantenedor humano `algadejesus` revisou e aprovou a versão `0.2.0`.

## Referências

- [Padrão de documentação do AEK](docs/standards/documentation-standard.md)
- [Template documental canônico](.aek-core/templates/document-template.md)
- [Constituição do AEK](.aek-core/constitution/constitution.md)
- [Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html)
- [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119)
- [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174)

## Histórico de versões

| Versão | Data | Autor | Resumo da mudança |
| --- | --- | --- | --- |
| 0.2.3 | 2026-07-21 | Mantenedores do AEK | Correção editorial do estado constitucional e da terminologia de workflows. |
| 0.2.2 | 2026-07-20 | Mantenedores do AEK | Atualização editorial do estado da Constituição após sua ratificação. |
| 0.2.1 | 2026-07-20 | Mantenedores do AEK | Correção editorial da versão e do idioma da Constituição referenciada. |
| 0.2.0 | 2026-07-20 | Mantenedores do AEK | Migração canônica para português do Brasil e aprovação por `algadejesus`. |
| 0.1.0 | 2026-07-20 | AEK maintainers | Rascunho inicial em inglês; não aprovado. |
