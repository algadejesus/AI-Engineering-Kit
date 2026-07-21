---
title: "Arquitetura do núcleo do AEK"
description: "Define a arquitetura de informação, os limites de domínio, o mapa de artefatos pretendido e a sequência de implementação do núcleo do AEK."
version: "0.2.11"
status: "approved"
authors:
  - "Mantenedores do AEK"
reviewers:
  - "algadejesus"
owner: "Mantenedores do AEK"
created: "2026-07-20"
updated: "2026-07-21"
category: "architecture"
profile: "full"
language: "pt-BR"
tags:
  - "nucleo"
  - "arquitetura"
  - "repositorio"
  - "arquitetura-da-informacao"
---

# Arquitetura do núcleo do AEK

## Propósito

Este documento define a arquitetura de informação do núcleo do AI Engineering Kit. Ele estabelece onde cada tipo de artefato pertence, como a autoridade flui entre as camadas do repositório, quais artefatos formam a linha de base pretendida e em que ordem devem ser implementados.

O mapa impede que nomes de diretórios se tornem uma arquitetura acidental. Arquivos planejados neste documento não são considerados implementados, suportados ou aprovados até existirem e concluírem seu próprio ciclo de vida.

## Escopo

### Incluído no escopo

- Limites entre governança do projeto, padrões públicos, artefatos do núcleo independentes do ambiente de execução, templates de adoção, exemplos e automação.
- Responsabilidades de cada domínio em `.aek-core/`.
- Árvore pretendida do repositório para a linha de base inicial do framework.
- Classificação dos artefatos planejados e ordem de dependência.
- Regras para introduzir, localizar, nomear, mover e descontinuar artefatos.
- Distinção entre templates internos do núcleo e templates de adoção voltados a consumidores.

### Fora do escopo

- Especificação semântica de cada padrão, workflow, prompt, gate ou context pack planejado.
- Criação dos artefatos listados na árvore pretendida.
- Integrações específicas de fornecedores ou adaptadores de modelos.
- Estruturas de repositório específicas de organizações.
- Implementação de automação do GitHub.
- Compromissos de lançamento ou estimativas de calendário.

## Público-alvo

Esta arquitetura destina-se a mantenedores, contribuidores, revisores, adotantes, autores de ferramentas e agentes de IA que decidam onde um novo artefato pertence ou qual artefato deve ser implementado em seguida.

## Contexto

O conceito inicial do AEK identificou seis domínios do núcleo: constituição, contexto, workflows, qualidade, templates e prompts. Uma árvore detalhada proposta também colocava documentos de engenharia, arquitetura, UX, segurança, documentação e qualidade dentro do diretório constitucional.

Esses assuntos são importantes, mas não compartilham a estabilidade constitucional. A Constituição contém restrições comportamentais universais. Disciplinas de engenharia e expectativas de qualidade evoluem com maior frequência e, portanto, pertencem a padrões implementados por workflows, gates, templates e prompts.

Esta arquitetura preserva a intenção funcional original enquanto separa autoridade de execução e especificação pública de artefatos reutilizáveis do núcleo.

## Definições

- **Governança do projeto** — Artefatos da raiz que definem identidade, direção, licenciamento e interação de contribuidores do AEK.
- **Padrão público** — Contrato normativo de engenharia, legível por pessoas e publicado em `docs/standards/`.
- **Artefato do núcleo** — Artefato neutro em relação a modelos, mantido em `.aek-core/`, que implementa ou operacionaliza governança e padrões do AEK.
- **Artefato de adoção** — Artefato inicial voltado a consumidores, mantido no diretório superior `templates/` e destinado à cópia para outro repositório.
- **Exemplo de referência** — Demonstração mantida em `examples/` que comprova como vários contratos do AEK funcionam em conjunto.
- **Automação** — Lógica determinística de validação, geração de estruturas iniciais ou manutenção em `scripts/` e `.github/`.
- **Adaptador de fornecedor** — Mapeamento enxuto da semântica do AEK para um modelo de IA, ferramenta ou formato de instrução específico.
- **Catálogo de artefatos** — Inventário planejado neste documento, incluindo responsabilidade e estado de maturidade.

## Princípios

