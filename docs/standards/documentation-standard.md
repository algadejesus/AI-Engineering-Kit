---
title: "Padrão de documentação do AEK"
description: "Define metadados, estrutura, idioma, ciclo de vida e regras de autoria obrigatórias para a documentação do AI Engineering Kit."
version: "0.2.0"
status: "approved"
authors:
  - "Mantenedores do AEK"
reviewers:
  - "algadejesus"
owner: "Mantenedores do AEK"
created: "2026-07-20"
updated: "2026-07-20"
category: "standard"
profile: "full"
language: "pt-BR"
tags:
  - "documentacao"
  - "governanca"
  - "padroes"
---

# Padrão de documentação do AEK

## Propósito

Este padrão define como a documentação do AI Engineering Kit (AEK) é escrita, revisada, versionada, localizada e mantida. Ele estabelece um contrato previsível para contribuidores humanos, agentes de IA e futuras ferramentas de validação.

## Escopo

### Incluído no escopo

- Documentos Markdown mantidos como parte do AEK.
- Requisitos de YAML Front Matter e estados do ciclo de vida.
- Perfis documentais e aplicabilidade de seções.
- Idioma canônico e preservação de identificadores técnicos.
- Nomenclatura, links, diagramas, exemplos, referências e histórico de versões.
- Expectativas de revisão e gestão de mudanças.

### Fora do escopo

- Convenções de estilo para código-fonte.
- Conteúdo semântico de constituições, workflows, prompts ou quality gates.
- Documentação gerada de APIs e documentos de terceiros.
- Implementação da validação automatizada.
- Traduções oficiais para idiomas diferentes de `pt-BR`.

## Público-alvo

Este padrão destina-se a mantenedores, contribuidores, revisores, autores de ferramentas e agentes de IA que criam ou modificam documentação do AEK.

## Contexto

O AEK trata documentação como artefato de engenharia de primeira classe. Um contrato compartilhado mantém consistência sem exigir o mesmo nível de detalhe em todo documento. Por isso, este padrão separa requisitos universais de conteúdo exigido somente quando aplicável.

A versão `0.2.0` estabelece português do Brasil como idioma canônico. A migração preserva nomes de arquivos, campos estruturados, enums e identificadores necessários à interoperabilidade técnica.

## Definições

- **Documento normativo** — Artefato que define regras, contratos, decisões ou comportamento obrigatório.
- **Documento informativo** — Artefato que explica, apresenta ou ilustra sem criar requisitos.
- **Documento governado** — Artefato Markdown mantido pelo AEK que utiliza um dos perfis definidos neste padrão.
- **Perfil documental** — Contrato estrutural aplicado a um documento: `full`, `compact` ou `template-source`.
- **Template canônico** — Estrutura inicial aprovada em [document-template.md](../../.aek-core/templates/document-template.md).
- **Seção obrigatória** — Seção exigida pelo perfil aplicável.
- **Seção condicional** — Seção obrigatória quando houver conteúdo relevante; caso contrário, deve ser omitida.
- **Responsável pelo documento** — Pessoa ou papel de manutenção responsável pela correção e pelo ciclo de vida.
- **Linguagem normativa** — Termos `MUST`, `MUST NOT`, `SHOULD`, `SHOULD NOT` e `MAY`, interpretados conforme RFC 2119 e RFC 8174 quando escritos em maiúsculas.
- **Idioma canônico** — Idioma no qual o significado normativo oficial é mantido.

## Princípios

1. **Propósito antes da estrutura:** todo documento deve ter uma razão clara para existir.
2. **Uma fonte autoritativa:** requisitos são definidos uma vez e referenciados nos demais locais.
3. **Documentação proporcional:** a estrutura deve melhorar a compreensão, não produzir preenchimento artificial.
4. **Rastreabilidade:** responsabilidade, status, versões, dependências e decisões devem ser encontráveis.
5. **Convenções compatíveis com ferramentas:** metadados e links devem permitir validação futura.
6. **Neutralidade entre modelos:** a documentação deve ser utilizável por pessoas e diferentes sistemas de IA.
7. **Português com interoperabilidade:** a experiência humana é `pt-BR`, enquanto contratos técnicos estáveis permanecem portáveis.

