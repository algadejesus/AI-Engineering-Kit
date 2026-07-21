---
title: "Roadmap do AI Engineering Kit"
description: "Define o caminho de evolução orientado a capacidades, as dependências, os marcos e os critérios de saída do AI Engineering Kit."
version: "0.2.11"
status: "approved"
authors:
  - "Mantenedores do AEK"
reviewers:
  - "algadejesus"
owner: "Mantenedores do AEK"
created: "2026-07-20"
updated: "2026-07-21"
category: "roadmap"
profile: "full"
language: "pt-BR"
tags:
  - "roadmap"
  - "planejamento"
  - "governanca"
---

# Roadmap do AI Engineering Kit

## Propósito

Este Roadmap define a evolução pretendida do AI Engineering Kit (AEK), desde uma estrutura inicial de governança até um framework de engenharia estável e neutro em relação a modelos. Ele sequencia capacidades por dependência e evidência, não por datas arbitrárias de entrega.

O Roadmap é um contrato de planejamento, não um backlog. Ele identifica resultados, limites e critérios de prontidão, permitindo que mantenedores selecionem a menor tarefa coerente dentro da fase ativa.

## Escopo

### Incluído no escopo

- Fases de capacidade e suas dependências.
- Critérios de entrada e saída para a maturidade do framework.
- Classificação do estado atual e semântica de progresso.
- Regras de priorização e sequenciamento.
- Validação, adoção, automação e prontidão para lançamento.
- Governança, revisão e evolução do Roadmap.

### Fora do escopo

- Planejamento de sprints, atribuição de issues e agenda de contribuidores.
- Compromissos de calendário sem capacidade estabelecida.
- Especificações detalhadas de artefatos individuais.
- Planos de adoção específicos de organizações.
- Promessas de produto ou compatibilidade sem evidências publicadas.

## Público-alvo

Este Roadmap destina-se a mantenedores, contribuidores, adotantes, revisores e agentes de IA que selecionem ou avaliem a próxima tarefa do framework.

## Contexto

O AEK começa com uma estrutura parcial de repositório e documentos fundamentais em diferentes estados de maturidade. O projeto deve evitar projetar todo o framework antes de validar um workflow real e automatizar convenções antes que seus contratos estejam estáveis.

O modelo de evolução estabelece primeiro a governança, depois constrói um recorte vertical completo, generaliza somente a partir de evidências e introduz automação quando regras determinísticas estiverem suficientemente estáveis.

## Definições

- **Fase** — Estágio coerente de capacidade com critérios explícitos de entrada e saída.
- **Marco** — Resultado revisável dentro de uma fase, possivelmente composto por várias tarefas aprovadas separadamente.
- **Recorte vertical** — Workflow completo que integra constituição, contexto, prompts, quality gates, templates e evidências.
- **Critério de saída** — Evidência verificável exigida antes de ativar a próxima fase dependente.
- **Fase ativa** — Primeira fase cujos critérios obrigatórios de saída permanecem incompletos.
- **Rascunho** — Conteúdo existente que ainda não recebeu a aprovação humana obrigatória.
- **Aprovado** — Artefato aceito por pessoa autorizada conforme suas regras de ciclo de vida.
- **Validado** — Capacidade aprovada em suas verificações contra uso representativo.
- **Adiado** — Item excluído intencionalmente do escopo ativo até existir dependência ou gatilho declarado.

## Princípios

1. **Dependências determinam a sequência.** Artefatos dependentes não devem estabilizar antes de seus contratos governantes.
2. **Um incremento coerente por vez.** Cada tarefa deve produzir resultado focado e revisável.
3. **Evidência precede generalização.** Abstrações reutilizáveis exigem exemplos representativos.
4. **Manual antes de automatizado.** Um contrato deve ser compreensível e utilizável antes de ser aplicado por ferramentas.
5. **Qualidade antes de amplitude.** Um recorte vertical validado vale mais do que vários rascunhos desconectados.
6. **Cronogramas não são inventados.** Datas seguem capacidade e compromissos; não substituem prontidão.
7. **Aprovação humana permanece explícita.** Criar rascunho nunca implica ratificação.
8. **Neutralidade entre modelos exige demonstração.** Alegações de portabilidade exigem avaliação entre modelos ou fornecedores materialmente diferentes.