1. **Uma responsabilidade por camada.** Governança define autoridade, padrões definem contratos e artefatos do núcleo implementam comportamento repetível.
2. **Uma fonte canônica.** Um artefato é autoritativo em um local e referenciado nos demais.
3. **Estabilidade constitucional.** Disciplinas técnicas não se tornam constitucionais apenas por serem importantes.
4. **Núcleo neutro em relação a modelos.** Adaptadores de fornecedores permanecem fora da fonte semântica autoritativa.
5. **Prompts vinculados a workflows.** Prompts implementam etapas e contratos de saída, em vez de atuarem como políticas independentes.
6. **Evidência antes da expansão do catálogo.** Artefatos planejados são introduzidos quando uma necessidade de workflow ou adoção os justificar.
7. **Templates internos e de consumo são distintos.** Estruturas de autoria e pacotes de adoção possuem públicos e ciclos de vida diferentes.
8. **Completude não é vazio.** Arquivos vazios não contam como capacidades do framework.
9. **Revisabilidade orientada ao GitHub.** Todo artefato permanece compreensível e revisável sem ferramentas proprietárias.

## Arquitetura

### Camadas do repositório

```mermaid
flowchart TB
    PG[Governança do projeto<br/>arquivos da raiz]
    PS[Especificações públicas<br/>docs/]
    CA[Artefatos do núcleo<br/>.aek-core/]
    EX[Evidências de referência<br/>examples/]
    AT[Artefatos de adoção<br/>templates/]
    AU[Automação<br/>scripts/ e .github/]

    PG -->|autoriza e direciona| PS
    PG -->|autoriza e direciona| CA
    PS -->|define contratos para| CA
    CA -->|compõe| EX
    PS -->|governa| AT
    CA -->|fornece padrões para| AT
    EX -->|valida| PS
    EX -->|valida| CA
    AU -->|verifica| PG
    AU -->|verifica| PS
    AU -->|verifica| CA
    AU -->|verifica| EX
    AU -->|verifica| AT
```

A raiz estabelece a autoridade do produto. `docs/` publica contratos normativos e explicativos. `.aek-core/` contém artefatos operacionais neutros em relação a modelos. `examples/` fornece evidência de que os contratos funcionam em conjunto. O diretório superior `templates/` empacota subconjuntos aprovados para adoção. A automação valida requisitos determinísticos, mas não cria políticas.

### Fluxo de autoridade no núcleo

```mermaid
flowchart TD
    CH[Carta do projeto] --> CO[Constituição]
    CO --> ST[Padrões aprovados]
    ST --> CX[Contratos de contexto]
    ST --> WF[Workflows]
    ST --> QG[Quality gates]
    CX --> WF
    WF --> PR[Prompts]
    WF --> QG
    TP[Templates do núcleo] --> CX
    TP --> WF
    TP --> QG
    TP --> PR
    PR --> QG
```

Templates fornecem forma, não autoridade. Prompts são invocados por workflows, contexto fundamenta a execução e quality gates decidem se resultados podem avançar. Nenhuma dessas camadas pode substituir a Constituição ou um padrão aprovado aplicável.

## Limites do repositório

### Raiz do projeto

| Artefato | Responsabilidade |
| --- | --- |
| `README.md` | Entrada pública, declaração de maturidade, navegação e caminho de adoção. |
| `PROJECT_CHARTER.md` | Missão, escopo do produto, governança e contrato de sucesso. |
| `ROADMAP.md` | Sequenciamento de capacidades, dependências e critérios de saída das fases. |
| `LICENSE` | Licença MIT aprovada, com permissões, condições e limitação de responsabilidade. |
| `AGENTS.md` | Acordo operacional canônico e neutro em relação a modelos. |
| `CLAUDE.md` | Adaptador aprovado do Claude Code que importa `AGENTS.md`. |
| `CONTRIBUTING.md` | Porta de entrada operacional aprovada para contribuições públicas. |
| `SECURITY.md` | Política de segurança em rascunho, bloqueada até ativação e teste do canal privado no GitHub. |

Arquivos de instrução na raiz são interfaces para ferramentas e modelos. Eles não são o local de políticas canônicas de engenharia.

### Documentação pública

`docs/` mantém especificações e explicações destinadas à publicação. Disciplinas transversais pertencem a esse local porque definem expectativas usadas por vários domínios do núcleo.

