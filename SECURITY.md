---
title: "Política de segurança do AI Engineering Kit"
description: "Define o escopo, o canal privado e o tratamento inicial de vulnerabilidades de segurança no AEK."
version: "0.1.0"
status: "draft"
authors:
  - "Mantenedores do AEK"
reviewers: []
owner: "algadejesus"
created: "2026-07-21"
updated: "2026-07-21"
category: "policy"
profile: "compact"
language: "pt-BR"
tags:
  - "seguranca"
  - "vulnerabilidades"
  - "github"
---

# Política de segurança do AI Engineering Kit

## Propósito

Esta política define como vulnerabilidades relacionadas ao AI Engineering Kit (AEK) serão relatadas, triadas, corrigidas e divulgadas de forma coordenada. Seu objetivo é reduzir exposição desnecessária, preservar evidências e manter responsabilidade humana explícita.

> **Estado operacional:** esta política é um rascunho. O canal escolhido ainda não está disponível porque o repositório público no GitHub não foi configurado e o relato privado de vulnerabilidades não foi habilitado e testado.

## Escopo

### Incluído no escopo

- Falhas em scripts, automações, workflows, templates ou exemplos mantidos pelo AEK que possam expor dados, segredos ou permissões.
- Instruções do AEK que induzam comportamento inseguro de forma reproduzível e material.
- Mecanismos de contexto, prompts ou integrações mantidas pelo projeto que atravessem limites de confiança incorretamente.
- Configurações do próprio repositório que reduzam controles de segurança declarados pelo AEK.

### Fora do escopo

- Vulnerabilidades em GitHub, modelos, provedores, dependências ou ferramentas de terceiros não mantidas pelo AEK.
- Conteúdo enganoso, resposta incorreta de modelo ou prompt injection sem impacto de segurança reproduzível nos artefatos do AEK.
- Suporte geral, dúvidas, sugestões de melhoria e defeitos sem consequência de segurança.
- Testes em sistemas, contas, dados ou infraestrutura sem autorização explícita do respectivo proprietário.
- Engenharia social, negação de serviço, spam ou tentativas de obter dados de terceiros.

Problemas de terceiros devem ser encaminhados ao programa de segurança do respectivo fornecedor. Este projeto não pode aceitar risco nem coordenar correções em nome de terceiros.

## Versões suportadas

O AEK ainda não publicou lançamento estável nem pacote de adoção suportado. Portanto, não existe neste momento uma linha de versão com garantia de correções de segurança.

| Linha | Suporte de segurança |
| --- | --- |
| Versões publicadas | Nenhuma versão publicada. |
| Estado de desenvolvimento atual | Avaliado em melhor esforço, sem compromisso de SLA ou retrocompatibilidade. |

Esta tabela deverá ser substituída por uma matriz de versões suportadas antes do primeiro lançamento público estável.

## Como relatar uma vulnerabilidade

### Canal aprovado

O canal exclusivo será o **GitHub Private Vulnerability Reporting** deste repositório. `algadejesus` é o responsável humano inicial pela triagem.

O canal somente poderá ser apresentado como operacional depois que:

1. o repositório público oficial existir no GitHub;
2. o relato privado de vulnerabilidades estiver habilitado nas configurações do repositório;
3. a opção **Report a vulnerability** estiver visível na área de segurança;
4. `algadejesus` confirmar acesso aos relatos e notificações correspondentes.

Enquanto esses critérios não forem atendidos, não publique detalhes de vulnerabilidade em issue, pull request, discussão, commit ou outro canal público. O projeto não oferece e-mail alternativo nesta etapa.

Quando o canal estiver ativo, o relato deve incluir, quando possível:

- resumo e impacto potencial;
- artefatos e versões ou revisões afetadas;
- pré-condições e limites de confiança envolvidos;
- etapas mínimas para reprodução;
- evidências sem segredos ou dados pessoais desnecessários;
- mitigação ou correção sugerida, se conhecida;
- informação sobre divulgação prévia ou prazo externo relevante.

Não inclua credenciais reais. Use dados sintéticos e minimize qualquer informação pessoal ou proprietária.

## Tratamento do relato

```mermaid
flowchart TD
    R[Relato privado] --> T[Triagem por algadejesus]
    T --> S{Está no escopo?}
    S -->|Não| E[Encerrar ou encaminhar com justificativa segura]
    S -->|Sim| V[Validar impacto e reprodução]
    V --> P[Planejar contenção e correção]
    P --> C[Implementar e verificar em ambiente controlado]
    C --> A[Aprovação humana da correção e divulgação]
    A --> D[Divulgação coordenada e registro seguro]
```

