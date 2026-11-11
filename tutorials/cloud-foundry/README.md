# Trilha Cloud Foundry — Planejamento inicial

Trilha para construir, entregar e operar aplicações empresariais no SAP BTP Cloud
Foundry. O objetivo é conectar desenvolvimento CAP, serviços BTP, segurança,
integração e operação por meio de demonstrações reproduzíveis.

BTP-CF-006 já possui código/guia publicados e execução técnica histórica registrada.
BTP-CF-010 já conta com o CI público do catálogo; entrega automática e MTA seguem
planejados. Os outros conteúdos continuam planejados como tutoriais próprios. Os IDs não impõem
uma ordem obrigatória.
Os tutoriais executáveis seguirão o [template](../../docs/templates/tutorial.md).

## Projeto de referência

Uma **Central de Solicitações** em SAP CAP, inicialmente com dados sintéticos:
criar, consultar e atualizar solicitações, aplicar perfis de acesso e consumir
uma API mock. A aplicação poderá ganhar persistência e processamento assíncrono
conforme o conteúdo. UI e integrações SAP reais serão extensões específicas.

Usar o mesmo domínio facilita comparações entre runtimes e demonstra a evolução
de uma aplicação. Cada tutorial terá uma tag/commit ou exemplo autocontido com
seu estado inicial, para que não seja necessário executar toda a série antes.
A primeira implementação usa CAP Node.js e PostgreSQL. O código público está em
[sap-cap-postgres-cloud-foundry](https://github.com/carlosribeirodev/sap-cap-postgres-cloud-foundry).
O vídeo e o artigo dedicado continuam em preparação.

## BTP-CF-001

**Cloud Foundry no SAP BTP: subaccount, org, spaces e quotas.**

- Objetivo: entender organização, responsabilidades, acesso e limites do ambiente.
- Demonstração candidata: mapa do subaccount à aplicação, org/spaces e escopo de papéis.
- Explorar entitlements e quotas, separando papéis da plataforma de autorização da aplicação.
- Distinguir o escopo das CLIs `btp` e `cf`; a presença de uma CLI não confirma acesso.
- Pode começar por diagramas; demonstração de cockpit/CLI depende de conta disponível.

## BTP-CF-002

**Do código à URL: buildpacks, rotas e ciclo de vida.**

- Objetivo: acompanhar a publicação e entender os artefatos gerados no runtime.
- Demonstração candidata: API mínima, `manifest.yml`, buildpack, staging e rota HTTP.
- Explorar diferenças entre restart, restage e nova publicação, além de porta e health check.
- Demonstrar limites do disco efêmero com dados descartáveis; ele não será persistência da aplicação.
- A primeira publicação pode usar o fluxo de buildpack a partir de código-fonte.

## BTP-CF-003

**Publicação de aplicações CAP com MTA.**

- Objetivo: entender como empacotar e entregar uma aplicação com módulos e recursos.
- Demonstração candidata: Central de Solicitações e inspeção do descritor `mta.yaml`.
- Distinguir `manifest.yml`, descritor MTA e artefato MTAR; identificar Cloud MTA Build
  Tool e plugin MultiApps entre os requisitos a verificar para o fluxo escolhido.
- Começar com dependências mínimas e introduzir banco/autenticação nos respectivos
  exemplos. Qualquer versão sem persistência deve explicar a perda de dados ao reiniciar.

O guia oficial de [CAP para Cloud Foundry](https://cap.cloud.sap/docs/guides/deploy/to-cf)
é referência para validar o empacotamento e a configuração escolhidos.

## BTP-CF-004

**Serviços, bindings e configuração segura.**

- Objetivo: relacionar instância de serviço, binding e configuração consumida pela aplicação.
- Demonstração candidata: ligação a um serviço autorizado, com alternativa mock/local explicada.
- Distinguir serviços gerenciados, user-provided services, bindings e service keys.
- Inspecionar a estrutura necessária à aplicação sem imprimir credenciais em logs,
  terminal gravado, screenshots ou arquivos versionados; cobrir o papel de `VCAP_SERVICES`.

## BTP-CF-005

**Segurança: JWT, XSUAA e autorização de aplicações.**

- Objetivo: separar autenticação, confiança de identidade e autorização de negócio.
- Demonstração candidata: perfis de leitura e operação na Central de Solicitações,
  incluindo chamadas permitidas e negadas.
- Explorar JWT, scopes, roles e role collections, contextualizando IAS e trust.
- Explicar o papel de um AppRouter quando o cenário utilizar acesso de usuário via navegador.
- Serviço/plano e padrão de autenticação serão escolhidos e testados antes da implementação.

## BTP-CF-006

**CAP com PostgreSQL no Cloud Foundry: do modelo ao login.**

- Status: código e guia publicados; vídeo em preparação.
- Código reproduzível: [commit do exemplo completo](https://github.com/carlosribeirodev/sap-cap-postgres-cloud-foundry/tree/02a84124891031fc2d24c6703324d32e5774b883).
- Guia: [README em inglês](https://github.com/carlosribeirodev/sap-cap-postgres-cloud-foundry#readme) e
  [procedimento Cloud Foundry](https://github.com/carlosribeirodev/sap-cap-postgres-cloud-foundry/blob/main/cloud/README.md).
- Escopo: instância PostgreSQL compartilhada, bancos/schemas separados, deployer
  CAP, runtime restrito, Credential Store, XSUAA e interface HTML/CSS/JavaScript com AppRouter.
- Evidências: CRUD, isolamento SQL, 401/403 e testes de papéis CAP com identidades
  simuladas; limites registrados em [VALIDATION.md](https://github.com/carlosribeirodev/sap-cap-postgres-cloud-foundry/blob/main/VALIDATION.md).
- Slides, PowerPoint e roteiros de gravação são mantidos no repositório privado.
- As APIs e seus AppRouters foram validados antes da reinicialização do ambiente.
  A nova infraestrutura usa o [catálogo público](https://github.com/carlosribeirodev/sap-btp-infra);
  os apps ainda precisam de adaptação e nova entrega. A
  [compatibilidade de nomes](https://github.com/carlosribeirodev/sap-cap-postgres-cloud-foundry/blob/main/docs/infrastructure-catalog.md)
  está documentada. O bloqueio cruzado anterior permanece como evidência histórica.
- HANA/HDI, evolução de modelo e MTA permanecem extensões futuras; não foram
  implementados apenas por constarem no planejamento original.

## BTP-CF-007

**Destination Service e Connectivity na prática.**

- Objetivo: consumir uma API externa sem fixar destinos ou credenciais no código.
- Demonstração candidata: API de referência mock consumida pela aplicação CAP.
- Separar configuração de Destination, autenticação e conectividade de rede.
- Acesso on-premise com Connectivity e Cloud Connector será uma extensão isolada,
  com ambiente sintético e autorização própria; não reutilizar redes corporativas.
- Uma integração com sistema SAP real pode vir depois do exemplo independente com mock.

## BTP-CF-008

**Observabilidade e troubleshooting.**

- Objetivo: diagnosticar falhas usando evidências de aplicação e plataforma.
- Demonstração candidata: erros sintéticos de staging, porta, configuração, rota,
  inicialização, health check e memória, com procedimentos de investigação.
- Explorar logs, eventos, estado e métricas disponíveis; sanitizar toda evidência.
- Cobrir os efeitos de restart/restage e como verificar a recuperação da aplicação.

## BTP-CF-009

**Escalabilidade, quotas e custos.**

- Objetivo: relacionar instâncias, memória, comportamento stateless e limites de consumo.
- Demonstração candidata: escala manual e observação da distribuição de requisições.
- Avaliar Application Autoscaler e suas políticas somente se serviço/plano estiverem disponíveis.
- Medir o cenário e registrar os limites reais; não prometer ativação automática a
  partir de zero ou equivalência com mecanismos de scaling usados em Kyma.
- Dimensionamento e consumo financeiro precisam de análise própria, além da quota técnica.

## BTP-CF-010

**GitHub Actions, MTA e estratégias de deployment.**

- Objetivo: planejar uma entrega reproduzível e entender atualização e retorno de versão.
- Demonstração candidata: testes, build do artefato, publicação em ambiente de teste e verificação.
- Distinguir deployment via MTA do fluxo `cf push`; avaliar rolling e blue-green
  conforme as ferramentas e capacidades efetivamente disponíveis.
- Considerar capacidade simultânea para versões antiga/nova, health checks e compatibilidade
  do esquema de dados. Rollback de código não desfaz automaticamente uma migração de banco.
- Já implementado: [catálogo e CI público](https://github.com/carlosribeirodev/sap-btp-infra),
  com plano offline, 39 testes, branch/PR e main protegida por CI e CODEOWNER.
- O merge executa somente CI. A aplicação do catálogo é manual; identidade técnica,
  workflow de entrega, adaptação CAP e estratégias de deployment seguem pendentes.
- [Guia para solicitar PostgreSQL](https://github.com/carlosribeirodev/sap-btp-infra/blob/main/CONTRIBUTING.md).

Não há garantia de indisponibilidade zero em qualquer mudança. A comparação de
estratégias partirá da documentação de [blue-green](https://docs.cloudfoundry.org/devguide/deploy-apps/blue-green.html)
e das limitações do fluxo de deployment selecionado.

## BTP-CF-011

**Workers, tasks e processamento assíncrono.**

- Objetivo: separar atendimento HTTP, trabalho contínuo e execução pontual.
- Demonstração candidata: processar uma solicitação em segundo plano, com rastreamento
  de status, retries e idempotência.
- Distinguir worker de longa duração, task e mecanismo de agendamento.
- Mensageria pode usar mock inicialmente; SAP Event Mesh, ofertas de Integration Suite
  e Job Scheduling serão avaliados conforme o cenário e disponibilidade dos planos.
- Não depender de um processo HTTP manter estado em memória para garantir processamento.

## BTP-CF-012

**AppRouter, HTML5 e SAP Build Work Zone.**

- Objetivo: compreender opções para entregar uma interface e integrá-la à API CAP.
- Demonstração candidata: uma UI mínima para solicitações e seus fluxos de acesso.
- Distinguir responsabilidades de AppRouter, HTML5 Application Repository e Work Zone.
- Comparar opções de AppRouter standalone/managed quando aplicáveis; nem todo exemplo
  precisa de todos esses componentes.
- A UI pode constituir outro conteúdo ou repositório; não torna Work Zone pré-requisito da trilha inteira.

## Ligação com Kyma e próximos desdobramentos

A comparação dos runtimes terá uma fonte canônica: [BTP-KYMA-010](../kyma/README.md#btp-kyma-010).
A mesma aplicação poderá apoiar a análise de empacotamento, configuração, segurança,
serviços, rede, escala, observabilidade e responsabilidades operacionais.
Não criar uma segunda cópia do mesmo tutorial com outro ID.

Depois dos fundamentos, avaliar SaaS multitenant, CAP Java, integração com Integration
Suite e extensões mais completas. Esses temas não entram como requisitos iniciais.

## Ordem sugerida e critérios de execução

Começar por **fundamentos → primeira API → CAP/MTA → bindings**. Segurança e
persistência vêm em seguida, ajustando conforme os serviços acessíveis. O restante
evolui segundo o objetivo editorial e os pré-requisitos do exemplo escolhido.

Antes de qualquer laboratório, verificar conta, região, runtime, permissões,
entitlements, quotas, serviços, planos e custos. Trial, free tier e planos pagos não
são equivalentes. Não presumir acesso a HANA Cloud, PostgreSQL, XSUAA, Destination,
Autoscaler, Event Mesh ou Work Zone apenas por ter Cloud Foundry disponível.

Nos itens ainda planejados, versões, execução, validação, custos e limpeza serão
documentados quando houver implementação. Para CAP e catálogo já publicados,
seguir seus guias e limites atuais. O planejamento da trilha não autoriza criar ou
limpar recursos de um ambiente existente.

## Referências de partida

Fontes primárias consultadas em 2026-11-08; revalidar antes de implementar:

- [SAP Help — Cloud Foundry Trial](https://help.sap.com/docs/btp/sap-business-technology-platform/getting-started-with-trial-account-in-cloud-foundry-environment).
- [CAP — Deploy to Cloud Foundry](https://cap.cloud.sap/docs/guides/deploy/to-cf).
- [CAP — Authentication](https://cap.cloud.sap/docs/guides/security/authentication).
- [CAP — PostgreSQL](https://cap.cloud.sap/docs/guides/databases/postgres).
- [Cloud Foundry — Pushing apps](https://docs.cloudfoundry.org/devguide/deploy-apps/deploy-app.html).
- [Cloud Foundry — Troubleshooting](https://docs.cloudfoundry.org/devguide/deploy-apps/troubleshoot-app-health.html).
- [Cloud Foundry — Blue-green deployment](https://docs.cloudfoundry.org/devguide/deploy-apps/blue-green.html).
- [Cloud Foundry — Running tasks](https://docs.cloudfoundry.org/devguide/using-tasks.html).
- [SAP Help — Application Autoscaler](https://help.sap.com/docs/application-autoscaler/application-autoscaler/45341f37cf6e4738a4b7cd20f18350de.html).

Voltar ao [índice de conteúdos](../../docs/content-index.md).
