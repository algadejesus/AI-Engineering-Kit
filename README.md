---
title: "AI Engineering Kit"
description: "Apresenta o AI Engineering Kit, sua proposta, arquitetura, maturidade e caminhos de navegação e contribuição."
version: "0.1.8"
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
  - "aek"
  - "engenharia-de-software"
  - "inteligencia-artificial"
  - "github"
---

# AI Engineering Kit

O AI Engineering Kit (AEK) é um framework aberto e neutro em relação a modelos para tornar a engenharia de software assistida por IA mais consistente, revisável, repetível e segura.

O AEK trata modelos de IA como colaboradores de engenharia sujeitos a contratos explícitos de autoridade, contexto, workflow e qualidade. Seu objetivo não é substituir responsabilidade humana nem fornecer uma plataforma de execução de agentes.

> **Estado do projeto:** linha de base de governança em desenvolvimento. Carta, Constituição, arquitetura central, padrão documental e guias dos domínios estão aprovados. Contratos operacionais, workflows completos, automação e pacotes de adoção ainda não estão disponíveis.

## Propósito

Equipes que usam IA no desenvolvimento de software frequentemente reconstroem instruções, perdem decisões entre sessões e aplicam critérios de qualidade inconsistentes. O AEK organiza essas preocupações em artefatos versionados e componíveis, adequados à revisão no GitHub e interpretáveis por pessoas e diferentes sistemas de IA.

O projeto busca oferecer uma metodologia compartilhada para planejamento, arquitetura, implementação, revisão e evolução de software assistidos por IA, sempre com autoridade humana explícita e evidências verificáveis.

## Escopo

### O que o AEK pretende oferecer

- Constituição para autoridade, segurança, veracidade e limites de autonomia.
- Padrões versionados de engenharia, arquitetura, documentação, segurança, UX e qualidade.
- Contratos reutilizáveis de contexto, workflows, quality gates e prompts.
- Templates, checklists, exemplos e perfis de adoção para GitHub.
- Rastreabilidade entre objetivos, decisões, mudanças, verificações e aprovações.
- Adaptadores de fornecedores que preservem uma semântica central neutra em relação a modelos.

### O que o AEK não é

- Modelo fundacional ou serviço hospedado de IA.
- Plataforma geral de orquestração ou execução autônoma de agentes.
- Substituto para revisão, autorização ou aceitação humana de risco.
- Garantia automática de correção, segurança ou conformidade jurídica.
- Biblioteca de prompts desconectados de workflows e controles de qualidade.
- Dependência obrigatória de fornecedor, IDE, linguagem ou framework de aplicação.

## Princípios

- Arquitetura precede implementação.
- Pessoas permanecem responsáveis por decisões consequentes.
- Documentação é artefato de engenharia de primeira classe.
- Contexto deve ser explícito, delimitado e rastreável.
- Qualidade deve fazer parte do workflow, não ser uma etapa opcional ao final.
- Evidências precedem alegações de conclusão ou portabilidade.
- Simplicidade e responsabilidade única protegem a manutenção futura.
- Regras canônicas são definidas uma vez e referenciadas pelas camadas dependentes.

## Arquitetura

```mermaid
flowchart TD
    CH[Carta do projeto] --> CO[Constituição]
    CO --> ST[Padrões aprovados]
    ST --> CX[Contexto]
    ST --> WF[Workflows]
    ST --> QG[Qualidade]
    CX --> WF
    WF --> PR[Prompts]
    WF --> QG
    PR --> QG
    TP[Templates] --> CX
    TP --> WF
    TP --> PR
    TP --> QG
    EX[Exemplos] -->|validam| ST
    EX -->|validam| WF
    AU[Automação] -->|verifica| QG
```

