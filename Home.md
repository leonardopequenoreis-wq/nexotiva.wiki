# Nexotiva: Gestão Cooperativa Inteligente

O **Nexotiva** é um programa de código aberto para Windows, feito para cooperativas e associações rurais, agroextrativistas e da agricultura familiar. Ele reúne cooperados, produção, recebimentos, estoque, vendas, caixa e relatórios em um único lugar e **funciona sem internet**: os dados ficam no computador da própria cooperativa.

> **Situação atual: versão de testes (0.9.4).** O Nexotiva ainda não é indicado para uso com dados reais e não há instalador publicado para download. Veja [Situação do projeto](Situação-do-projeto) antes de avaliar o programa.

![Painel Inicial do Nexotiva, com indicadores do mês, alertas e últimas movimentações](imagens/painel-inicial.png)

*Painel Inicial. Todas as imagens desta wiki usam dados fictícios.*

## Por onde começar

| Se você é… | Comece por |
|---|---|
| Dirigente ou associado de cooperativa | [Situação do projeto](Situação-do-projeto) e [Do recebimento à venda](Do-recebimento-à-venda) |
| Operador do dia a dia | [Rotina da cooperativa](Rotina-da-cooperativa) e [Cópias de segurança](Cópias-de-segurança) |
| Responsável pelos computadores | [Avaliação e instalação](Avaliação-e-instalação) e [Segurança e privacidade](Segurança-e-privacidade) |
| Pesquisador ou técnico de extensão | [Segurança e privacidade](Segurança-e-privacidade#dados-para-pesquisa) e [Glossário](Glossário) |
| Desenvolvedor | [Arquitetura](Arquitetura) e [Desenvolvimento e contribuição](Desenvolvimento-e-contribuição) |

## O que o programa faz

| Área | Recursos |
|---|---|
| **Cooperados e produção** | Cadastro de cooperados, catálogo de produtos e registro das colheitas |
| **Recebimentos e qualidade** | Pesagem, conferência, custódia em nome do cooperado, análises de qualidade, coleta e expedição |
| **Estoque** | Saldo próprio, custódia, reservas, contagem física e histórico de entradas e saídas |
| **Vendas** | Compradores, vendas, recebimentos parciais, entregas, devoluções e contratos de fornecimento |
| **Financeiro** | Fluxo de caixa, títulos a pagar e a receber, contribuições e conciliação com o extrato do banco |
| **Custos e indicadores** | Custos diretos e indiretos, margem bruta, ponto de equilíbrio e simulação de cenários |
| **Relatórios** | PDF, CSV e XLSX, extrato individual do cooperado e bases pseudonimizadas para pesquisa |
| **Controle** | Cinco perfis de acesso, trilha de auditoria e cópias de segurança |

As ações disponíveis dependem do [perfil do operador](Perfis-de-acesso).

## Princípios do projeto

- **Funcionar sem internet.** O trabalho não para quando falta sinal, e não há servidor do Nexotiva guardando dados da cooperativa.
- **Valores exatos.** Os cálculos em dinheiro usam aritmética decimal, sem os erros de arredondamento do ponto flutuante.
- **Histórico preservado.** Erros são corrigidos por edição, estorno ou inativação, e a alteração fica registrada na auditoria.
- **Linguagem clara.** Telas e mensagens são escritas para quem trabalha na cooperativa, não para quem é da informática.

## Sobre esta wiki

Esta wiki apresenta o projeto e orienta a leitura. Os documentos oficiais, revisados a cada versão, ficam no repositório. Se houver diferença entre os dois, vale o repositório:

- [Manual do usuário](https://github.com/leonardopequenoreis-wq/nexotiva/blob/main/docs/manual_do_usuario.md)
- [Notas de versão](https://github.com/leonardopequenoreis-wq/nexotiva/blob/main/CHANGELOG.md)
- [Política de segurança](https://github.com/leonardopequenoreis-wq/nexotiva/blob/main/SECURITY.md)

*English readers: see [About Nexotiva](About-Nexotiva).*