## Arquitetura

O sistema documental possui três responsabilidades:

- Este padrão define o contrato normativo.
- Templates canônicos e especializados traduzem o contrato em estruturas reutilizáveis.
- Documentos instanciam um template e permanecem sujeitos ao padrão durante todo o ciclo de vida.

Templates não criam políticas. Se um template entrar em conflito com este padrão, este padrão prevalece.

## Diretrizes

### Linguagem normativa

Documentos normativos MUST utilizar palavras-chave RFC em maiúsculas ao declarar requisitos. Formas em minúsculas não são normativas. Requisitos SHOULD explicar sua justificativa quando ela não for evidente.

As palavras-chave RFC permanecem em inglês para preservar interpretação padronizada. O texto ao redor delas MUST ser escrito em português do Brasil.

### Idioma e localização

- Todo novo documento governado MUST declarar `language: "pt-BR"`.
- Conteúdo humano, títulos, headings, descrições, diagramas e exemplos MUST ser escritos em português do Brasil.
- Nomes de arquivos e diretórios estabelecidos, campos YAML, enums, IDs, comandos, APIs e símbolos de código MUST permanecer em sua forma técnica canônica.
- Um termo técnico sem tradução consolidada MAY permanecer em inglês e SHOULD ser explicado em português na primeira ocorrência.
- Uma tradução não oficial MAY existir como material informativo, mas MUST apontar para a versão canônica em `pt-BR` e declarar seu estado de sincronização.
- Traduções MUST preservar significado normativo; adaptação cultural não pode enfraquecer ou ampliar um requisito silenciosamente.
- Tags SHOULD usar português sem acentos para facilitar busca e ferramentas, salvo quando um identificador técnico exigir outra forma.

### YAML Front Matter

Todo documento Markdown governado MUST começar com YAML Front Matter válido contendo:

| Campo | Tipo | Obrigatoriedade | Regra |
| --- | --- | --- | --- |
| `title` | string | Obrigatório | Título humano conciso em `pt-BR`. |
| `description` | string | Obrigatório | Uma ou duas frases explicando propósito e assunto. |
| `version` | string | Obrigatório | Versão Semântica do documento. |
| `status` | enum | Obrigatório | `draft`, `in-review`, `approved`, `deprecated` ou `superseded`. |
| `authors` | lista de strings | Obrigatório | Pode ficar vazia somente em template ainda não instanciado. |
| `reviewers` | lista de strings | Obrigatório | Pode ficar vazia antes da revisão. |
| `owner` | string | Obrigatório | Pessoa ou papel responsável. |
| `created` | data | Obrigatório | Data ISO 8601 (`YYYY-MM-DD`). |
| `updated` | data | Obrigatório | Data ISO 8601 não anterior a `created`. |
| `category` | string | Obrigatório | Categoria registrada do artefato. |
| `profile` | enum | Obrigatório | `full`, `compact` ou `template-source`. |
| `language` | string | Obrigatório | `pt-BR` para documentos canônicos. |
| `tags` | lista de strings | Obrigatório | Termos de descoberta em minúsculas; pode ficar vazia. |

Campos adicionais MAY ser introduzidos por padrão ou template especializado. Eles MUST NOT redefinir o significado dos campos obrigatórios.

Documentos criados antes da versão `0.2.0` MAY omitir temporariamente `profile` e `language` durante a migração registrada na Fase 0. Um documento MUST declarar ambos antes de avançar para `in-review`.

### Perfis documentais

| Perfil | Uso pretendido | Contrato estrutural |
| --- | --- | --- |
| `full` | Documentos normativos, arquitetura, decisões, planos e guias substanciais. | Todas as seções universais e condicionais aplicáveis. |
| `compact` | READMEs de navegação, instruções operacionais concisas e arquivos comunitários do GitHub. | Conjunto reduzido otimizado para uso direto. |
| `template-source` | Templates reutilizáveis com placeholders intencionais. | Proveniência do template e estrutura das futuras instâncias. |

