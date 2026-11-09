# Trilha Kyma — Planejamento inicial

Primeira trilha do SAP BTP Engineering Lab, voltada a profissionais SAP que desejam
entender Kubernetes, extensões e operação de aplicações em SAP BTP Kyma Runtime.
Todos os itens estão **planejados**. Esta página não contém instruções de deployment,
não confirma acesso a um cluster e não representa execução validada.

Os IDs identificam conteúdos e não impõem uma ordem obrigatória de implementação.
Os pré-requisitos abaixo são dependências didáticas sugeridas; os requisitos
concretos serão definidos em cada tutorial pelo [template](../../docs/templates/tutorial.md).

## Ambientes e limites do planejamento

Fundamentos poderão usar diagramas, mocks ou um ambiente local a ser avaliado.
Cenários específicos de Kyma exigirão runtime, módulos e serviços disponíveis.
Nenhum trial é presumido; o Kyma Trial depende de solicitação e aprovação da SAP,
conforme [SAP Help — Getting Started with a Trial Kyma Instance](https://help.sap.com/docs/BTP/65de2977205c403bbc107264b8eccf4b/ccb83c700e8d4bb8aa545d7307b8b08a.html).

Custos, quotas, versões, permissões, execução e limpeza serão definidos por conteúdo
antes da validação. Em particular, Scale to Zero de workloads não garante custo zero
do cluster nem dos serviços associados.

## BTP-KYMA-001

**Introdução ao Kyma para profissionais SAP**

- Categoria: Kyma / Arquitetura.
- Objetivo: explicar o papel de Kyma em extensões SAP e as responsabilidades de aplicação e plataforma.
- Conhecimentos sugeridos: visão geral de SAP BTP e aplicações web.
- Arquitetura a explorar: aplicação, runtime Kubernetes e consumo de serviços SAP BTP.
- Entrega candidata: mapa arquitetural e critérios de escolha do runtime.
- Ambiente: leitura e diagramas; demonstração prática dependerá de acesso validado.

## BTP-KYMA-002

**Kubernetes: Pods, Deployments, Services e Nodes**

- Categoria: Kyma / Kubernetes.
- Objetivo: relacionar execução de workloads, descoberta de serviços e capacidade do cluster.
- Conhecimentos sugeridos: fundamentos de containers e conteúdo introdutório da trilha.
- Arquitetura a explorar: Deployment gerenciando Pods, Service e distribuição entre Nodes.
- Entrega candidata: workload mínimo com observação de estado e conectividade.
- Ambiente: cluster local ou Kyma, a selecionar; manifests e versões serão validados.

## BTP-KYMA-003

**Publicação de aplicações SAP CAP**

- Categoria: Kyma / CAP.
- Objetivo: entender a passagem de uma aplicação CAP local para uma execução containerizada em Kyma.
- Conhecimentos sugeridos: CAP básico, containers e recursos Kubernetes fundamentais.
- Arquitetura a explorar: aplicação, imagem, registry, configuração e persistência do cenário.
- Entrega candidata: aplicação sintética com build reproduzível, probes e validação de API.
- Ambiente: desenvolvimento local e posterior Kyma autorizado; banco e serviços a definir.

## BTP-KYMA-004

**API Gateway e Istio**

- Categoria: Kyma / APIs.
- Objetivo: explicar roteamento, exposição de APIs, service mesh e controle de acesso.
- Conhecimentos sugeridos: Services, HTTP, TLS e noções de autenticação.
- Arquitetura a explorar: cliente, API Gateway, malha Istio e workload.
- Entrega candidata: API exposta com estratégia de acesso explícita e testes de autorização.
- Ambiente: Kyma com módulos necessários; usar a versão de APIRule suportada no ambiente.

A documentação atual informa a dependência do API Gateway em relação ao Istio.
Revalidar esses requisitos e a API antes de implementar: [API Gateway Module](https://kyma-project.io/external-content/api-gateway/docs/user/README.html).

## BTP-KYMA-005

**Escalabilidade e Scale to Zero**

- Categoria: Kyma / Scaling.
- Objetivo: comparar escalabilidade por métricas, ativação de workloads e impacto de cold starts.
- Conhecimentos sugeridos: Deployments, requests/limits, métricas e comportamento da aplicação.
- Arquitetura a explorar: workload, mecanismo de scaling e origem de tráfego ou eventos.
- Entrega candidata: experimento controlado de carga e ociosidade, com latência e limitações registradas.
- Ambiente: recursos e mecanismo a confirmar; não assumir equivalência entre HPA e ativação a partir de zero.

Avaliar mecanismos disponíveis e compatíveis com o cenário, incluindo KEDA e seu
HTTP Add-on quando aplicável. Referência de investigação: [KEDA HTTP Add-on](https://kyma-project.io/external-content/keda-manager/docs/user/07-10-http-add-on).
Não atribuir suporte automático a zero a qualquer aplicação CAP ou Deployment.

## BTP-KYMA-006

**SAP BTP Operator e Service Bindings**

- Categoria: Kyma / Serviços BTP.
- Objetivo: relacionar declaração de serviços BTP, bindings e consumo seguro pela aplicação.
- Conhecimentos sugeridos: recursos Kubernetes, Secrets e noções de planos e entitlements.
- Arquitetura a explorar: recurso declarativo, operador, serviço BTP e aplicação consumidora.
- Entrega candidata: fluxo de binding com parâmetros genéricos e tratamento seguro de credenciais.
- Ambiente: Kyma e serviço/plano autorizados; disponibilidade e custo ainda não avaliados.

## BTP-KYMA-007

**Eventing e integração orientada a eventos**

- Categoria: Kyma / Event-driven.
- Objetivo: demonstrar publicação e consumo de eventos, falhas, retries e idempotência.
- Conhecimentos sugeridos: APIs, mensageria e execução de workloads.
- Arquitetura a explorar: produtor, infraestrutura de eventos e consumidor com contrato explícito.
- Entrega candidata: evento sintético de negócio com evidências de entrega e tratamento de duplicatas.
- Ambiente: backend e serviços a definir; distinguir Kyma Eventing, SAP Event Mesh e ofertas de Integration Suite.

## BTP-KYMA-008

**GitHub Actions, Helm e GitOps**

- Categoria: Kyma / DevOps.
- Objetivo: explicar build, entrega de artefatos e reconciliação declarativa.
- Conhecimentos sugeridos: Git, imagens, Kubernetes e configuração declarativa.
- Arquitetura a explorar: repositório de código, pipeline, registry, chart e reconciliador GitOps.
- Entrega candidata: desenho de pipeline e exemplo com permissões mínimas e versões fixadas.
- Ambiente: contas, registry e controlador a definir; nenhuma automação ativa nesta etapa.

## BTP-KYMA-009

**Observabilidade e troubleshooting**

- Categoria: Kyma / Operação.
- Objetivo: investigar comportamento e falhas com logs, métricas, traces e eventos Kubernetes.
- Conhecimentos sugeridos: workloads, rede e critérios de disponibilidade.
- Arquitetura a explorar: aplicação instrumentada e fontes de telemetria disponíveis.
- Entrega candidata: roteiro de diagnóstico de falhas sintéticas e evidências sanitizadas.
- Ambiente: ferramentas e retenção a selecionar; dados internos e credenciais não entram nos exemplos.

## BTP-KYMA-010

**Comparação arquitetural entre Kyma e Cloud Foundry**

- Categoria: Kyma / Cloud Foundry.
- Objetivo: justificar escolhas por requisitos de aplicação, operação, equipe e custos.
- Conhecimentos sugeridos: fundamentos dos dois runtimes e comportamento de aplicações CAP.
- Arquitetura a explorar: duas formas de executar um cenário equivalente com responsabilidades explícitas.
- Entrega candidata: matriz de decisão e comparação de configuração, entrega, escala e observabilidade.
- Ambiente: análise documental inicialmente; medições exigirão ambientes equivalentes e autorizados.

## Próxima ação editorial

Selecionar um conteúdo, definir resultado verificável e criar a pasta do tutorial
com o template. Só depois de confirmar ferramentas, ambiente, permissões e custos,
validar execução e limpeza. Atualizar o [índice](../../docs/content-index.md) com o
status real, a referência do código e o vídeo quando publicado.

## Referências de partida

Fontes primárias consultadas em 2026-11-08, a revalidar antes de implementar:

- [SAP Help — Trial Kyma](https://help.sap.com/docs/BTP/65de2977205c403bbc107264b8eccf4b/ccb83c700e8d4bb8aa545d7307b8b08a.html).
- [CAP — Deploy to Kyma](https://cap.cloud.sap/docs/guides/deploy/to-kyma).
- [Kyma — API Gateway Module](https://kyma-project.io/external-content/api-gateway/docs/user/README.html).
- [Kyma — KEDA HTTP Add-on](https://kyma-project.io/external-content/keda-manager/docs/user/07-10-http-add-on).
