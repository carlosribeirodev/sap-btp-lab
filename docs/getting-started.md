# Como utilizar os materiais

O SAP BTP Engineering Lab reúne fundamentos, exemplos e decisões arquiteturais para
aprendizagem contínua. O conteúdo está em estruturação: itens planejados ainda não
representam tutoriais executáveis ou ambientes disponíveis.

## Navegação

1. Consulte o [índice de conteúdos](content-index.md) e escolha uma categoria.
2. Confira o status do item. Um planejamento descreve uma intenção; um tutorial
   publicado deve informar o que foi efetivamente validado.
3. Leia objetivos, pré-requisitos, arquitetura, custos e limitações antes de executar.
4. Use a versão do código e as ferramentas indicadas pelo tutorial.
5. Compare o resultado com os critérios de validação e execute a limpeza prevista.

A [trilha Kyma](../tutorials/kyma/README.md) é a primeira frente planejada, sem ordem
obrigatória de implementação. Você também poderá navegar por Cloud Foundry, CAP,
Integration Suite, ABAP Cloud, Event-driven e AI/Automation.
Em [AI/Automation](../tutorials/ai-automation/README.md), os cenários também podem
ser independentes de SAP, como automação de e-mail e Google Calendar com n8n e IA.

## Primeiro laboratório disponível

O [projeto CAP + PostgreSQL no Cloud Foundry](https://github.com/carlosribeirodev/sap-cap-postgres-cloud-foundry)
possui README em inglês, guia local/cloud e licença MIT. Os materiais de gravação
são privados e o vídeo ainda não foi publicado. O código funciona como um projeto
independente; consulte suas limitações de validação antes de reproduzir.

O [catálogo de infraestrutura PostgreSQL](https://github.com/carlosribeirodev/sap-btp-infra)
é outro projeto público independente. Desenvolvedores autorizados usam clone,
branch, push e PR para solicitar uma alocação; o CI executa plano offline e 39
testes. A aplicação no BTP continua manual após revisão. O runtime e os manifests
CAP ainda precisam ser adaptados, conforme a
[tabela de compatibilidade](https://github.com/carlosribeirodev/sap-cap-postgres-cloud-foundry/blob/main/docs/infrastructure-catalog.md).
O [mapa dos repositórios](repositories.md) ajuda a escolher o guia correspondente.

## Organização dos materiais

- `docs/`: guias, índice e [template de tutorial](templates/tutorial.md).
- `tutorials/<categoria>/`: conteúdos organizados por tecnologia ou tema principal.
- `examples/`: exemplos pequenos com execução e limpeza independentes.
- Repositórios específicos: aplicações ou ferramentas com dependências e releases
  próprias; o tutorial publicará a referência correspondente quando existir.

Os materiais públicos devem funcionar sem acesso a documentos privados ou à máquina
do autor. Cada tutorial deve registrar as versões testadas e as diferenças entre
mocks, execução local e serviços gerenciados.

## Pré-requisitos por cenário

A leitura da documentação não exige conta SAP BTP nem instalação de ferramentas.
A prática pode exigir Git, Node.js ou Java, CAP CLI, Docker, kubectl, Helm ou Cloud
Foundry CLI, conforme o exemplo. Instale somente o que o tutorial validado exigir;
não há instalação automática neste repositório.

Uma aplicação CAP local ou um mock pode dispensar serviços SAP reais. Exemplos que
usarem SAP BTP devem declarar região, plano, entitlements, quotas e permissões
necessárias de forma genérica. Ter uma conta ou uma CLI não garante acesso ao runtime.

O Kyma Trial depende de solicitação e aprovação da SAP; confirme o procedimento no
[SAP Help Portal](https://help.sap.com/docs/BTP/65de2977205c403bbc107264b8eccf4b/ccb83c700e8d4bb8aa545d7307b8b08a.html).
Trial e free tier têm condições diferentes; consulte [Trial Accounts and Free Tier](https://help.sap.com/docs/btp/sap-business-technology-platform/trial-accounts-and-free-tier).
Nenhum ambiente externo é configurado por este guia.

## Configurações e dados

Use `.env.example` como referência sem segredos; quando um exemplo exigir, crie uma
cópia `.env` local e mantenha-a fora do Git. Nunca compartilhe tokens, senhas, chaves
privadas, kubeconfigs com credenciais, service keys ou bindings reais. Arquivos com
nomes inesperados também podem conter segredos: revisar o conteúdo é obrigatório.

Utilize apenas dados sintéticos, nomes genéricos e ambientes próprios de aprendizagem.
Não inclua dados de clientes, configurações corporativas ou informações internas de
infraestrutura em issues, screenshots, logs ou exemplos.

## Antes e depois da execução

Confirme o contexto e o escopo do ambiente, os recursos que serão criados e o custo
potencial. Não suponha que todo serviço é gratuito ou que escalar a zero elimina
custos do cluster e dos serviços associados. Ao terminar, siga a limpeza específica
do tutorial e confirme a remoção dos recursos do experimento.