Durante a migração, a ausência de `profile` equivale a `full`. Autores MUST NOT escolher `compact` apenas para evitar arquitetura, riscos ou critérios de aceitação relevantes.

Documentos normativos, charters, constituições, roadmaps, arquiteturas, decisões, workflows e contratos públicos SHOULD usar `full`.

READMEs primariamente navegacionais, arquivos operacionais consumidos em runtime e arquivos comunitários regidos por esquema externo MAY usar `compact`.

Um documento `compact` MUST conter `Propósito`, `Escopo`, `Diretrizes`, `Referências` e `Histórico de versões`. Ele MUST incluir `Riscos e trade-offs`, `Impacto futuro` ou `Critérios de aceitação` quando criar obrigações ou riscos materiais.

Um `template-source` MUST:

- Declarar `template_id`, `template_version` e `template_updated`.
- Usar esses campos para identidade e evolução da fonte.
- Manter histórico da fonte separado do histórico fornecido à instância.
- Identificar campos e seções exclusivos da fonte que serão removidos após a cópia.
- Permitir placeholders somente para valores específicos da instância.
- Exigir que instâncias iniciem como `draft`, substituam autoria e responsabilidade, limpem revisores e definam suas próprias datas.
- Manter `version` igual a `template_version`; uma instância copiada começa em `0.1.0`, salvo regra especializada.

### Categorias

`category` utiliza este vocabulário controlado:

| Categoria | Artefato pretendido |
| --- | --- |
| `architecture` | Estrutura, limites ou interfaces de sistema. |
| `charter` | Missão, autoridade, escopo e sucesso do projeto. |
| `constitution` | Regras universais de comportamento e autoridade de agentes. |
| `decision` | Registro de decisão arquitetural ou de engenharia. |
| `guide` | Orientação informativa de uso ou navegação. |
| `policy` | Política obrigatória do projeto ou organização. |
| `reference` | Referência factual ou de interface estável. |
| `roadmap` | Sequência de capacidades e plano de maturidade. |
| `standard` | Padrão normativo de engenharia ou artefato. |
| `template` | Estrutura-fonte reutilizável. |

Padrões futuros MAY adicionar categorias como `context`, `prompt`, `quality` ou `workflow` atualizando este registro. Categoria não registrada MUST NOT avançar para `approved`.

### Ciclo de vida

```mermaid
stateDiagram-v2
    [*] --> draft
    state "em revisão (in-review)" as in_review
    draft --> in_review: pronto para revisão
    in_review --> draft: alterações solicitadas
    in_review --> approved: aprovado
    approved --> draft: revisão material
    approved --> in_review: revisão material já avaliada
    approved --> deprecated: uso desencorajado
    approved --> superseded: substituído
    deprecated --> superseded: substituto publicado
```

- Documento novo MUST começar como `draft`.
- Somente revisor ou mantenedor autorizado MAY marcar documento como `approved`.
- Revisão material de documento aprovado MUST retornar para `draft` ou `in-review`.
- Documento `superseded` MUST apontar para seu substituto próximo ao início.
- Documentos descontinuados ou substituídos MUST ser preservados quando necessários à rastreabilidade.

### Versionamento

Versões documentais MUST seguir Semantic Versioning:

- **MAJOR:** mudança incompatível em requisitos, contratos ou interpretação.
- **MINOR:** adição compatível ou nova orientação substancial.
- **PATCH:** esclarecimento, correção ou edição sem mudança semântica.

Toda mudança de versão MUST atualizar `updated` e o histórico. A versão do repositório e as versões individuais são independentes. A mudança do idioma canônico de inglês para `pt-BR` nesta fase pré-estável é registrada como `0.2.0`.

### Aplicabilidade das seções

