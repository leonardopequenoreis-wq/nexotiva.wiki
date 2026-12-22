# Do recebimento à venda

Este é o caminho mais importante do programa. O produto entregue pelo cooperado **continua sendo dele** até que a cooperativa registre a autorização para vendê-lo.

```mermaid
flowchart LR
    A["Colheita<br/>(anotação)"] -.-> B["Entrega<br/>registrada"]
    B --> C{"Conferência"}
    C -->|aceita| D["Custódia<br/>em nome do cooperado"]
    C -->|recusada| E["Recusa<br/>com motivo"]
    D --> F["Liberação<br/>autorizada"]
    F --> G["Estoque<br/>da cooperativa"]
    G --> H["Venda"]
    H --> I["Pagamento"]
```

## Passo a passo

| Etapa | Onde | O que acontece | Quem faz |
|---|---|---|---|
| 1. Registrar a entrega | **Recebimentos → Registrar entrega** | O peso é anotado e a entrega vai para a fila **A conferir** | Técnico, Gestor ou Administrador |
| 2. Conferir | **Recebimentos → Conferir** | A quantidade aceita entra em custódia, em nome do cooperado | Gestor ou Administrador |
| 3. Liberar | **Estoque → Custódia → + Autorizar Liberação** | O produto passa ao estoque da cooperativa, com o documento que autoriza | Financeiro, Gestor ou Administrador |
| 4. Vender | **Vendas → + Nova Venda** | O produto sai do estoque da cooperativa | Financeiro, Gestor ou Administrador |
| 5. Receber | **Vendas → Pagamento** | Cada recebimento vira uma baixa da venda | Financeiro, Gestor ou Administrador |

## Três conceitos que evitam erros

**Colheita não é estoque.** O registro em **Produção** serve aos relatórios e indicadores. Quando o produto chega ao armazém, selecione a colheita e clique em **Registrar entrega**: os dados vêm preenchidos, e falta só pesar.

**Custódia não é venda.** Produto em custódia está guardado, mas pertence ao cooperado. Por isso ele não aparece como disponível para vender.

**Pago não é lançado no caixa.** A venda criada como **Pago Integralmente** registra o recebimento, mas não lança a entrada no **Financeiro**. Se o dinheiro entrou, faça também o lançamento.

## Situações comuns

| Situação | O que fazer |
|---|---|
| "Estoque insuficiente" ao vender | O produto pode estar em custódia. Faça a liberação da etapa 3 |
| Entrega registrada com erro | Se ainda não foi conferida, peça a recusa e use **Corrigir**. Se já foi aceita, use **Estornar** e depois **Corrigir** |
| Pagamento lançado por engano | Um Gestor ou Administrador abre **Baixas** na venda e estorna |
| Cancelar uma venda que já recebeu pagamento | Um Gestor ou Administrador estorna as baixas; depois disso, o cancelamento é liberado |
| Pagamento aparece como **Conferir** | Pare o mouse sobre a célula para ver o motivo e resolva em **Baixas** |

![Histórico de entradas e saídas do estoque](imagens/estoque-historico.png)

*Histórico do estoque, com liberações de custódia, vendas e estornos. Dados fictícios.*

Detalhes: [guia de recebimento em custódia](https://github.com/leonardopequenoreis-wq/nexotiva/blob/main/docs/receiving.md).