## Arquitetura

### Progressão de capacidades

```mermaid
flowchart LR
    P0[Fase 0<br/>Linha de base de governança]
    P1[Fase 1<br/>Contratos do núcleo]
    P2[Fase 2<br/>Recorte vertical de referência]
    P3[Fase 3<br/>Adoção e automação]
    P4[Fase 4<br/>Ecossistema estável]

    P0 -->|fundamentos aprovados| P1
    P1 -->|contratos integráveis| P2
    P2 -->|evidências validadas| P3
    P3 -->|adoção repetível| P4
```

Cada fase restringe a seguinte. Trabalho MAY explorar uma fase futura para reduzir incerteza, mas uma capacidade futura MUST NOT ser apresentada como estável ou amplamente suportada antes de satisfazer dependências e critérios de saída.

### Modelo de dependências

```mermaid
flowchart TD
    DS[Padrão de documentação] --> PC[Carta do projeto]
    PC --> CO[Constituição]
    DS --> AR[Padrões de artefatos]
    CO --> AR
    AR --> CTX[Contratos de contexto]
    AR --> WF[Contratos de workflow]
    AR --> QG[Contratos de qualidade]
    CTX --> VS[Recorte vertical de referência]
    WF --> VS
    QG --> VS
    VS --> EX[Exemplos validados]
    EX --> AU[Automação]
    EX --> AP[Perfis de adoção]
    AU --> RB[Linha de base de lançamento]
    AP --> RB
```

## Estado atual

O estado abaixo descreve a maturidade dos artefatos, não o histórico Git.

| Capacidade | Estado | Evidência | Gate restante |
| --- | --- | --- | --- |
| Contrato documental | Aprovado | Padrão e template canônico `0.2.0`. | Nenhum para a Fase 0. |
| Estratégia do projeto | Aprovada | Carta `0.2.2`. | Nenhum para a Fase 0. |
| Constituição de agentes | Aprovada | Constituição `0.2.0` com 28 cláusulas. | Nenhum para a Fase 0. |
| Arquitetura do núcleo | Aprovada | Mapa arquitetural `0.2.4` em `pt-BR`. | Nenhum para a Fase 0. |
| Guias dos domínios | Aprovados | READMEs dos seis domínios seguem o padrão documental. | Nenhum para a Fase 0. |
| Entrada pública | Aprovada | `README.md` versão `0.1.8` apresenta posicionamento, maturidade e navegação. | Nenhum para a Fase 0. |
| Orientação de contribuição e IA | Parcial | Instruções e guia aprovados; política de segurança `0.1.0` em rascunho com canal ainda inativo. | Publicação no GitHub, ativação e aprovação da política de segurança; política de conduta e disciplina de decisões. |
| Licenciamento | Aprovado | Licença MIT atribuída a Alexandre de Jesus em `LICENSE`. | Nenhum para a Fase 0. |
| Workflow de referência | Não iniciado | Não existe exemplo completo. | Contratos dos artefatos do núcleo. |
| Qualidade automatizada | Não iniciada | Não existem validadores ou verificações no GitHub. | Regras estáveis e exemplos representativos. |
| Linha de base de lançamento | Parcial | O histórico Git possui commit inicial; ainda não existem lançamentos. | Governança, validação e adoção. |

A fase ativa é a **Fase 0 — Linha de base de governança**.

## Diretrizes

### Estado e progresso

- Um marco MUST ser declarado concluído somente quando todos os critérios obrigatórios tiverem evidência.
- Rascunho, aprovado, implementado e validado MUST NOT ser usados como sinônimos.
- Itens opcionais MUST NOT bloquear uma fase, salvo quando mantenedores os promoverem explicitamente a escopo obrigatório.
- Relatórios de progresso SHOULD apontar para artefatos, verificações, decisões ou exemplos, não para percentuais isolados.
- Uma fase MAY conter tarefas aprovadas separadamente, mas marcos não relacionados MUST NOT ser reunidos em uma execução.

### Sequenciamento

