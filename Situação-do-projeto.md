# Situação do projeto

*Informações de dezembro de 2026, versão 0.9.4.*

## Em resumo

| Pergunta | Resposta |
|---|---|
| Posso usar com dados reais da cooperativa? | **Ainda não.** A versão 0.9.4 é de testes. |
| Existe instalador para baixar? | Não. Hoje a avaliação é feita [a partir do código-fonte](Avaliação-e-instalação). |
| O programa é pago? | Não. O código é aberto, sob a licença Apache 2.0. |
| Existe aplicativo para celular? | Não. O caderno de campo para Android é uma proposta, e o desenvolvimento não começou. |

## O que já existe

Os módulos descritos na [página inicial](Home#o-que-o-programa-faz) estão implementados e são verificados por testes automatizados a cada mudança.

## O que falta para a versão 1.0

- Homologação em campo, com cooperativas e associações rurais.
- Manual ilustrado e guia de capacitação para as equipes locais.
- Empacotamento final do instalador para Windows.

O planejamento completo está no [roadmap](https://github.com/leonardopequenoreis-wq/nexotiva/blob/main/docs/roadmap.md).

## Limitações conhecidas

- **Windows.** O programa é desenvolvido e testado para Windows 10 e 11 de 64 bits.
- **Sincronização parcial.** Alguns módulos, como títulos, contratos e custódia, ficam só no computador onde foram lançados. Veja [Uso em mais de um computador](Uso-em-mais-de-um-computador).
- **Sem assinatura digital.** Os executáveis gerados a partir do código não têm assinatura Authenticode, e o Windows pode exibir um aviso ao abri-los.
- **Não substitui documentos oficiais.** Os comprovantes emitidos são internos e não têm valor de nota fiscal.

## Como a qualidade é verificada

Toda mudança chega por pull request e só entra depois de passar por testes no Windows, análise estática de segurança, busca por senhas expostas, verificação de dependências e testes com entradas aleatórias (*fuzzing*).

O projeto tem o selo **passing** do [OpenSSF Best Practices](https://www.bestpractices.dev/projects/18466) e é avaliado continuamente pelo [OpenSSF Scorecard](https://scorecard.dev/viewer/?uri=github.com/leonardopequenoreis-wq/nexotiva).

Esses mecanismos reduzem riscos, mas **não são uma certificação**. As revisões de segurança foram conduzidas pelo mantenedor, com apoio de ferramentas automáticas e de revisão assistida por IA. Não houve auditoria por empresa externa.

## Nome anterior

O projeto se chamava **COOPERA**. Por compatibilidade, o nome antigo ainda aparece na pasta de dados (`%LOCALAPPDATA%\COOPERA`), no pacote Python (`coopera`) e nas extensões `.coopera-backup` e `.coopera-data`.