| Área | Responsabilidade |
| --- | --- |
| `docs/standards/` | Contratos normativos de engenharia e artefatos. |
| `docs/architecture/` | Visões de sistema, limites, interfaces e descrições arquiteturais. |
| `docs/decisions/` | ADRs aprovados após a criação do padrão de decisões. |
| `docs/guides/` | Orientação informativa de adoção e contribuição. |
| `docs/reference/` | Terminologia, índices, esquemas e referências estáveis de compatibilidade. |

### Domínios do núcleo

| Domínio | Mantém | Não deve manter |
| --- | --- | --- |
| `constitution/` | Autoridade universal de agentes, obrigações, proibições e regras de emenda. | Padrões técnicos, procedimentos de tarefa ou instruções de fornecedores. |
| `context/` | Montagem de context packs, proveniência, confiança, atualidade, sensibilidade e delimitação. | Comportamento universal ou orquestração de workflows. |
| `workflows/` | Processos ordenados, transições de estado, transferências, aprovações e fluxo de evidências. | Prosa canônica de políticas ou redação de prompts específica de fornecedores. |
| `quality/` | Gates de revisão executáveis, checklists, severidade, correção e Definition of Done. | Produção do trabalho que avalia. |
| `templates/` | Estruturas-fonte canônicas para autoria de artefatos do núcleo do AEK. | Conteúdo específico de projetos ou pacotes de adoção para consumidores. |
| `prompts/` | Instruções versionadas e vinculadas a workflows, com contratos explícitos de entrada e saída. | Regras de autoridade superior, contexto bruto ou lógica de orquestração. |

### Templates de adoção para consumidores

O diretório superior `templates/` é reservado para pacotes copiados por repositórios adotantes. Ele MAY reunir artefatos selecionados de vários domínios do núcleo, mas MUST referenciar os contratos de origem e declarar sua versão de compatibilidade.

| Local | Consumidor | Propósito |
| --- | --- | --- |
| `.aek-core/templates/` | Autores do AEK | Criar e manter artefatos canônicos do AEK. |
| `templates/` | Adotantes do AEK | Iniciar convenções do AEK em outro repositório. |

Um template interno MUST NOT ser copiado para o diretório superior `templates/` sem caso de adoção, avaliação de compatibilidade e remoção de premissas específicas dos mantenedores do AEK.

## Árvore pretendida do repositório

O catálogo abaixo representa a arquitetura inicial pretendida. As anotações de estado são descritivas e não fazem parte dos nomes dos arquivos.

```text
AI-Engineering-Kit/
├── README.md                              # entrada pública aprovada
├── PROJECT_CHARTER.md                     # aprovado
├── ROADMAP.md                             # rascunho
├── LICENSE                                # licença MIT aprovada
├── AGENTS.md                              # instruções canônicas aprovadas
├── CLAUDE.md                              # adaptador aprovado
├── CONTRIBUTING.md                        # guia aprovado
├── SECURITY.md                            # política em rascunho
├── .aek-core/
│   ├── README.md                          # este mapa arquitetural
│   ├── constitution/
│   │   ├── README.md                      # aprovado
│   │   └── constitution.md                # aprovado
│   ├── context/
│   │   ├── README.md
│   │   ├── context-pack.md
│   │   ├── project-context.md
│   │   ├── repository-context.md
│   │   ├── standards-context.md
│   │   └── glossary.md
│   ├── workflows/
│   │   ├── README.md
│   │   ├── planning.md
│   │   ├── architecture.md
│   │   ├── implementation.md
│   │   ├── review.md
│   │   └── release.md
│   ├── quality/
│   │   ├── README.md
│   │   ├── definition-of-done.md
│   │   ├── document-review.md
│   │   ├── architecture-review.md
│   │   ├── code-review.md
│   │   └── release-readiness.md
│   ├── templates/
│   │   ├── README.md                      # aprovado
│   │   ├── document-template.md           # aprovado
│   │   ├── adr-template.md
│   │   ├── architecture-template.md
│   │   ├── api-template.md
│   │   ├── roadmap-template.md
│   │   ├── workflow-template.md
│   │   ├── context-pack-template.md
│   │   ├── quality-gate-template.md
│   │   └── prompt-template.md
│   └── prompts/
│       ├── README.md
│       ├── planning.md
│       ├── architecture.md
│       ├── implementation.md
│       ├── review.md
│       ├── security-review.md
│       └── ux-review.md
├── docs/
│   ├── standards/
│   │   ├── documentation-standard.md      # aprovado
│   │   ├── engineering-standard.md
│   │   ├── architecture-standard.md
│   │   ├── security-standard.md
│   │   ├── ux-standard.md
│   │   └── quality-standard.md
│   ├── architecture/
│   │   └── contribution-governance.md     # aprovado
│   ├── decisions/
│   ├── guides/
│   └── reference/
├── examples/
│   └── reference-change-workflow/
├── templates/
│   └── minimal-adoption/
├── scripts/
└── .github/
```

