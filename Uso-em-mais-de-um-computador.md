# Uso em mais de um computador

Cada computador, chamado de **estação**, tem a própria base e trabalha de forma independente. As novidades são trocadas por arquivos, levados em pendrive ou por outro meio. Não há servidor nem conexão direta entre as estações.

```mermaid
sequenceDiagram
    participant A as Estação A
    participant P as Pendrive
    participant B as Estação B
    A->>P: Exportar Pacote (.coopera-data)
    P->>B: Importar Pacote
    B->>B: Aplica novidades e aponta conflitos
    B->>P: Confirmação e novidades da Estação B
    P->>A: Importar Pacote
```

## Antes de decidir

**Se um computador atende à cooperativa, use só um.** A sincronização exige disciplina na troca dos arquivos e não cobre todos os módulos.

Ficam **somente na estação onde foram lançados**:

- títulos e suas baixas, e contribuições;
- operações comerciais, custódia, reservas e entregas de vendas;
- documentos e extrato bancário;
- contratos, oferta prevista, pontos e agenda de coleta;
- fixação de preço e laudos de qualidade.

Escolha uma única estação para esses lançamentos. O próprio programa mostra esse aviso na tela **Sincronização**.

## Regras de uso

1. **Mesma versão em todas as estações.** Atualize todas antes de voltar a trocar arquivos.
2. **Estação nova entra por adesão.** Nunca copie a base de um computador para outro.
3. **O código de adesão não acompanha o arquivo.** Anote-o e entregue-o separadamente.
4. **Troque arquivos com frequência.** Intervalos longos aumentam os conflitos.
5. **Computador perdido ou vendido deve ser revogado** pelo Administrador. A revogação é definitiva.

## Conflitos

Quando duas estações alteram o mesmo registro, o programa não escolhe sozinho. O caso aparece em **Conflitos em aberto**, e um Gestor ou Administrador decide entre **Manter Estado Local** e **Aceitar Estado Remoto**. A decisão fica na auditoria.

Recebimentos da mesma venda em duas estações são exceção: as baixas se somam. Se o total passar do valor da venda ou houver suspeita de duplicidade, ela aparece como **Conferir**.

## Segurança dos arquivos

O conteúdo dos pacotes é cifrado e autenticado, e só a estação de destino consegue abri-lo. Alguns dados técnicos, como identificadores das estações e datas, permanecem legíveis.

Detalhes: [princípios offline-first](https://github.com/leonardopequenoreis-wq/nexotiva/blob/main/docs/offline-first.md) e [roteiro de atualização](https://github.com/leonardopequenoreis-wq/nexotiva/blob/main/docs/atualizacao.md).
