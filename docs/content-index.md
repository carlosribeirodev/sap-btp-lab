# Índice de conteúdos e vídeos

O índice reúne planejamento e referências publicadas. O laboratório BTP-CF-006
já tem código e guia públicos. O CI do catálogo PostgreSQL também foi publicado
como parte de BTP-CF-010; a entrega automática permanece planejada. Materiais de
gravação ficam privados e nenhum vídeo foi publicado nesta etapa.

## Primeira trilha — Kyma

| ID | Título | Categoria | Status | Planejamento | Código | Vídeo |
| --- | --- | --- | --- | --- | --- | --- |
| BTP-KYMA-001 | Introdução ao Kyma para profissionais SAP | Kyma / Arquitetura | Planejado | [Trilha](../tutorials/kyma/README.md#btp-kyma-001) | A definir | A publicar |
| BTP-KYMA-002 | Kubernetes: Pods, Deployments, Services e Nodes | Kyma / Kubernetes | Planejado | [Trilha](../tutorials/kyma/README.md#btp-kyma-002) | A definir | A publicar |
| BTP-KYMA-003 | Publicação de aplicações SAP CAP | Kyma / CAP | Planejado | [Trilha](../tutorials/kyma/README.md#btp-kyma-003) | A definir | A publicar |
| BTP-KYMA-004 | API Gateway e Istio | Kyma / APIs | Planejado | [Trilha](../tutorials/kyma/README.md#btp-kyma-004) | A definir | A publicar |
| BTP-KYMA-005 | Escalabilidade e Scale to Zero | Kyma / Scaling | Planejado | [Trilha](../tutorials/kyma/README.md#btp-kyma-005) | A definir | A publicar |
| BTP-KYMA-006 | SAP BTP Operator e Service Bindings | Kyma / Serviços BTP | Planejado | [Trilha](../tutorials/kyma/README.md#btp-kyma-006) | A definir | A publicar |
| BTP-KYMA-007 | Eventing e integração orientada a eventos | Kyma / Event-driven | Planejado | [Trilha](../tutorials/kyma/README.md#btp-kyma-007) | A definir | A publicar |
| BTP-KYMA-008 | GitHub Actions, Helm e GitOps | Kyma / DevOps | Planejado | [Trilha](../tutorials/kyma/README.md#btp-kyma-008) | A definir | A publicar |
| BTP-KYMA-009 | Observabilidade e troubleshooting | Kyma / Operação | Planejado | [Trilha](../tutorials/kyma/README.md#btp-kyma-009) | A definir | A publicar |
| BTP-KYMA-010 | Comparação arquitetural entre Kyma e Cloud Foundry | Kyma / Cloud Foundry | Planejado | [Trilha](../tutorials/kyma/README.md#btp-kyma-010) | A definir | A publicar |

A numeração identifica conteúdos; não impõe sequência obrigatória de implementação.
Pré-requisitos didáticos serão indicados em cada tutorial.

## Cloud Foundry — Aplicações empresariais SAP

Planejamento baseado em uma aplicação CAP de Central de Solicitações, evoluindo
da primeira publicação à integração e operação. BTP-CF-006 já possui implementação
e evidências técnicas da implantação anterior. O ambiente foi reinicializado para
o catálogo; a integração e a nova entrega CAP permanecem pendentes. O
[mapa dos repositórios](repositories.md) distingue essas etapas.

| ID | Título | Categoria | Status | Planejamento | Código | Vídeo |
| --- | --- | --- | --- | --- | --- | --- |
| BTP-CF-001 | Cloud Foundry no SAP BTP: subaccount, org, spaces e quotas | Cloud Foundry / Fundamentos | Planejado | [Trilha](../tutorials/cloud-foundry/README.md#btp-cf-001) | A definir | A publicar |
| BTP-CF-002 | Do código à URL: buildpacks, rotas e ciclo de vida | Cloud Foundry / Runtime | Planejado | [Trilha](../tutorials/cloud-foundry/README.md#btp-cf-002) | A definir | A publicar |
| BTP-CF-003 | Publicação de aplicações CAP com MTA | Cloud Foundry / CAP | Planejado | [Trilha](../tutorials/cloud-foundry/README.md#btp-cf-003) | A definir | A publicar |
| BTP-CF-004 | Serviços, bindings e configuração segura | Cloud Foundry / Serviços BTP | Planejado | [Trilha](../tutorials/cloud-foundry/README.md#btp-cf-004) | A definir | A publicar |
| BTP-CF-005 | Segurança: JWT, XSUAA e autorização de aplicações | Cloud Foundry / Security | Planejado | [Trilha](../tutorials/cloud-foundry/README.md#btp-cf-005) | A definir | A publicar |
| BTP-CF-006 | CAP com PostgreSQL no Cloud Foundry | Cloud Foundry / Dados | Publicado (código/guia) | [Trilha](../tutorials/cloud-foundry/README.md#btp-cf-006) | [Código](https://github.com/carlosribeirodev/sap-cap-postgres-cloud-foundry/tree/02a84124891031fc2d24c6703324d32e5774b883) | Em preparação |
| BTP-CF-007 | Destination Service e Connectivity na prática | Cloud Foundry / Integração | Planejado | [Trilha](../tutorials/cloud-foundry/README.md#btp-cf-007) | A definir | A publicar |
| BTP-CF-008 | Observabilidade e troubleshooting | Cloud Foundry / Operação | Planejado | [Trilha](../tutorials/cloud-foundry/README.md#btp-cf-008) | A definir | A publicar |
| BTP-CF-009 | Escalabilidade, quotas e custos | Cloud Foundry / Scaling | Planejado | [Trilha](../tutorials/cloud-foundry/README.md#btp-cf-009) | A definir | A publicar |
| BTP-CF-010 | GitHub Actions, MTA e estratégias de deployment | Cloud Foundry / DevOps | CI publicado; CD planejado | [Trilha](../tutorials/cloud-foundry/README.md#btp-cf-010) | [Infraestrutura](https://github.com/carlosribeirodev/sap-btp-infra/tree/7bb4fe170f9c998f95399069bd67fbb4d09c4c0c) | A publicar |
| BTP-CF-011 | Workers, tasks e processamento assíncrono | Cloud Foundry / Event-driven | Planejado | [Trilha](../tutorials/cloud-foundry/README.md#btp-cf-011) | A definir | A publicar |
| BTP-CF-012 | AppRouter, HTML5 e SAP Build Work Zone | Cloud Foundry / UI | Planejado | [Trilha](../tutorials/cloud-foundry/README.md#btp-cf-012) | A definir | A publicar |

A comparação com Kyma mantém a referência canônica `BTP-KYMA-010` na trilha Kyma;
o mesmo conteúdo pode ser encontrado pelas duas trilhas, sem duplicar seu ID.

## AI/Automation — Tecnologia com ou sem SAP

Esta trilha inclui automações independentes de SAP. O prefixo `BTP` permanece como
convenção de identificação do laboratório; não implica dependência técnica de SAP.

| ID | Título | Categoria | Status | Planejamento | Código | Vídeo |
| --- | --- | --- | --- | --- | --- | --- |
| BTP-AUTO-001 | Do e-mail à agenda: n8n e IA para compromissos e vencimentos | AI/Automation / n8n | Pausado | [Trilha](../tutorials/ai-automation/README.md#btp-auto-001) | A definir | A publicar |

## Próximas categorias

| Categoria | Temas previstos | Situação |
| --- | --- | --- |
| Cloud Foundry | Aplicações CAP, serviços, integração e operação. | BTP-CF-006 publicado; BTP-CF-010 com CI do catálogo, entrega pendente. |
| CAP | Modelagem, desenvolvimento e persistência. | Backlog sem conteúdos publicados. |
| Integration Suite | Cloud Integration, API Management e Event Mesh. | Backlog sem conteúdos publicados. |
| ABAP Cloud | RAP, serviços e extensões. | Backlog sem conteúdos publicados. |
| Event-driven | Contratos, integração, retries e idempotência. | Backlog sem conteúdos publicados. |
| AI/Automation | n8n, agentes de IA, APIs e automações com ou sem SAP. | Primeiro cenário pausado; sem tutorial publicado. |

SAP HANA Cloud, PostgreSQL, SAP Build, SAP Build Work Zone, identidade, segurança,
Connectivity e Destination Service poderão receber categorias próprias ou aparecer
como temas transversais. Novas categorias não exigem reorganização das existentes.

## Convenções de publicação

- ID estável: `BTP-<CATEGORIA>-<NNN>`, único no laboratório e nunca reutilizado.
- Status: **Planejado**, **Em elaboração**, **Validado** e **Publicado**. Validado exige
  execução registrada; Publicado exige revisão e disponibilização do material.
- **Pausado** registra decisão de suspender um cenário sem descartar seu planejamento.
- Um tutorial publicado pode ter vídeo pendente; texto, código e vídeo têm links
  próprios, atualizados conforme a disponibilidade real.
- Ao criar material, inserir data, versões testadas e referência de código por tag ou
  commit. Artigos e vídeos mantêm o mesmo ID do conteúdo correspondente.