- A primeira dependência não atendida SHOULD ser tratada antes de seus consumidores.
- Um protótipo dependente MAY testar um contrato, mas MUST ser identificado como experimental.
- Automação MUST suceder requisitos estáveis e verificáveis manualmente.
- Templates gerais MUST derivar de ao menos um caso revisado quando sua estrutura for específica de domínio.
- Alegações públicas MUST refletir maturidade alcançada, não intenção do Roadmap.

### Priorização

Tarefas candidatas SHOULD ser avaliadas nesta ordem:

1. Necessidade constitucional e de segurança.
2. Desbloqueio de dependência da fase ativa.
3. Redução de incerteza arquitetural ou retrabalho.
4. Evidência de necessidade representativa de usuário.
5. Melhoria de qualidade, revisabilidade ou portabilidade.
6. Custo de implementação e manutenção futura.

Uma tarefa de prioridade inferior MAY avançar quando for independente, de baixo risco e não desviar a fase ativa. A justificativa deve ser registrada.

## Fase 0 — Linha de base de governança

### Objetivo

Estabelecer os contratos mínimos aprovados de produto, autoridade, documentação, contribuição e aspectos jurídicos necessários para evoluir o AEK coerentemente.

### Critérios de entrada

- A estrutura do repositório existe.
- A intenção do projeto foi fornecida por mantenedor autorizado.

### Marcos obrigatórios

#### 0.1 Governança documental

- [x] Aprovar o padrão de documentação.
- [x] Aprovar o template canônico e o guia de templates.
- [x] Definir abordagem controlada de migração para documentos anteriores ao padrão.

#### 0.2 Governança do produto e constitucional

- [x] Aprovar a Carta do Projeto.
- [x] Ratificar a Constituição após a aprovação da Carta.
- [x] Registrar autoridade de ratificação e papel inicial de manutenção.

#### 0.3 Governança do repositório

- [x] Selecionar licença de código aberto por decisão humana explícita.
- [x] Estabelecer o `README.md` público após a aprovação do posicionamento.
- [x] Definir instruções neutras em relação a modelos e o papel de arquivos específicos como `CLAUDE.md`.
- [ ] Definir práticas iniciais de contribuição, conduta, relato de segurança e registro de decisões.
- [x] Estabelecer o histórico Git inicial após revisão de segredos e artefatos não intencionais.

#### 0.4 Alinhamento documental

- [x] Aprovar a arquitetura do núcleo.
- [x] Adequar os guias dos domínios ao padrão documental aprovado.
- [x] Definir inventário e responsabilidade dos artefatos sem criar documentos especulativos vazios.
- [ ] Verificar terminologia e links de autoridade em toda a linha de base.

### Critérios de saída

- [x] Padrão documental e template canônico aprovados.
- [x] Carta do Projeto aprovada.
- [x] Constituição ratificada após a Carta.
- [x] Licença selecionada e texto válido presente.
- [x] README público descreve corretamente maturidade e entrada.
- [x] Arquitetura de contribuição e instruções documentada.
- [ ] Documentos da linha de base seguem o padrão ou possuem exceções rastreadas.
- [ ] Não há segredo conhecido, link obrigatório quebrado ou declaração de autoridade contraditória.

## Fase 1 — Contratos do núcleo

### Objetivo

Definir contratos interoperáveis mínimos dos artefatos do AEK antes de construir um workflow de referência.

### Critérios de entrada

- Todos os critérios de saída da Fase 0 foram atendidos.
- Documentos governantes possuem versões aprovadas adequadas a referências dependentes.

### Marcos obrigatórios

1. **Decisões e especificações:** definir padrões e templates de ADR e RFC, com ciclo de vida, autoridade, compatibilidade, identificadores e substituição.
2. **Contexto:** definir estrutura, proveniência, atualidade, confiança, sensibilidade e delimitação de context packs, com um exemplo mínimo.
3. **Workflow:** definir entradas, saídas, estados, gates, escalonamento, evidências, falhas e mapeamento constitucional.
4. **Qualidade:** definir tipos de gate, severidade, evidência, correção, exceções, aprovação e Definition of Done.
5. **Prompt:** definir metadados, variáveis, contratos, versionamento, avaliação e adaptação a fornecedores sem duplicar autoridade superior.