Este é um catálogo pretendido, não uma instrução para gerar todos os arquivos imediatamente. Arquivos podem ser renomeados ou removidos por mudanças arquiteturais revisadas quando evidências de implementação demonstrarem limites melhores.

## Classificação dos artefatos

### Por que disciplinas de engenharia são padrões

Os assuntos propostos de engenharia, arquitetura, UX, segurança, documentação e qualidade permanecem parte do AEK, mas pertencem a `docs/standards/`, não a `constitution/`.

| Assunto | Classificação | Justificativa |
| --- | --- | --- |
| Engenharia | Padrão | Define práticas de entrega que evoluem entre workflows. |
| Arquitetura | Padrão | Define qualidade de projeto e decisão sem se tornar lei universal de agentes. |
| UX | Padrão | Define qualidade centrada no usuário quando produtos possuem experiências de uso. |
| Segurança | Padrão | Define controles de engenharia abaixo das cláusulas constitucionais universais de proteção. |
| Documentação | Padrão | Define estrutura e ciclo de vida de artefatos; já implementado. |
| Qualidade | Padrão | Define princípios de garantia implementados por gates específicos de domínio. |

A Constituição pode referenciar princípios universais por trás desses padrões, mas MUST NOT absorver seus procedimentos detalhados.

### Artefatos de contexto

| Artefato planejado | Responsabilidade |
| --- | --- |
| `context-pack.md` | Contrato do domínio para montar e consumir contexto. |
| `project-context.md` | Missão, domínio, partes interessadas e restrições do projeto fornecidas aos workflows. |
| `repository-context.md` | Estrutura, tecnologia, comandos, responsabilidade de manutenção e estado atual do repositório. |
| `standards-context.md` | Índice delimitado dos padrões aplicáveis a uma tarefa. |
| `glossary.md` | Vocabulário compartilhado com proveniência e responsabilidade de manutenção. |

Essas são estruturas de contexto neutras em relação a modelos, não cópias estáticas dos fatos deste repositório. Valores reais de projetos pertencem a exemplos ou instâncias de adoção.

### Artefatos de workflow

| Artefato planejado | Responsabilidade |
| --- | --- |
| `planning.md` | Descoberta de objetivo, dependências, escopo, riscos, plano e autorização. |
| `architecture.md` | Análise arquitetural, alternativas, registro de decisão e aprovação. |
| `implementation.md` | Execução controlada da mudança e verificação proporcional. |
| `review.md` | Avaliação independente, achados, correção e aceitação. |
| `release.md` | Prontidão, versionamento, migração, aprovação e controles de publicação. |

Cada workflow deve definir estado, entradas, saídas, cláusulas constitucionais aplicáveis, quality gates, comportamento de falha e evidências. O nome de um workflow não implica implementação antes de esses contratos existirem.

### Artefatos de qualidade

| Artefato planejado | Responsabilidade |
| --- | --- |
| `definition-of-done.md` | Contrato de conclusão do framework e pontos de extensão por perfil. |
| `document-review.md` | Conformidade com o padrão documental e revisão semântica. |
| `architecture-review.md` | Gate de limites, dependências, trade-offs e qualidade de decisão. |
| `code-review.md` | Gate de correção, manutenção, segurança, testes e evidências. |
| `release-readiness.md` | Gate de compatibilidade, documentação, segurança, migração e aprovação. |

O domínio de qualidade implementa padrões aprovados. Ele deve distinguir verificações determinísticas, avaliação assistida por IA e julgamento humano.

### Artefatos de template

Templates especializados são justificados somente quando um contrato de artefato aprovado ou um exemplo recorrente exigir estrutura estável. Os nomes iniciais indicam necessidades previstas; não autorizam criação prematura.

`api-template.md` deve ser criado somente depois que o AEK definir se ele abrange projeto de API, documentação de API ou ambos. Essa ambiguidade deve ser resolvida antes da implementação.