| Camada | Responsabilidade |
| --- | --- |
| Carta do Projeto | Missão, limites do produto, governança e sucesso. |
| Constituição | Autoridade universal, obrigações, proibições e escalonamento. |
| Padrões | Contratos públicos de engenharia e artefatos. |
| Contexto | Informações delimitadas, proveniência, atualidade e confiança. |
| Workflows | Estados, etapas, decisões, transferências e evidências. |
| Qualidade | Gates, checklists, severidade, correção e Definition of Done. |
| Prompts | Instruções reutilizáveis vinculadas a workflows ou avaliações. |
| Templates | Estruturas canônicas de autoria e futuros pacotes de adoção. |

Consulte a [arquitetura do núcleo](.aek-core/README.md) para limites, catálogo pretendido e sequência de implementação.

## Estado atual

| Capacidade | Estado |
| --- | --- |
| Carta do Projeto | Aprovada |
| Constituição | Aprovada |
| Padrão documental e template canônico | Aprovados |
| Arquitetura e guias dos seis domínios | Aprovados |
| Licença MIT | Definida |
| README público | Aprovado |
| Instruções para agentes e contribuição | Instruções, arquitetura e guia aprovados; `SECURITY.md` em rascunho e canal ainda não ativado; conduta pendente |
| Contratos de contexto, workflow, qualidade e prompt | Planejados para a Fase 1 |
| Workflow vertical de referência | Planejado para a Fase 2 |
| Validação automatizada e integração com GitHub | Planejadas para a Fase 3 |
| Lançamento público estável | Planejado para a Fase 4 |

Estados possuem significados distintos: um artefato planejado não está implementado; um rascunho não está aprovado; uma capacidade aprovada não está validada até ser exercitada em uso representativo.

## Como explorar o projeto

1. Leia a [Carta do Projeto](PROJECT_CHARTER.md) para conhecer missão e limites.
2. Consulte a [Constituição](.aek-core/constitution/constitution.md) para entender autoridade e comportamento universal.
3. Examine a [arquitetura do núcleo](.aek-core/README.md) para conhecer os domínios e locais canônicos.
4. Acompanhe o [Roadmap](ROADMAP.md) para verificar a fase ativa e os próximos marcos.
5. Consulte a [arquitetura de governança da contribuição](docs/architecture/contribution-governance.md) para conhecer o fluxo planejado e suas limitações atuais.
6. Use o [padrão documental](docs/standards/documentation-standard.md) e o [template canônico](.aek-core/templates/document-template.md) ao propor documentação.

O AEK ainda não oferece um pacote de instalação ou perfil de adoção suportado. Até que os contratos da Fase 1 e o recorte de referência da Fase 2 sejam validados, os artefatos devem ser tratados como fundação de governança em evolução.

## Estrutura do repositório

```text
AI-Engineering-Kit/
├── README.md              # entrada pública
├── PROJECT_CHARTER.md     # missão e governança do produto
├── ROADMAP.md             # fases, dependências e maturidade
├── LICENSE                # licença MIT
├── AGENTS.md              # instruções canônicas para agentes
├── CLAUDE.md              # adaptador aprovado do Claude Code
├── CONTRIBUTING.md        # guia de contribuição aprovado
├── SECURITY.md            # política de segurança em rascunho
├── .aek-core/             # constituição e domínios operacionais
├── docs/                  # padrões e documentação pública
├── examples/              # futuros exemplos validados
├── templates/             # futuros pacotes de adoção
├── scripts/               # futura validação determinística
└── .github/               # futura integração com GitHub
```

Arquivos ou diretórios planejados não representam capacidades disponíveis apenas por constarem na arquitetura.

## Diretrizes

- Use documentos aprovados como fontes de autoridade e não duplique suas regras.
- Não apresente artefatos planejados ou rascunhos como capacidades suportadas.
- Mantenha mudanças focadas, revisáveis e acompanhadas de critérios de aceitação.
- Preserve trabalho preexistente, decisões e evidências de verificação.
- Registre incertezas, limitações e verificações que não puderam ser executadas.
- Não inclua segredos, credenciais ou contexto proprietário em artefatos públicos.
- Use a arquitetura de contribuição como limite para as futuras políticas, sem tratá-la como processo público já implementado.

## Contribuição