### Critérios de saída

- [ ] Cada tipo de artefato possui contrato delimitado e aprovado.
- [ ] Contratos identificam autoridade, entradas, saídas, responsabilidade, ciclo de vida e falhas.
- [ ] Dependências entre domínios são explícitas e não circulares.
- [ ] Ao menos um exemplo mínimo exercita cada contrato.
- [ ] Nenhum contrato depende semanticamente de um único fornecedor de IA.
- [ ] Os contratos permitem projetar um workflow completo de referência.

## Fase 2 — Recorte vertical de referência

### Objetivo

Validar o AEK de ponta a ponta em um workflow representativo antes de expandir o framework.

### Critérios de entrada

- Todos os critérios de saída da Fase 1 foram atendidos.
- Os contratos do núcleo podem ser integrados sem dependências circulares conhecidas.

O cenário SHOULD ser comum, revisável, delimitado e suficiente para exercitar contexto, decisão, implementação, verificação e relatório. Uma pequena mudança de repositório é preferível a uma implantação em produção por fornecer evidência representativa com menor risco externo.

### Marcos obrigatórios

1. **Cenário:** definir objetivo, repositório de teste, restrições, aceitação, ameaças, representatividade e limitações.
2. **Workflow completo:** integrar contexto, planejamento, autorização, execução, quality gates, evidência e relatório, incluindo falha e escalonamento.
3. **Avaliação neutra:** executar ou simular o mesmo workflow com dois sistemas de IA materialmente diferentes, quando houver acesso.
4. **Revisão por evidência:** resolver ambiguidades e criar artefatos reutilizáveis somente onde houver recorrência demonstrada.

### Critérios de saída

- [ ] Um workflow completo é documentado e reproduzível.
- [ ] Caminhos de sucesso, falha, escalonamento e conclusão parcial são demonstrados.
- [ ] Evidências ligam resultados a entradas, decisões, verificações e aprovações.
- [ ] Verificações determinísticas e baseadas em julgamento estão separadas.
- [ ] Alegações de neutralidade possuem evidência entre sistemas ou limitação explícita.
- [ ] Lições aprendidas foram incorporadas por mudanças revisadas.

## Fase 3 — Adoção e automação

### Objetivo

Tornar capacidades validadas fáceis de adotar e aplicar sem ocultar seus contratos.

### Critérios de entrada

- A Fase 2 produziu um workflow de referência validado.
- As regras selecionadas para automação são estáveis e verificáveis de forma determinística.

### Marcos obrigatórios

1. **Validação:** verificar Front Matter, links, IDs, ciclo de vida e relações, com falhas legíveis, execução local, testes e dados de teste.
2. **GitHub:** adicionar templates focados, formulários, revisões e CI proporcionais ao risco, com permissões e manutenção documentadas.
3. **Adoção:** definir perfis mínimo e ampliado, limites de customização, atualização e compatibilidade.
4. **Novos workflows:** adicionar somente necessidades recorrentes e ampliar bibliotecas a partir de evidências validadas.

### Critérios de saída

- [ ] Regras determinísticas possuem validação local e em CI.
- [ ] Automação possui testes, documentação, responsabilidade e mensagens acionáveis.
- [ ] Um novo repositório consegue seguir o perfil mínimo de adoção.
- [ ] Dois workflows distintos reutilizam contratos sem duplicação semântica.
- [ ] Atualização e compatibilidade estão documentadas.

## Fase 4 — Ecossistema estável

### Objetivo

Estabelecer uma linha de base pública sustentável, com portabilidade, governança de contribuições e disciplina de lançamentos demonstradas.

### Critérios de entrada

- A adoção e a automação são repetíveis.
- Existem evidências de mais de um workflow e contexto de adoção.

### Marcos obrigatórios

1. **Prontidão:** definir superfície de compatibilidade e processo de lançamento; concluir revisões de segurança, documentação, links, licença e higiene.
2. **Governança:** definir manutenção, propostas, descontinuação, suporte, vulnerabilidades e manutenção de adaptadores.
3. **Evidência de maturidade:** demonstrar uso entre modelos, workflows e repositórios; medir revisabilidade, defeitos, esforço e custo.

