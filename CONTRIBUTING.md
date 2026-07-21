---
title: "Guia de contribuição do AI Engineering Kit"
description: "Orienta a preparação, proposição, revisão e verificação de contribuições ao AEK."
version: "0.1.2"
status: "approved"
authors:
  - "Mantenedores do AEK"
reviewers:
  - "algadejesus"
owner: "Mantenedores do AEK"
created: "2026-07-21"
updated: "2026-07-21"
category: "policy"
profile: "compact"
language: "pt-BR"
tags:
  - "contribuicao"
  - "github"
  - "revisao"
---

# Guia de contribuição do AI Engineering Kit

## Propósito

Este guia define a porta de entrada operacional para propor mudanças pequenas, rastreáveis e revisáveis no AI Engineering Kit (AEK). Ele transforma a arquitetura aprovada de governança da contribuição em expectativas práticas para autoria, revisão e integração no GitHub.

O AEK está em desenvolvimento inicial. Contribuições devem respeitar a maturidade declarada no Roadmap e não apresentar rascunhos ou capacidades planejadas como disponíveis.

## Escopo

Este guia se aplica a mudanças públicas em documentação, estrutura, templates, exemplos, scripts, automações e demais artefatos versionados do AEK.

Não use issues, pull requests, discussões ou commits públicos para:

- vulnerabilidades ainda não corrigidas, segredos ou formas reproduzíveis de exploração;
- dados pessoais ou informações confidenciais;
- denúncias de conduta, pedidos de moderação ou acusações contra pessoas.

A política [SECURITY.md](SECURITY.md) existe como rascunho e o `CODE_OF_CONDUCT.md` ainda não foi publicado. O GitHub Private Vulnerability Reporting foi escolhido como canal exclusivo de segurança, mas ainda não está disponível porque o repositório público não foi configurado. Até sua ativação verificada, o projeto não solicita relatos sensíveis por canais públicos. Este guia não substitui essas políticas nem o futuro padrão de ADR/RFC.

## Diretrizes

### Antes de propor uma mudança

1. Leia o [README](README.md), o [Roadmap](ROADMAP.md) e as [instruções canônicas para agentes](AGENTS.md).
2. Confirme que a capacidade pertence à fase ativa e não está explicitamente adiada.
3. Identifique a fonte de autoridade aplicável e evite duplicar regras canônicas.
4. Delimite uma única mudança coerente, seus critérios de aceitação e suas dependências.
5. Classifique a proposta como rotineira, material ou potencialmente sensível.

Se o objetivo depender de decisão humana ainda não tomada, registre a dependência e aguarde orientação antes de implementar.

### Classificação e caminho de revisão

| Classe | Exemplos | Expectativa mínima |
| --- | --- | --- |
| Rotineira | Correção editorial, link, exemplo sem efeito normativo. | Explicar objetivo, preservar significado e verificar o conteúdo afetado. |
| Material | Nova regra, mudança de arquitetura, contrato público ou compatibilidade. | Documentar motivação, alternativas, trade-offs, riscos, impacto futuro e aceitação. |
| Potencialmente sensível | Vulnerabilidade, segredo, dado pessoal, conduta ou moderação. | Interromper a publicação e aguardar o canal privado da política aplicável. |

Um mantenedor pode reclassificar a proposta durante a triagem. Dividir uma mudança material em partes menores não reduz artificialmente seu impacto ou sua exigência de aprovação.

### Preparação da contribuição

- Crie uma branch dedicada quando o fluxo Git estiver disponível.
- Modifique apenas arquivos necessários ao objetivo aprovado.
- Preserve mudanças preexistentes e não reformate arquivos sem necessidade.
- Use português do Brasil no conteúdo humano e mantenha identificadores técnicos em sua forma canônica.
- Aplique YAML Front Matter e o perfil documental adequado aos documentos governados.
- Atualize referências, exemplos, critérios e histórico quando a mudança afetar contratos existentes.
- Não inclua credenciais, tokens, arquivos locais, dados proprietários ou saídas contendo segredos.

### Uso de inteligência artificial

Contribuições podem utilizar agentes de IA, desde que uma pessoa continue responsável pela proposta.

- A contribuição MUST seguir `AGENTS.md` e adaptadores aplicáveis.
- O autor MUST revisar conteúdo produzido por IA antes de apresentá-lo.
- Verificações, limitações, premissas relevantes e etapas não executadas MUST ser declaradas.
- Um agente de IA MUST NOT registrar aprovação humana, aceitar risco, aplicar sanção ou representar identidade humana.
- O uso de IA MUST NOT enviar segredos, dados pessoais ou conteúdo sem autorização a serviços externos.

### Verificação

Execute verificações proporcionais ao tipo e ao risco da mudança. Enquanto não houver automação canônica, mudanças documentais devem incluir ao menos:

```bash
git diff --check
```

Além disso, revise manualmente:

- links relativos e destinos referenciados;
- consistência entre Front Matter, estado, critérios de aceitação e histórico;
- terminologia e autoridade das fontes citadas;
- afirmações sobre capacidade, aprovação, validação e conclusão;
- ausência de segredos ou artefatos não intencionais no diff.

Não declare uma verificação como concluída se ela não foi executada. Falhas e limitações conhecidas devem acompanhar a proposta.

### Pull request

Quando o repositório possuir remoto e aceitar pull requests, a descrição deve informar:

- problema ou objetivo;
- escopo incluído e excluído;
- classificação da mudança;
- motivação e fontes de autoridade;
- arquivos e contratos afetados;
- verificações executadas e respectivos resultados;
- riscos, trade-offs e limitações;
- critérios de aceitação e itens ainda pendentes;
- aprovação humana exigida, quando aplicável.

O título deve ser conciso e descrever o resultado. O pull request deve evitar mudanças não relacionadas e responder aos comentários de revisão sem apagar o contexto necessário à decisão.

### Revisão e integração

- O autor realiza autorrevisão antes de solicitar revisão.
- O revisor avalia escopo, evidências, consistência, segurança, compatibilidade e critérios de aceitação.
- Comentários obrigatórios devem ser distinguíveis de sugestões opcionais.
- Mudanças solicitadas retornam ao autor para correção e nova verificação.
- Somente mantenedor humano autorizado pode aprovar, aceitar risco e integrar a mudança.
- Autoaprovação deve ser evitada quando houver mais de um mantenedor disponível.
- Rejeições materiais devem receber justificativa pública suficiente, salvo informação sensível.

### Definition of Done inicial

Uma contribuição está pronta para decisão humana somente quando:

- [ ] o objetivo e o escopo estão explícitos;
- [ ] a mudança está classificada e segue o caminho de revisão aplicável;
- [ ] fontes canônicas foram referenciadas, não duplicadas;
- [ ] documentação e histórico afetados estão sincronizados;
- [ ] verificações proporcionais foram executadas e relatadas;
- [ ] riscos, limitações e pendências estão visíveis;
- [ ] o diff não contém segredos ou arquivos não intencionais;
- [ ] os critérios de aceitação da proposta foram atendidos;
- [ ] a aprovação humana necessária foi registrada.

Esta lista estabelece prontidão para integração, não garante correção, segurança ou adequação a todos os contextos.

## Riscos e trade-offs

- **Processo manual:** a revisão custa mais esforço enquanto não existem validadores; isso evita automatizar regras instáveis.
- **Ausência de canais sensíveis:** relatos de segurança e conduta não possuem fluxo operacional; bloquear publicação pública reduz exposição, mas limita participação até as políticas correspondentes existirem.
- **Mantenedor único:** aprovação pode se tornar gargalo e não oferece independência plena; o guia não inventa quórum ou equipe inexistente.
- **Rigor proporcional:** classificação reduz cerimônia para mudanças simples, mas pode gerar divergência; a triagem humana resolve casos limítrofes.

## Impacto futuro

Com sua aprovação, este arquivo é a entrada canônica para contribuições públicas. `SECURITY.md` e `CODE_OF_CONDUCT.md` deverão substituir as limitações temporárias por canais e responsabilidades próprios, sem duplicar este fluxo.

Templates de pull request e automações futuras poderão implementar requisitos determinísticos deste guia. Eles deverão indicar a versão compatível e não criar novos requisitos sem atualização prévia da política canônica.

## Critérios de aceitação

- [x] O guia referencia autoridades existentes sem duplicar suas regras.
- [x] Mudanças rotineiras, materiais e sensíveis possuem caminhos distintos.
- [x] O fluxo cobre preparação, verificação, revisão e integração.
- [x] Os limites de agentes de IA e da aprovação humana estão explícitos.
- [x] Políticas e automações inexistentes não são apresentadas como disponíveis.
- [x] Riscos e limitações do estágio atual estão documentados.
- [x] O mantenedor humano `algadejesus` revisou e aprovou a versão `0.1.0`.

## Referências

- [Carta do Projeto](PROJECT_CHARTER.md)
- [Constituição do AEK](.aek-core/constitution/constitution.md)
- [Arquitetura de governança da contribuição](docs/architecture/contribution-governance.md)
- [Padrão de documentação](docs/standards/documentation-standard.md)
- [Roadmap do AEK](ROADMAP.md)
- [Instruções canônicas para agentes](AGENTS.md)

## Histórico de versões

| Versão | Data | Autor | Resumo da mudança |
| --- | --- | --- | --- |
| 0.1.2 | 2026-07-21 | Mantenedores do AEK | Registro da política de segurança em rascunho. |
| 0.1.1 | 2026-07-21 | Mantenedores do AEK | Registro da decisão sobre o futuro canal privado de segurança. |
| 0.1.0 | 2026-07-21 | Mantenedores do AEK | Guia inicial de contribuição aprovado por `algadejesus`. |