Todo documento `full` MUST conter:

- `Propósito`
- `Escopo`
- `Público-alvo`
- `Diretrizes` ou seção normativa equivalente
- `Riscos e trade-offs`
- `Impacto futuro`
- `Critérios de aceitação`
- `Referências`
- `Histórico de versões`

As seguintes seções são condicionais e MUST ser incluídas quando relevantes:

- `Contexto` quando referências não forem suficientes.
- `Definições` quando houver termos especializados ou ambíguos.
- `Princípios` quando decisões decorrerem de valores explícitos.
- `Arquitetura` quando houver componentes, limites, interfaces ou fluxos.
- `Exemplos` quando melhorarem materialmente a aplicação correta.
- `Dependências` quando o artefato depender de contratos internos ou externos.
- Diagramas Mermaid quando relações, sequências, estados ou decisões forem mais claras visualmente.

Autores MUST omitir seção condicional não aplicável, em vez de adicionar “N/A”. Templates especializados MAY renomear ou adicionar seções preservando a intenção obrigatória.

### Títulos e headings

- Documento MUST conter exatamente um heading de nível um coerente com seu assunto.
- Headings humanos MUST usar português e sentence case.
- Níveis de heading MUST NOT ser saltados.
- Nomes de arquivos MUST usar lowercase kebab-case, exceto convenções como `README.md`, `LICENSE` e arquivos reconhecidos por ferramentas.

### Links e referências

- Links internos MUST ser relativos e SHOULD apontar para o artefato canônico.
- Links SHOULD usar rótulos descritivos em português em vez de URLs expostas.
- Referências MUST identificar padrões, decisões e fontes que afetem a interpretação.
- Referências normativas externas SHOULD usar URLs estáveis e autoritativas.
- Documento MUST NOT alegar que um link ou dependência foi validado sem verificação.

### Diagramas Mermaid

- Diagramas MUST representar informação mais clara visualmente do que em prosa ou tabela compacta.
- Rótulos humanos SHOULD estar em `pt-BR`; IDs técnicos MAY permanecer em inglês.
- Diagramas complexos SHOULD ser divididos para preservar legibilidade.
- Prosa MUST fornecer contexto suficiente para o diagrama.
- Diagrama MUST NOT ser a única representação de requisito crítico.

### Exemplos

- Exemplos MUST ser mínimos, relevantes e coerentes com as regras normativas.
- Exemplo ilustrativo MUST ser identificado como não normativo quando puder ser confundido com requisito.
- Exemplos de código SHOULD declarar entradas ou resultados quando não forem evidentes.
- Segredos, credenciais, dados pessoais e instruções executáveis inseguras MUST NOT aparecer em exemplos.

### Histórico de versões

O histórico MUST ser uma tabela em ordem cronológica inversa com versão, data, autor ou responsável e resumo. Ele registra versões documentais, não cada commit.

### Revisão

Antes de avançar para `in-review`, o autor MUST confirmar critérios de aceitação e verificar metadados, idioma, links, terminologia e coerência com artefatos governantes. `authors` e `reviewers` SHOULD conter identidades humanas estáveis. Um rascunho MAY usar um papel responsável, mas MUST identificar o revisor real antes da aprovação. `owner` MAY ser pessoa ou papel durável.

Quando houver mais de um mantenedor ativo, a aprovação MUST ser realizada por pessoa diferente do autor principal. O pull request ou registro equivalente MUST preservar a identidade de quem aprovou.

## Boas práticas

- Preferir seções curtas e listas explícitas a prosa densa.
- Referenciar definições e políticas em vez de copiá-las.
- Manter uma preocupação principal por documento.
- Registrar questões abertas como trabalho futuro rastreável.
- Revisar documentos aprovados quando suas dependências mudarem.
- Manter um glossário `pt-BR` para termos cuja tradução possa variar.

## Exemplos

### Front Matter mínimo válido

