# Organização dos tutoriais

Os tutoriais são agrupados por categoria principal. As pastas iniciais são `kyma/`,
`cloud-foundry/`, `cap/`, `integration-suite/`, `abap-cloud/`, `event-driven/` e
`ai-automation/`. Kyma, Cloud Foundry e AI/Automation possuem planejamento nesta etapa.
AI/Automation também inclui exemplos independentes de SAP, como n8n, agentes de IA
e automações de produtividade. Não é necessário introduzir uma dependência SAP para
um assunto de tecnologia participar dessa trilha.

## Modelo e identidade

Use o [template de tutorial](../docs/templates/tutorial.md). Reserve um ID estável no
[índice](../docs/content-index.md), no formato `BTP-<CATEGORIA>-<NNN>`, e utilize uma
pasta como `<nnn>-<slug>/README.md` dentro da categoria. Os IDs `BTP-KYMA-001` a
`BTP-KYMA-010` já estão reservados pelo planejamento; a numeração não impõe sequência.

Cada tutorial terá identificação, tecnologia, objetivo, pré-requisitos, arquitetura,
execução, código ou referência de repositório, limpeza, custos, limitações e vídeo
quando publicado. Também registrará versões, validação e dados sintéticos utilizados.
Artigo, vídeo e código relacionados mantêm a referência ao mesmo ID.

## Evolução das categorias

Para um novo tema, adicione `tutorials/<categoria>/` e uma entrada no índice.
Não mova materiais existentes apenas para introduzir uma nova tecnologia. Temas
transversais usam tags e links; mantenha uma fonte canônica de cada tutorial.

Exemplos pequenos podem ficar em `examples/<nome>/`. Aplicações com ciclo próprio
terão repositórios independentes e referências a tags ou commits. Nenhum tutorial
público pode depender da configuração privada do autor.
