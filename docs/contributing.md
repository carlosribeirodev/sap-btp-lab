# Diretrizes de contribuição

As contribuições serão organizadas conforme o projeto amadurecer. Este portal
está publicado em [carlosribeirodev/sap-btp-lab](https://github.com/carlosribeirodev/sap-btp-lab)
com licença MIT; canais de discussão ainda serão definidos pelo mantenedor.

Os projetos públicos CAP e infraestrutura também têm remotos próprios e licença MIT;
consultar o [mapa dos repositórios](repositories.md).
Para solicitar PostgreSQL, usar o
[guia de contribuição da infraestrutura](https://github.com/carlosribeirodev/sap-btp-infra/blob/main/CONTRIBUTING.md).

## Propostas e conteúdo

Quando o repositório remoto estiver disponível, descreva a proposta em uma issue ou
pull request com problema, público-alvo, objetivo e tecnologia. Use português brasileiro
na documentação e preserve nomes técnicos em inglês. Não publique dados pessoais ou
corporativos para explicar um problema.

Novos tutoriais seguem o [template](templates/tutorial.md), recebem um ID único e
entram no [índice](content-index.md). Novas categorias podem ser adicionadas sem
renomear as existentes. Alterações em tutoriais publicados devem explicar o impacto
sobre versões, custos, execução e limpeza.

## Critérios de revisão

- Objetivo verificável, arquitetura e pré-requisitos claros.
- Passos reproduzíveis com resultados esperados e versões efetivamente testadas.
- Dados sintéticos e configuração de exemplo sem credenciais.
- Código local ou repositório correspondente com referência de versão.
- Limpeza com escopo explícito e verificação do resultado.
- Custos, quotas, limitações, disponibilidade e diferenças dos mocks documentados.
- Fontes primárias para instruções dependentes de versão ou serviço.
- Links reais de vídeo e canais somente quando estiverem disponíveis.

Não acrescente automação que faça deployment, crie serviços, exponha credenciais ou
execute mudanças em contas externas apenas para validar documentação. Qualquer
execução deve ter ambiente, escopo e autorização apropriados.

## Segurança e propriedade intelectual

Nunca inclua senhas, tokens, chaves privadas, kubeconfigs reais, service keys ou
bindings com credenciais. Revise também logs, arquivos gerados, imagens e diffs;
`.gitignore` não substitui essa revisão. Não publique dados de clientes, código de
projetos corporativos ou material sobre o qual você não tenha direito de contribuição.

Se suspeitar de uma exposição, não reproduza o segredo em issue pública. Um canal
privado de contato será definido antes da abertura das contribuições. Use dados
fictícios para demonstrar problemas.

Este portal usa a [licença MIT](../LICENSE). Uma política de contribuição e uso
mais detalhada poderá ser adicionada conforme o projeto evoluir.
