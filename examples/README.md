# Exemplos reproduzíveis

Este diretório está reservado para exemplos pequenos e independentes. Os exemplos
implementados têm repositórios próprios:

| Projeto | Conteúdo | Estado |
| --- | --- | --- |
| [CAP + PostgreSQL](https://github.com/carlosribeirodev/sap-cap-postgres-cloud-foundry) | Requests/Assets, reprodução local e receita cloud anterior. | Código/guia publicados; integração com catálogo pendente. |
| [Infraestrutura BTP](https://github.com/carlosribeirodev/sap-btp-infra) | Catálogo PostgreSQL, provisionador e CI por PR. | 39 testes e main protegida; aplicação BTP manual. |

O [mapa dos repositórios](../docs/repositories.md) diferencia a reprodução CAP
independente do fluxo novo de pedidos. Nenhum exemplo precisa de checkout privado.

Cada exemplo deverá incluir README com finalidade e ID do tutorial relacionado,
arquitetura, pré-requisitos e versões testadas, execução, validação, limpeza, custos
e limitações. Fornecer `.env.example` sem credenciais, dados sintéticos e lockfiles
quando a tecnologia utilizar dependências versionadas.

O exemplo deve funcionar a partir de um checkout isolado, sem configurações privadas
do autor e sem executar outro exemplo antes. Quando houver dependência externa,
declará-la e oferecer mock quando isso fizer sentido, explicando as diferenças.

Aplicações maiores, ferramentas ou projetos com releases próprios ficarão em
repositórios independentes. O [índice](../docs/content-index.md) e o tutorial apontarão
para uma tag ou commit reproduzível quando esses repositórios forem publicados.
