# ADR-0022: Fim das cargas agendadas

- Status: Aceito
- Data: 17/12/2026
- Substitui: o agendamento das cargas do ADR-0001 e do ADR-0017

## Contexto

Decisão de produto: o projeto foi descontinuado, e os dados não precisam mais ser atualizados. Até aqui, o GitHub Actions rodava a carga horária em `17 * * * *` e a diária em `43 6 * * *`, com a carga inicial das contas novas depois da diária (ADR-0017).

Faltava definir como as cargas param e o que fica no repositório.

## Opções consideradas

| Opção | Prós | Contras |
|---|---|---|
| **Remover o `schedule` e manter o disparo manual** | O repositório diz o que de fato roda. Reabilitar um workflow não religa o cron, e a volta é reverter um commit | Os workflows continuam no repositório sem uso previsto |
| Só desabilitar os workflows no GitHub | Efeito imediato, sem mudança no código | O estado fica fora do repositório, e os arquivos e documentos continuam descrevendo cargas de hora em hora |
| Remover os workflows | Nada sem uso no repositório | Perde o disparo manual, e a volta exige recriar os arquivos |

## Decisão

- Nenhuma carga tem agendamento. `carga-horaria.yml` e `carga-diaria.yml` ficam só com `workflow_dispatch`, e a carga inicial continua como job da diária e com disparo próprio.
- Os dois workflows também ficam desabilitados nas configurações do GitHub desde 17/12/2026. Nesse estado, o GitHub não os dispara, e uma carga manual exige reabilitá-los antes.
- O que cada carga lê e grava, descrito no ADR-0017, não muda. O código da ETL, o banco e o painel ficam como estão.

**Retomada**: reverter o commit que removeu o `schedule` e reabilitar os dois workflows com `gh workflow enable carga-horaria.yml` e `gh workflow enable carga-diaria.yml`.

## Consequências

- Os dados param na última carga bem-sucedida. O painel passa a mostrar o aviso "dados desatualizados" (RF-28), e os períodos seguintes ficam sem dados.
- O RF-05, o RF-06 e o RF-22 valem só para a execução por disparo manual. O RNF-08 e o RNF-13, que medem a atualização dos dados, ficam suspensos, e a Q-11 perde o efeito enquanto não houver agendamento.
- A retenção de `bruto` roda na revisão diária (RF-21). Sem ela, as respostas já guardadas passam dos 35 dias e ficam no banco.
- A revisão diária lê só os 28 dias anteriores, e a carga histórica não refaz uma fatia concluída. Numa retomada depois desse prazo, os dias mais antigos sem carga precisam de reextração, dentro do limite de 37 meses da Meta (R-19).

## Referências

Consultadas em 17/12/2026.
- https://docs.github.com/en/actions/how-tos/manage-workflow-runs/disable-and-enable-workflows
- https://docs.github.com/en/actions/writing-workflows/choosing-when-your-workflow-runs/events-that-trigger-workflows#schedule