### Critérios de saída

- [ ] Contrato de compatibilidade e processo de lançamento aprovados.
- [ ] Documentação pública corresponde às capacidades validadas.
- [ ] Governança não depende de conhecimento individual não documentado.
- [ ] Responsabilidades de segurança e manutenção estão atribuídas.
- [ ] Alegações de portabilidade e adoção possuem evidências.
- [ ] Lançamento público estável foi aprovado explicitamente.

## Capacidades adiadas

- Serviços hospedados de execução ou orquestração de agentes.
- Grandes catálogos ou mercados de prompts.
- Pontuação automática apresentada como substituta da revisão humana.
- Otimização ampla e específica de fornecedores no núcleo.
- Alegações de certificação ou conformidade.
- Ecossistemas de plugins e registros remotos.
- Coleta de telemetria de repositórios adotantes.
- Modelos prescritivos de maturidade organizacional.

O adiamento não rejeita exploração futura; impede que funcionalidades especulativas concorram com a fase ativa.

## Governança do Roadmap

### Seleção da próxima tarefa

Mantenedores SHOULD selecionar o menor marco não resolvido que pertença à fase ativa, possua dependências disponíveis, reduza incerteza relevante, possa ser revisado isoladamente e tenha critérios explícitos de aceitação.

### Alteração do Roadmap

- Mudança material de fase, dependência ou critério MUST explicar por que a sequência atual deixou de ser adequada.
- Mudanças MUST avaliar impacto no trabalho ativo e nas expectativas públicas.
- Evidência concluída MUST NOT ser reescrita apenas para aparentar coerência com novo plano.
- Itens adiados MAY ser promovidos somente com necessidade demonstrada e análise de dependências.
- Metas de calendário MAY ser adicionadas quando houver responsáveis e capacidade realista; devem ser previsões, não evidências de prontidão.

### Cadência de revisão

O Roadmap SHOULD ser revisado quando uma fase terminar, uma dependência material mudar, evidências de adoção contradisserem premissas ou a capacidade de manutenção mudar substancialmente.

## Boas práticas

- Vincular marcos a issues ou RFCs focados quando a execução começar.
- Manter trabalho experimental separado de capacidades suportadas.
- Remover linguagem que não reflita mais as evidências.
- Registrar por que capacidades atraentes permanecem adiadas.
- Preferir revisões de saída de fase a percentuais de conclusão.

## Exemplos

### Seleção apropriada

Com Carta e Constituição aprovadas, migrar e revisar a arquitetura do núcleo é mais apropriado do que criar um validador de prompts, pois conclui uma dependência da fase ativa sem automatizar contrato instável.

### Alegação inadequada de conclusão

Criar arquivos para todos os templates planejados não conclui a Fase 1. Contratos devem ser aprovados, exemplos devem exercitá-los e dependências devem permanecer coerentes.

### Exploração legítima

Um workflow experimental pequeno pode testar a expressividade do contrato durante a Fase 1. Ele não pode ser anunciado como workflow de referência suportado antes de satisfazer os critérios da Fase 2.

## Dependências

- [Carta do projeto AI Engineering Kit](PROJECT_CHARTER.md), versão 0.2.2, aprovada.
- [Constituição do AEK](.aek-core/constitution/constitution.md), versão 0.2.0, aprovada.
- [Padrão de documentação do AEK](docs/standards/documentation-standard.md), versão 0.2.0, aprovado.
- Decisões humanas sobre governança, licença, autoridade de manutenção e aprovação de lançamentos.

As dependências documentais governantes estão aprovadas. A migração semântica e o estado atualizado deste Roadmap foram revisados pelo mantenedor humano `algadejesus`.

## Riscos e trade-offs