### Artefatos de prompt

Os prompts iniciais são organizados por capacidade de workflow, não por cargo:

- `planning.md`
- `architecture.md`
- `implementation.md`
- `review.md`
- `security-review.md`
- `ux-review.md`

Prompts genéricos `frontend.md` e `backend.md` ficam adiados. Assuntos de frontend e backend devem primeiro ser expressos como contexto, padrões, parâmetros de workflow ou adaptadores especializados. Prompts separados por função podem ser introduzidos somente quando evidências demonstrarem contratos reutilizáveis distintos que não possam ser representados adequadamente por composição.

## Diretrizes

### Localização de artefatos

- Um novo artefato MUST ter uma responsabilidade principal e um local canônico.
- Regras comportamentais universais MUST permanecer na Constituição.
- Regras normativas transversais de engenharia MUST permanecer em `docs/standards/`.
- Sequências repetíveis de execução MUST permanecer em `.aek-core/workflows/`.
- Instruções voltadas a modelos MUST permanecer em `.aek-core/prompts/` e MUST vincular-se a etapa de workflow ou atividade de qualidade.
- Estruturas de contexto independentes do ambiente de execução MUST permanecer em `.aek-core/context/`.
- Gates de avaliação e lançamento MUST permanecer em `.aek-core/quality/`.
- Estrutura-fonte reutilizável para autores do AEK MUST permanecer em `.aek-core/templates/`.
- Pacote inicial voltado a consumidores MUST permanecer no diretório superior `templates/`.
- Demonstração MUST permanecer em `examples/` e MUST identificar os contratos que valida.
- Ferramenta determinística MUST permanecer em `scripts/` ou `.github/` e MUST referenciar o requisito que aplica.

### Nomenclatura

- Nomes de arquivos do núcleo MUST usar lowercase kebab-case.
- Templates especializados MUST usar o sufixo `-template.md`.
- Padrões MUST usar o sufixo `-standard.md`.
- Nomes de prompts SHOULD descrever capacidade de workflow ou atividade de avaliação.
- Adaptadores de fornecedores MUST identificar o fornecedor no nome do arquivo ou diretório que os contém.
- Nomes genéricos como `checklist.md`, `standards.md` ou `agent.md` SHOULD ser evitados quando existir responsabilidade mais específica.

### Autoridade e duplicação

- Camadas inferiores MUST referenciar regras de autoridade superior em vez de copiá-las.
- READMEs de diretórios MUST explicar navegação e limites; eles MUST NOT se tornar padrões paralelos.
- Um prompt MUST NOT repetir toda a Constituição ou um padrão de engenharia.
- Um template de adoção MUST declarar a versão do AEK ou dos contratos que atende.
- Quando dois artefatos parecerem manter a mesma regra, os mantenedores MUST selecionar uma fonte autoritativa e substituir a duplicação por referência ou removê-la.

### Artefatos planejados

- Listar um artefato na árvore pretendida não aprova seu conteúdo nem garante sua criação.
- Um artefato planejado MUST ter suas dependências disponíveis antes do início da implementação.
- Um artefato SHOULD ser implementado em tarefa focada, com critérios de aceitação próprios.
- Arquivos vazios MUST NOT ser criados apenas para fazer a árvore parecer completa.
- Um artefato planejado MAY ser renomeado, combinado, dividido ou removido quando um ADR ou mudança arquitetural revisada explicar a decisão.

## Ondas de implementação

As ondas refinam as fases do Roadmap em incrementos da arquitetura do repositório. Elas não substituem os critérios de saída do Roadmap.

### Onda A — Concluir a linha de base de governança

1. Revisar e aprovar a Carta do Projeto. **Concluído.**
2. Revisar e ratificar a Constituição após a Carta. **Concluído.**
3. Revisar e aprovar esta arquitetura do núcleo.
4. Alinhar os READMEs de domínio com o padrão documental e esta arquitetura aprovados.
5. Selecionar a licença por decisão humana explícita. **Concluído.**
6. Criar o README público com base no posicionamento aprovado do produto. **Concluído.**
7. Decidir a arquitetura de instruções do repositório antes de preencher `CLAUDE.md`. **Concluído.**

### Onda B — Definir contratos do núcleo

