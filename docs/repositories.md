# Repositórios e estado das entregas

Os exemplos educacionais são publicados em projetos independentes da organização
[carlosribeirodev](https://github.com/carlosribeirodev). Este portal reúne os links;
seu próprio checkout permanece local e sem remote configurado.

| Projeto público | Fonte do conteúdo | Estado |
| --- | --- | --- |
| [sap-cap-postgres-cloud-foundry](https://github.com/carlosribeirodev/sap-cap-postgres-cloud-foundry) | Código Requests/Assets, modelo CAP, UI e reprodução independente. | Código e guias publicados; deploy anterior registrado como histórico. |
| [sap-btp-infra](https://github.com/carlosribeirodev/sap-btp-infra) | Catálogo ativo, políticas, provisionador PostgreSQL e CI. | Solicitação por branch/PR, 39 testes e main protegida; aplicação BTP manual. |

Ambos têm licença MIT. A licença deste portal será definida antes de sua publicação.
Slides, PowerPoint e roteiros de gravação não fazem parte dos repositórios públicos.

## Solicitar PostgreSQL

O desenvolvedor com Write no repo de infraestrutura cria uma branch, adiciona o
pedido JSON e abre uma PR. Fork é opcional para a equipe autorizada. O CI valida
catálogo e testes sem credenciais BTP; a plataforma revisa antes do merge.
Seguir o [guia do solicitante](https://github.com/carlosribeirodev/sap-btp-infra/blob/main/CONTRIBUTING.md).

O merge executa somente CI. Um operador autenticado aplica o catálogo revisado.
Identidade técnica e workflow de entrega automática permanecem pendentes. Os
controles de CI e de integridade da main também se aplicam aos administradores.
Somente admins podem dispensar revisão no merge de uma PR, inclusive própria;
o GitHub não permite registrar aprovação formal pelo próprio autor. Não admins
continuam exigindo aprovação de CODEOWNER.

## Executar os apps CAP

O projeto CAP possui uma reprodução local e uma receita cloud independente, com
nomes e namespaces anteriores ao catálogo. O runtime/manifests ainda precisam ser
adaptados ao novo provisionamento. A
[tabela de compatibilidade](https://github.com/carlosribeirodev/sap-cap-postgres-cloud-foundry/blob/main/docs/infrastructure-catalog.md)
documenta essa fronteira. O CI do provisionador não comprova que uma API está no ar.

Os resultados do deploy anterior permanecem como evidência histórica. Para uma
reprodução própria, conferir pré-requisitos, destino, recursos e limpeza no guia
correspondente. Não aplicar scripts antigos de provisão, rotação ou limpeza aos
recursos gerenciados pelo catálogo.