- **Início intensivo em governança:** a Fase 0 adia amplitude, mas reduz contradição, retrabalho e autoridade ambígua.
- **Ausência de datas:** partes interessadas recebem menor previsibilidade; a prontidão permanece honesta até haver capacidade para previsões.
- **Viés de um recorte:** um workflow não representa todos os contextos; ele cria base de evidência, não prova universal.
- **Gargalo de aprovação:** ratificação humana pode limitar progresso; unidades pequenas preservam responsabilidade e fluxo.
- **Rigidez das fases:** novas evidências podem indicar sequência melhor; a governança permite mudança com análise explícita.
- **Automação tardia:** validação manual custa esforço inicial, mas evita codificar regras instáveis.
- **Expansão de escopo:** cada domínio pode crescer indefinidamente; critérios de saída e adiamentos protegem o foco.

## Impacto futuro

Este Roadmap estabelece a lógica de dependências para o trabalho futuro do AEK. Issues, RFCs, lançamentos e relatórios de progresso devem referenciar suas fases e marcos quando a governança correspondente existir.

Com evidências de adoção, o Roadmap pode ganhar metas mensuráveis, previsões baseadas em capacidade e novas fases, preservando a distinção entre planejado, rascunho, aprovado, implementado e validado.

## Critérios de aceitação

- [x] O estado atual não trata rascunhos como aprovados.
- [x] A evolução está organizada por capacidades e dependências, não por datas arbitrárias.
- [x] Cada fase possui objetivo, critérios de entrada, marcos e critérios de saída.
- [x] Governança, contratos, validação, adoção, automação e lançamentos estão sequenciados.
- [x] Um recorte vertical precede generalização e automação amplas.
- [x] Regras de priorização e seleção da próxima tarefa estão explícitas.
- [x] Capacidades adiadas protegem o escopo ativo.
- [x] Riscos, trade-offs, dependências e impacto futuro estão documentados.
- [x] O Roadmap segue o Padrão de documentação do AEK `0.2.0`.
- [x] Documentos governantes foram aprovados na ordem de dependência.
- [x] A migração semântica para `pt-BR` e o estado da Fase 0 foram revisados integralmente.
- [x] O mantenedor humano `algadejesus` revisou e aprovou a versão 0.2.0.

## Referências

- [Carta do projeto AI Engineering Kit](PROJECT_CHARTER.md)
- [Constituição do AEK](.aek-core/constitution/constitution.md)
- [Padrão de documentação do AEK](docs/standards/documentation-standard.md)
- [Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html)

## Histórico de versões

| Versão | Data | Autor | Resumo da mudança |
| --- | --- | --- | --- |
| 0.2.11 | 2026-07-21 | Mantenedores do AEK | Registro da auditoria de publicação e consolidação da linha de base Git. |
| 0.2.10 | 2026-07-21 | Mantenedores do AEK | Registro da política de segurança em rascunho e de seus gates operacionais. |
| 0.2.9 | 2026-07-21 | Mantenedores do AEK | Registro da decisão sobre canal e responsabilidade inicial de segurança. |
| 0.2.8 | 2026-07-21 | Mantenedores do AEK | Registro da aprovação do guia de contribuição. |
| 0.2.7 | 2026-07-21 | Mantenedores do AEK | Registro do guia de contribuição em rascunho. |
| 0.2.6 | 2026-07-21 | Mantenedores do AEK | Registro da aprovação da arquitetura de governança da contribuição. |
| 0.2.5 | 2026-07-21 | Mantenedores do AEK | Registro do rascunho da arquitetura de governança da contribuição. |
| 0.2.4 | 2026-07-21 | Mantenedores do AEK | Registro da validação e aprovação do adaptador `CLAUDE.md`. |
| 0.2.3 | 2026-07-21 | Mantenedores do AEK | Registro de `AGENTS.md` como fonte neutra e `CLAUDE.md` como adaptador pendente de teste. |
| 0.2.2 | 2026-07-21 | Mantenedores do AEK | Reconciliação do estado da arquitetura, dos guias, do README público e do histórico Git. |
| 0.2.1 | 2026-07-21 | Mantenedores do AEK | Registro da seleção da licença MIT e atualização do estado da Fase 0. |
| 0.2.0 | 2026-07-20 | Mantenedores do AEK | Migração para português do Brasil, atualização da Fase 0 e aprovação por `algadejesus`. |
| 0.1.0 | 2026-07-20 | AEK maintainers | Roadmap inicial em inglês; não aprovado. |