1. Estabelecer padrões e templates de ADR e RFC.
2. Definir o contrato de context pack.
3. Definir o contrato de workflow.
4. Definir os contratos de quality gate e Definition of Done.
5. Definir o contrato de prompt e o limite dos adaptadores de fornecedores.

### Onda C — Construir um recorte vertical

1. Selecionar cenário delimitado de mudança de referência.
2. Implementar somente os artefatos de contexto, planejamento, implementação, revisão, qualidade e prompt exigidos pelo cenário.
3. Exercitar caminhos de falha e escalonamento.
4. Validar com mais de um sistema de IA quando houver acesso.
5. Revisar contratos do núcleo a partir das evidências.

### Onda D — Generalizar e automatizar

1. Adicionar workflows restantes somente a partir de recorrência demonstrada.
2. Adicionar templates especializados validados por artefatos reais.
3. Criar artefatos mínimos de adoção para consumidores.
4. Automatizar localmente a validação determinística.
5. Adicionar verificações no GitHub depois que a validação local estiver estável.

## Boas práticas

- Iniciar a navegação por este arquivo e seguir links para artefatos canônicos.
- Manter inventários planejados e implementados visivelmente distintos.
- Validar o limite de um diretório antes de adicionar uma segunda responsabilidade.
- Preferir adaptador pequeno a uma derivação do núcleo específica de fornecedor.
- Revisar a árvore pretendida após o recorte vertical de referência; evidências podem justificar simplificação.
- Preservar redirecionamentos ou notas de migração ao mover artefatos públicos aprovados.

## Exemplos

### Localização de requisito de segurança

“Um agente não pode expor segredos” é universal e pertence à Constituição. “Dependências devem ser verificadas antes do lançamento” é um controle de engenharia e pertence ao padrão de segurança. A verificação executável pertence a um quality gate ou workflow de lançamento.

### Localização de prompt

Um prompt de revisão solicita achados em um esquema definido de severidade. O workflow de revisão determina quando o prompt é executado e o que acontece após uma falha. O domínio de qualidade mantém os limites de aceitação. O prompt não contém política nem orquestração.

### Localização de template

`adr-template.md` em `.aek-core/templates/` ajuda mantenedores do AEK a criar decisões canônicas. Um pacote `minimal-adoption` no diretório superior `templates/` pode incluir um template de ADR preparado para consumidores, adaptado a outro repositório e anotado com informações de compatibilidade.

### Localização de contexto

`repository-context.md` define os campos usados para descrever um repositório. A linguagem, os comandos de construção e a responsabilidade de manutenção de um repositório real pertencem a um exemplo ou instância de adoção, não à definição do núcleo.

## Dependências

- [Carta do projeto AI Engineering Kit](../PROJECT_CHARTER.md), versão 0.2.2, aprovada.
- [Constituição do AEK](constitution/constitution.md), versão 0.2.0, aprovada.
- [Roadmap do AI Engineering Kit](../ROADMAP.md), versão 0.2.11, aprovado.
- [Padrão de documentação do AEK](../docs/standards/documentation-standard.md), versão 0.2.0, aprovado.
- [Guia do domínio de templates](templates/README.md), versão 0.2.0, aprovado.

As dependências desta arquitetura estão aprovadas e reconciliadas. A arquitetura foi revisada e aprovada pelo mantenedor humano `algadejesus`.

## Riscos e trade-offs

- **Catálogo planejado extenso:** a árvore pode ser confundida com checklist de criação; anotações de estado, ondas e a proibição de completude vazia mitigam esse risco.
- **Separação entre padrões e núcleo:** contribuidores podem procurar regras de segurança ou arquitetura em `.aek-core/`; READMEs e links devem tornar os padrões públicos encontráveis.
- **Prompts orientados a workflows:** usuários que esperam prompts por cargo podem perceber menos funções prontas; composição por capacidade reduz duplicação e melhora testabilidade.
- **Dois locais de templates:** nomes semelhantes podem confundir autores; a distinção entre uso interno e adoção deve permanecer explícita nos dois READMEs.
- **Arquitetura antes dos exemplos:** alguns limites permanecem hipóteses até o recorte vertical; a arquitetura permite mudanças revisadas e adia detalhes especulativos.
- **Ambiguidade das instruções na raiz:** ferramentas de IA reconhecem arquivos diferentes; uma decisão dedicada deve definir fonte neutra e adaptadores enxutos.
- **Custo de migração:** READMEs de domínio existentes antecedem este mapa e exigem alinhamento focado, não reescrita indiscriminada.