O processo para contribuições públicas comuns está definido no [guia de contribuição](CONTRIBUTING.md), conforme a [arquitetura de governança](docs/architecture/contribution-governance.md). Relatos sensíveis permanecem fora dos canais públicos até que as políticas de segurança e conduta publiquem canais e responsáveis próprios.

Nenhum agente de IA pode registrar aprovação humana, aceitar risco ou expandir materialmente o escopo sem autorização legítima.

## Licença

Este projeto é disponibilizado sob a [Licença MIT](LICENSE), com direitos autorais atribuídos a Alexandre de Jesus.

## Riscos e trade-offs

- **Maturidade inicial:** a governança está mais desenvolvida do que as capacidades operacionais; isso reduz contradições futuras, mas ainda limita adoção prática.
- **Vocabulário técnico híbrido:** alguns termos permanecem em inglês para interoperabilidade; o glossário canônico ainda será criado.
- **Neutralidade ainda não demonstrada:** a arquitetura evita dependência de fornecedor, mas a portabilidade prática exigirá avaliação entre sistemas distintos.
- **Ausência de automação:** verificações são predominantemente manuais até que contratos estáveis justifiquem validadores.

## Impacto futuro

Este README será a entrada pública para adoção, contribuição e descoberta do AEK. À medida que fases forem concluídas, ele deverá apontar somente para capacidades implementadas e validadas, preservando histórico, compatibilidade e limitações conhecidas.

Mudanças no posicionamento, maturidade ou caminho de adoção devem permanecer sincronizadas com a Carta, o Roadmap e a arquitetura do núcleo.

## Critérios de aceitação

- [x] Missão, público e limites do AEK estão apresentados em `pt-BR`.
- [x] A arquitetura e os princípios refletem fontes aprovadas.
- [x] O estado atual diferencia capacidades aprovadas, planejadas e indisponíveis.
- [x] A navegação aponta para artefatos canônicos existentes.
- [x] Capacidades futuras não são apresentadas como implementadas.
- [x] Licença e titular estão identificados.
- [x] Riscos e impacto futuro estão documentados.
- [x] A revisão semântica e a verificação integral de links foram concluídas.
- [x] O mantenedor humano `algadejesus` revisou e aprovou a versão 0.1.0.

## Referências

- [Carta do Projeto](PROJECT_CHARTER.md)
- [Constituição do AEK](.aek-core/constitution/constitution.md)
- [Arquitetura do núcleo](.aek-core/README.md)
- [Roadmap do AEK](ROADMAP.md)
- [Padrão de documentação](docs/standards/documentation-standard.md)
- [Template documental canônico](.aek-core/templates/document-template.md)
- [Licença MIT](LICENSE)
- [Instruções canônicas para agentes](AGENTS.md)

## Histórico de versões

| Versão | Data | Autor | Resumo da mudança |
| --- | --- | --- | --- |
| 0.1.8 | 2026-07-21 | Mantenedores do AEK | Registro da política de segurança em rascunho. |
| 0.1.7 | 2026-07-21 | Mantenedores do AEK | Registro da decisão sobre canal e responsabilidade inicial de segurança. |
| 0.1.6 | 2026-07-21 | Mantenedores do AEK | Registro da aprovação do guia de contribuição. |
| 0.1.5 | 2026-07-21 | Mantenedores do AEK | Registro do guia de contribuição em rascunho. |
| 0.1.4 | 2026-07-21 | Mantenedores do AEK | Registro da aprovação da arquitetura de governança da contribuição. |
| 0.1.3 | 2026-07-21 | Mantenedores do AEK | Registro do rascunho da arquitetura de governança da contribuição. |
| 0.1.2 | 2026-07-21 | Mantenedores do AEK | Registro da validação e aprovação do adaptador do Claude Code. |
| 0.1.1 | 2026-07-21 | Mantenedores do AEK | Inclusão da arquitetura aprovada de instruções para agentes. |
| 0.1.0 | 2026-07-21 | Mantenedores do AEK | Entrada pública inicial revisada e aprovada por `algadejesus`. |
