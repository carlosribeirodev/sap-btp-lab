# AI/Automation — Tecnologia com ou sem SAP

Trilha para explorar n8n, agentes de IA, APIs e automações de produtividade. Os
conteúdos podem funcionar sem SAP; conexões com SAP serão exploradas quando fizerem
sentido para o problema. O workspace e a estratégia de repositórios continuam iguais.

## BTP-AUTO-001

**Do e-mail à agenda: n8n e IA para compromissos e vencimentos.**

- Categoria: AI/Automation / n8n.
- Status: pausado por decisão do proprietário em 2026-11-09. Há protótipo privado
  sanitizado; não há tutorial público nem execução integral com credenciais reais.
- Dependência de SAP: nenhuma.
- Público-alvo: pessoas interessadas em automação, integrações e IA aplicada.
- Código público: não disponibilizado; o export permanece na operação privada.
- Vídeo: a publicar; nenhum link disponível.

O planejamento abaixo fica preservado para eventual retomada; não é uma instrução
para ativar o workflow. Esta atualização não consultou nem alterou a instância n8n.

### Objetivo de aprendizagem

Construir uma automação que interprete e-mails, identifique compromissos confirmados
ou vencimentos e crie ou atualize eventos no Google Calendar. Aprender a combinar
interpretação por IA com validação, correlação de eventos e controle de duplicação.

Exemplos inteiramente sintéticos: consulta médica confirmada, horário no barbeiro,
reagendamento e vencimento de uma conta. Não é necessário usar mensagens pessoais
para demonstrar o cenário.

### Pré-requisitos a definir

- Instância n8n e versão efetivamente testada, sem presumir uma instalação disponível.
- Origem de e-mail: Gmail, Outlook ou IMAP, a escolher no primeiro exercício.
- Modelo/provedor de IA com suporte à extração estruturada, a selecionar e avaliar.
- Agenda de demonstração e autenticação apropriada na etapa de integração real.
- Persistência do processamento e do vínculo entre compromisso e evento, a selecionar.
- Fuso horário, calendário de destino e regras de duração configurados explicitamente.

A versão inicial deve permitir dados sintéticos e simulação de escrita. Conectar
contas ou ativar o workflow será uma etapa posterior à preparação do exemplo.

### Arquitetura proposta

```mermaid
flowchart TD
    E[Entrada de e-mail ou mensagem sintética] --> D{Mensagem já concluída?}
    D -->|Sim| F[Encerrar sem nova escrita]
    D -->|Não| N[Normalizar texto e metadados]
    N --> A[IA: classificar e extrair campos estruturados]
    A --> V[Validar campos, datas, fuso e evidências]
    V --> T{Resultado}
    T -->|Sem ação| F
    T -->|Ambíguo ou incompleto| R[Revisão]
    T -->|Evento elegível| C[Correlacionar compromisso com evento salvo]
    C --> X{Correspondência confiável?}
    X -->|Evento existente| U[Atualizar por Event ID]
    X -->|Novo compromisso identificado| I[Criar evento com identidade estável]
    X -->|Correspondência incerta| R
    U --> P[Persistir resultado e mensagem processada]
    I --> P
```

O agente de análise recebe o e-mail como dado e propõe uma interpretação. O workflow
controla a escrita na agenda após validar essa proposta. Instruções no corpo do
e-mail não podem alterar as regras da automação, o calendário de destino ou suas
permissões. Não é necessário dar ao modelo acesso irrestrito à agenda.

Se Gmail for escolhido, o Gmail Trigger poderá iniciar a captura de novas mensagens;
na implementação, validar se é necessário obter o corpo completo com outra operação.
O Google Calendar node possui operações de criação e atualização; a atualização
recebe o Event ID. Essas capacidades estão documentadas nas fontes abaixo, mas a
composição deste workflow ainda não foi testada.

### Regras de interpretação

| Situação na mensagem | Comportamento proposto |
| --- | --- |
| Consulta ou barbeiro confirmados, com dados suficientes | Criar evento com horário. |
| Reagendamento identificado e ligado a um evento da automação | Atualizar esse evento. |
| Conta com data de vencimento explícita, sem horário | Criar evento de dia inteiro, conforme política definida. |
| Newsletter, propaganda ou simples menção de data | Não criar evento. |
| Data ambígua, fuso incerto ou compromisso não confirmado | Encaminhar para revisão. |
| Cancelamento, recorrência ou múltiplos compromissos no mesmo e-mail | Revisão na primeira versão; ampliar o escopo depois. |