```yaml
---
title: "Padrão de context packs"
description: "Define a estrutura e o ciclo de vida dos context packs do AEK."
version: "0.1.0"
status: "draft"
authors:
  - "Mantenedores do AEK"
reviewers: []
owner: "Mantenedores do AEK"
created: "2026-07-20"
updated: "2026-07-20"
category: "standard"
profile: "full"
language: "pt-BR"
tags:
  - "contexto"
---
```

### Requisito normativo com justificativa

> Um workflow MUST declarar entradas e saídas para tornar hand-offs revisáveis e testáveis.

### Omissão de seção condicional

Um README apenas navegacional pode omitir `Arquitetura`. Uma especificação de workflow com ramificações e quality gates deve incluí-la e SHOULD usar um fluxograma Mermaid.

## Dependências

- [Template documental canônico](../../.aek-core/templates/document-template.md), versão 0.2.0, aprovado.
- [Guia do domínio de templates](../../.aek-core/templates/README.md), versão 0.2.0, aprovado.
- RFC 2119 e RFC 8174 para linguagem normativa.
- Semantic Versioning 2.0.0 para sintaxe e classificação de mudanças.

## Riscos e trade-offs

- **Cerimônia excessiva:** estrutura obrigatória pode gerar preenchimento artificial; perfis e seções condicionais mitigam o risco.
- **Pressão sobre o template genérico:** um template não otimiza todo artefato; templates especializados podem estendê-lo sem enfraquecê-lo.
- **Subjetividade do versionamento:** revisores devem avaliar compatibilidade do ponto de vista do leitor.
- **Migração temporária:** documentos anteriores a `0.2.0` permanecem parcialmente não conformes até tarefas específicas de migração.
- **Deriva manual:** convenções podem divergir antes da automação; quality gates futuros devem validar regras determinísticas.
- **Vocabulário híbrido:** termos técnicos em inglês podem reduzir fluidez, mas sua tradução indiscriminada prejudicaria interoperabilidade.
- **Divergência de traduções:** versões futuras em outros idiomas podem ficar desatualizadas; `pt-BR` permanece a fonte semântica canônica.

## Impacto futuro

Este padrão fornece o contrato para linting, validação de schema, catálogos, templates especializados e quality gates de pull request. Mudanças em metadados, idioma ou semântica de seções podem afetar todo documento governado e exigem orientação de migração.

## Critérios de aceitação

- [x] Metadados obrigatórios e estados do ciclo de vida estão definidos.
- [x] Perfis `full`, `compact` e `template-source` definem aplicabilidade.
- [x] Categorias e identidade de revisão são explícitas.
- [x] Seções obrigatórias e condicionais estão separadas.
- [x] Regras cobrem linguagem normativa, idioma, nomes, links, diagramas, exemplos, revisão e histórico.
- [x] Versionamento documental e do repositório são distintos.
- [x] Riscos, trade-offs, dependências e impacto futuro estão documentados.
- [x] O padrão referencia o template e seu guia.
- [x] A aprovação da versão inglesa `0.1.0` permanece no histórico.
- [x] A migração semântica para `pt-BR` foi revisada integralmente.
- [x] O mantenedor humano `algadejesus` aprovou a versão `0.2.0`.

## Referências

- [RFC 2119: Key words for use in RFCs to Indicate Requirement Levels](https://www.rfc-editor.org/rfc/rfc2119)
- [RFC 8174: Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words](https://www.rfc-editor.org/rfc/rfc8174)
- [Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html)
- [GitHub Docs: Sintaxe básica de escrita e formatação](https://docs.github.com/pt/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
- [GitHub Docs: Criar diagramas](https://docs.github.com/pt/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams)

## Histórico de versões

| Versão | Data | Autor | Resumo da mudança |
| --- | --- | --- | --- |
| 0.2.0 | 2026-07-20 | Mantenedores do AEK | Migração do idioma canônico para português do Brasil e inclusão do campo `language`. |
| 0.1.0 | 2026-07-20 | AEK maintainers | Primeira versão em inglês, aprovada por `algadejesus`. |