## Impacto futuro

Esta arquitetura determina onde futuros artefatos do AEK serão criados e como ferramentas os descobrirão. Scripts de validação, índices, orientação de contribuição e pacotes de adoção poderão consumir este catálogo ou uma representação futura legível por máquina.

Mudanças materiais na autoridade das camadas, responsabilidade dos domínios ou locais canônicos podem afetar links, adaptadores, exemplos e adotantes. Tais mudanças devem ser registradas em ADR depois que o sistema de decisões existir e devem incluir orientação de migração para artefatos aprovados.

## Critérios de aceitação

- [x] Camadas do repositório e fluxo de autoridade estão explícitos.
- [x] Cada domínio em `.aek-core/` possui uma responsabilidade principal e exclusões.
- [x] Constituição e padrões de engenharia estão separados.
- [x] Padrões públicos e artefatos operacionais do núcleo possuem locais distintos.
- [x] Templates internos do núcleo e templates de adoção estão diferenciados.
- [x] Artefatos planejados de contexto, workflow, qualidade, template e prompt estão classificados.
- [x] A árvore pretendida preserva a intenção funcional sem tratar arquivos planejados como implementados.
- [x] Prompts genéricos de frontend e backend estão adiados até haver evidência.
- [x] Ondas de implementação seguem as dependências da Carta, Constituição, Roadmap e recorte vertical.
- [x] Riscos, trade-offs, dependências e impacto futuro estão documentados.
- [x] Links internos resolvem a partir deste documento.
- [x] Dependências governantes aprovadas foram reconciliadas.
- [x] O Roadmap 0.2.0 foi aprovado e reconciliado com esta arquitetura.
- [x] A migração semântica para `pt-BR` foi revisada integralmente.
- [x] O mantenedor humano `algadejesus` revisou e aprovou a versão 0.2.0.

## Referências

- [Carta do projeto AI Engineering Kit](../PROJECT_CHARTER.md)
- [Constituição do AEK](constitution/constitution.md)
- [Roadmap do AI Engineering Kit](../ROADMAP.md)
- [Padrão de documentação do AEK](../docs/standards/documentation-standard.md)
- [Guia do domínio de templates](templates/README.md)

## Histórico de versões

| Versão | Data | Autor | Resumo da mudança |
| --- | --- | --- | --- |
| 0.2.11 | 2026-07-21 | Mantenedores do AEK | Sincronização com a auditoria de publicação e a linha de base Git. |
| 0.2.10 | 2026-07-21 | Mantenedores do AEK | Inclusão da política de segurança em rascunho no catálogo. |
| 0.2.9 | 2026-07-21 | Mantenedores do AEK | Sincronização com a decisão inicial de segurança registrada no Roadmap. |
| 0.2.8 | 2026-07-21 | Mantenedores do AEK | Registro da aprovação do guia de contribuição. |
| 0.2.7 | 2026-07-21 | Mantenedores do AEK | Inclusão do guia de contribuição em rascunho no catálogo. |
| 0.2.6 | 2026-07-21 | Mantenedores do AEK | Registro da aprovação da arquitetura de governança da contribuição. |
| 0.2.5 | 2026-07-21 | Mantenedores do AEK | Inclusão da arquitetura de governança da contribuição em rascunho no catálogo. |
| 0.2.4 | 2026-07-21 | Mantenedores do AEK | Registro da validação e aprovação do adaptador `CLAUDE.md`. |
| 0.2.3 | 2026-07-21 | Mantenedores do AEK | Registro da fonte canônica `AGENTS.md` e do adaptador `CLAUDE.md`. |
| 0.2.2 | 2026-07-21 | Mantenedores do AEK | Reconciliação com o Roadmap e o README público aprovados. |
| 0.2.1 | 2026-07-21 | Mantenedores do AEK | Atualização editorial após a seleção da licença MIT. |
| 0.2.0 | 2026-07-20 | Mantenedores do AEK | Migração para português do Brasil, reconciliação de dependências e aprovação por `algadejesus`. |
| 0.1.0 | 2026-07-20 | AEK maintainers | Arquitetura inicial de informação do núcleo em inglês; não aprovada. |