- O responsável deve confirmar recebimento quando houver capacidade, sem prometer prazo não estabelecido.
- A triagem deve verificar escopo, impacto, explorabilidade, evidência e exposição existente.
- Acesso ao relato deve ser limitado às pessoas necessárias para análise e correção.
- Severidade não deve ser declarada sem evidência e método aplicável.
- Correções devem receber verificação proporcional e aprovação humana antes da divulgação.
- Informações públicas devem omitir segredos, dados pessoais e detalhes exploráveis ainda necessários à proteção dos usuários.
- Relatos fora do escopo devem ser encerrados ou encaminhados sem divulgar conteúdo sensível.

O projeto não oferece atualmente recompensa financeira, programa de bug bounty, prazo garantido de resposta ou proteção jurídica adicional além da legislação aplicável. Esta política não autoriza acesso a sistemas ou dados de terceiros.

## Diretrizes

- Vulnerabilidades ainda não corrigidas MUST NOT ser discutidas em canais públicos do projeto.
- O GitHub Private Vulnerability Reporting MUST ser o único canal declarado para relatos de segurança.
- Endereços pessoais MUST NOT ser publicados como contingência sem nova decisão humana explícita.
- `algadejesus` MUST permanecer responsável inicial até substituição documentada e aprovada.
- Agentes de IA MAY apoiar análise e redação somente com contexto minimizado e autorização humana.
- Agentes de IA MUST NOT receber segredos desnecessários, aceitar risco, decidir divulgação ou encerrar relato em nome do responsável.
- Alegações de correção MUST indicar evidências, limitações e versões afetadas.
- Divulgação MUST ser coordenada por pessoa autorizada e considerar risco residual e consumidores afetados.

## Riscos e trade-offs

- **Canal único:** reduz dispersão e exposição, mas depende da disponibilidade e das permissões do GitHub.
- **Sem contingência:** evita publicar endereço pessoal, porém impede relatos privados enquanto o recurso não estiver ativo.
- **Sem SLA:** preserva honestidade diante da capacidade atual, mas oferece menor previsibilidade a pesquisadores.
- **Sem versões estáveis:** permite corrigir a linha em desenvolvimento, mas não fornece compromisso de suporte a consumidores.
- **Responsável único:** oferece autoridade clara, mas cria risco de indisponibilidade e ausência de revisão independente.

## Impacto futuro

Antes do primeiro lançamento estável, esta política deverá definir linhas suportadas, expectativa realista de resposta, processo de advisories e responsabilidade de substituição. A adoção de uma equipe poderá exigir triagem compartilhada, escalonamento e tratamento de conflitos de interesse.

Se o projeto migrar de plataforma ou adotar canal adicional, a mudança deverá preservar confidencialidade, atualizar referências públicas e oferecer transição explícita. Templates e automações futuras poderão implementar esta política, mas não ampliar sua autoridade.

## Critérios de aceitação

- [x] Escopo e exclusões de segurança estão explícitos.
- [x] O estado de suporte a versões é apresentado sem garantias inexistentes.
- [x] Canal exclusivo e responsável inicial refletem decisão humana registrada.
- [x] Conteúdo esperado e fluxo de tratamento estão documentados.
- [x] Prazos, recompensas e proteções não oferecidos estão declarados.
- [x] Limites para publicação e agentes de IA estão explícitos.
- [ ] O repositório público oficial foi configurado no GitHub.
- [ ] O GitHub Private Vulnerability Reporting foi habilitado.
- [ ] Visibilidade do formulário, acesso e notificações foram verificados por `algadejesus`.
- [ ] O mantenedor humano `algadejesus` revisou e aprovou a versão `0.1.0`.

## Referências

- [Arquitetura de governança da contribuição](docs/architecture/contribution-governance.md)
- [Guia de contribuição](CONTRIBUTING.md)
- [Constituição do AEK](.aek-core/constitution/constitution.md)
- [Carta do Projeto](PROJECT_CHARTER.md)
- [Configuração do relato privado de vulnerabilidades no GitHub](https://docs.github.com/en/code-security/how-tos/report-and-fix-vulnerabilities/configure-vulnerability-reporting/configure-for-a-repository)
- [Divulgação coordenada de vulnerabilidades no GitHub](https://docs.github.com/en/code-security/concepts/vulnerability-reporting-and-management/coordinated-disclosure)

## Histórico de versões

| Versão | Data | Autor | Resumo da mudança |
| --- | --- | --- | --- |
| 0.1.0 | 2026-07-21 | Mantenedores do AEK | Rascunho inicial da política de segurança. |