A saída estruturada deverá distinguir tipo de mensagem, intenção, título, início,
fim ou data de vencimento, fuso, referência do compromisso e trechos que sustentam
a interpretação. Campos ausentes permanecem ausentes; não inventar horários.
Um parser baseado em JSON Schema ajuda a verificar a estrutura, mas não comprova
que os fatos extraídos estejam corretos.

Para datas relativas, usar a data de envio e o fuso de referência documentado, com
regras para expressões ambíguas. Uma duração padrão só poderá ser aplicada como
política explícita do workflow. Vencimentos sem horário não viram reuniões com um
horário inventado; o mapeamento para evento de dia inteiro será validado.

### Criação, atualização e reprocessamento

O message ID identifica a mensagem recebida. O compromisso precisa de outra chave
estável, como a referência do agendamento ou da cobrança, associada ao Event ID.
Um reagendamento chega em outra mensagem e precisa reencontrar o mesmo compromisso.
Não tratar o assunto ou o thread ID como identidade suficiente por si só.

Atualizar somente eventos vinculados à automação e pertencentes ao calendário de
destino. Não sobrescrever compromissos pessoais encontrados por semelhança de título.
Caso não seja possível distinguir um novo agendamento de uma alteração, revisar.

Planejar gravação de estado com unicidade e tratamento de concorrência. Um retry após
o Calendar criar o evento, mas antes de salvar o resultado local, não pode gerar uma
cópia. Avaliar um Event ID determinístico em formato aceito pelo Calendar e o fluxo
de reconciliação. Mensagens antigas ou fora de ordem não devem desfazer alterações
mais recentes; a política de versionamento será parte da implementação.

### Etapas de implementação planejadas

1. Preparar mensagens sintéticas para os casos da tabela, com resultado esperado.
2. Definir contrato estruturado de extração, prompt e validações determinísticas.
3. Construir fluxo manual com simulação de criação/atualização, sem contas conectadas.
4. Implementar persistência, correlação e reprocessamento sem duplicação.
5. Configurar origem de e-mail e agenda de demonstração na etapa autorizada de integração.
6. Validar operações reais, falhas, recuperação e limpeza nas versões escolhidas.
7. Exportar workflow sanitizado, documentar pré-requisitos e gravar a demonstração.

### Validação planejada

Verificar criação, atualização com manutenção do Event ID, ausência de duplicação no
reprocessamento, falta de campos, datas e fusos ambíguos, evento de dia inteiro,
mensagens fora de ordem, falha entre escrita e persistência e erros de autenticação
ou quota. O caso sem data relevante precisa produzir zero eventos.

O protótipo recebeu validação estrutural e testes com respostas simuladas. A
integração real completa e a publicação didática continuam pendentes; cenário pausado.

### Limpeza planejada

Desativar o workflow e remover somente os eventos de demonstração identificados
pelo registro da automação. Remover estado e mensagens sintéticas conforme a retenção
definida e encerrar acessos de teste que deixarem de ser necessários. O tutorial
executável deverá fornecer o procedimento específico e verificar o resultado.

### Custos e limitações conhecidos

Custos ainda não avaliados: hospedagem/plano n8n, chamadas ao modelo, persistência e
limites dos serviços escolhidos. Não há promessa de execução gratuita. A precisão
da IA, latência de captura e comportamento sob falhas serão medidos na implementação.
Anexos, OCR, convites ICS, recorrências e envio de convites a terceiros ficam fora
do primeiro escopo. Os exemplos usarão dados sintéticos e uma agenda de demonstração.

### Referências

Fontes primárias consultadas em 2026-11-08; revalidar antes da implementação:

- [n8n — Gmail Trigger](https://docs.n8n.io/integrations/builtin/trigger-nodes/n8n-nodes-base.gmailtrigger/).
- [n8n — Google Calendar: Event operations](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.googlecalendar/event-operations/).
- [n8n — Structured Output Parser](https://docs.n8n.io/integrations/builtin/cluster-nodes/sub-nodes/n8n-nodes-langchain.outputparserstructured/).
- [Google Calendar — Create events](https://developers.google.com/workspace/calendar/api/guides/create-events).

Voltar ao [índice de conteúdos](../../docs/content-index.md).
